# 더미 데이터 생성 속도 최적화

## 실험 조건

| 항목 | 값 |
| - | - |
| 데이터베이스 | MySQL (로컬 환경) |
| 도메인별 데이터 개수 | 100,000 |
| 배치 크기 | 10,000 |
| 측정 방법 | 3회 측정 후 평균 산출 |

## 향상률 계산법

### 전체 처리 향상률

전체 작업을 모두 수행했을 때, 개선 전에 비해 어느 정도 시간을 절약했는지 나타내는 지표입니다.

``` math
(1 - \frac{\sum_{i=1}^{n} T^{new}_i}{\sum_{i=1}^{n} T^{old}_i}) \times 100\%
```

### 평균 향상률

각 작업이 평균적으로 얼마나 빨라졌는지를 나타내는 지표입니다.

``` math
(1 - \frac{1}{n} \sum_{i=1}^{n} \frac{T^{new}_i}{T^{old}_i}) \times 100\%
```

## Iterator 최적화

### 기존 문제점

기존 방식은 다음 데이터를 탐색할 때 매번 정렬을 수행하는 문제점을 가지고 있었습니다.

``` java
@Query("select p from Profile p where p.id > :previousId order by p.id asc limit 1")
Optional<Profile> findNextByPreviousId(@Param("previousId") final Long previousId);
```

### 개선 사항

ID 생성 정책이 AUTO_INCREMENT라는 점을 활용하여, 애플리케이션 내부에서 다음 데이터를 순차적으로 탐색하도록 수정했습니다. 이를 통해 매반복마다 발생하던 정렬 비용을 제거할 수 있었습니다.

``` java
@Override
public Profile next() {
    if (!hasNext()) {
        throw new NoSuchElementException("ProfileIterator has no more elements");
    }

    final Profile result = currentProfile;
    currentProfile = findNext(result.getId());

    return result;
}

private Profile findNext(final long currentId) {
    Profile next = null;
    long nextId = currentId + 1;

    while (next == null && nextId <= profileIdRange.upperBound()) {
        next = profileService.findById(nextId).orElse(null);
        nextId++;
    }

    return next;
}
```

### 결과

Iterator를 사용하는 도메인에 위와 같은 최적화를 적용한 결과,

- 전체 처리 향상률: 98.97%
- 평균 향상률: 98.86%

를 달성했습니다.

<div align="center">
    <img src="https://github.com/user-attachments/assets/f221c603-0482-4e08-90fb-86fcecb90930"/>
</div>

## Bulk Insert 최적화

### 기존 문제점

ID 생성 정책을 GenerationType.IDENTITY로 설정할 경우, 하이버네이트에서 Bulk Insert를 비활성화하여 속도가 저하되는 문제가 있었습니다.

### 개선 사항

문제를 해결하기 위해 JDBC Template으로 Bulk Insert를 처리하는 Custom Repository를 도입하였습니다.

``` java
@Repository
@RequiredArgsConstructor
public class ProfileCustomRepositoryImpl implements ProfileCustomRepository {
    private final JdbcTemplate jdbcTemplate;

    @Override
    public void saveBatch(final List<Profile> profiles) {
        final String sql = "INSERT INTO profile (uuid, nickname, picture, created_date, last_modified_date) " +
                "VALUES (?, ?, ?, ?, ?)";

        jdbcTemplate.batchUpdate(sql, profiles, profiles.size(), (ps, profile) -> {
            ps.setString(1, UUID.randomUUID().toString());
            ps.setString(2, profile.getNickname());
            ps.setString(3, profile.getPicture());
            ps.setObject(4, LocalDateTime.now());
            ps.setObject(5, LocalDateTime.now());
        });
    }
}
```

### 결과

전체 도메인에 Bulk Insert 최적화를 적용한 결과,

- 전체 처리 향상률: 52.94%
- 평균 향상률: 60.70%

를 달성했습니다.

<div align="center">
    <img src="https://github.com/user-attachments/assets/6154dbd9-812c-46ef-ac19-e0a2819905a3"/>
</div>

## Iterator 배치 처리

### 기존 문제점

Iterator를 최적화했음에도 불구하고, 매반복마다 데이터베이스와 통신하여 데이터를 하나씩 가져오는 비효율이 여전히 남아 있었습니다.

### 개선 사항

애플리케이션 레벨에 데이터를 관리할 Queue를 두고, Queue가 비어있을 때만 배치 단위로 데이터를 가져오도록 수정했습니다. 이렇게 함으로써 매반복마다 데이터베이스와 통신하던 비용을 크게 줄였습니다.

``` java
@Override
public boolean hasNext() {
    if (profileQueue.isEmpty()) {
        fetchNextBatch();
    }

    return !profileQueue.isEmpty();
}

@Override
public Profile next() {
    if (!hasNext()) {
        throw new NoSuchElementException("ProfileIterator has no more elements");
    }

    return profileQueue.poll();
}

private void fetchNextBatch() {
    while (profileQueue.isEmpty() && nextBatchIdRange.lowerBound() <= profileIdRange.upperBound()) {
        profileQueue.addAll(profileAccessor.findAllByIdBetween(nextBatchIdRange));
        nextBatchIdRange = calculateNextBatchIdRange(nextBatchIdRange.upperBound());
    }
}

private Range calculateNextBatchIdRange(final long previousBatchUpperBoundId) {
    return new Range(
            Math.min(previousBatchUpperBoundId + 1, profileIdRange.upperBound() + 1),
            Math.min(previousBatchUpperBoundId + batchSize, profileIdRange.upperBound() + 1)
    );
}
```

### 결과

Iterator를 사용하는 도메인에 위와 같은 배치 처리를 적용한 결과,

- 전체 처리 향상률: 68.21%
- 평균 향상률: 71.48%

를 달성했습니다.

<div align="center">
    <img src="https://github.com/user-attachments/assets/bbccadb7-1054-46e4-97de-cac8554e1eda"/>
</div>

## Random Iterator 도입

### 기존 문제점

다른 도메인들과 달리 TILTag, Comment 도메인은 각각 두 가지 테이블에 외래 키를 가지고 있습니다. 이러한 특성으로 인해 부수적인 역할을 하는 테이블에서는 무작위 데이터가 선택되도록 하였는데, 매선택마다 데이터베이스와 통신하여 데이터를 가져오도록 구현되어 있어 비효율적이었습니다.

``` java
while (tilIterator.hasNext()) {
    final Til til = tilIterator.next();
    final List<Long> profileIds = profileIdRange.generateRandomValues(rowsRangePerTil.generateRandomValue());

    for (final long profileId : profileIds) {
        final Optional<Profile> profile = profileAccessor.findById(profileId);

        ...
    }
}
```

### 개선 사항

무작위 데이터를 순회할 수 있는 Random Iterator를 구현하고, 다른 Iterator와 마찬가지로 배치 단위로 데이터를 가져오도록 구현하였습니다.

``` java
@Override
public boolean hasNext() {
    if (profileQueue.isEmpty()) {
        fetchNextBatch();
    }

    return !profileQueue.isEmpty();
}

@Override
public Profile next() {
    if (!hasNext()) {
        throw new NoSuchElementException("ProfileRandomIterator has no more elements");
    }

    return profileQueue.poll();
}

private void fetchNextBatch() {
    for (int attempt = 0; attempt < maxFetchAttempts && profileQueue.isEmpty(); attempt++) {
        final List<Long> ids = profileIdRange.generateRandomValues(batchSize);

        final Map<Long, Profile> profileMap = profileAccessor.findAllById(ids).stream()
                .collect(Collectors.toMap(Profile::getId, Function.identity()));

        ids.stream()
                .map(profileMap::get)
                .filter(Objects::nonNull)
                .forEach(profileQueue::add);
    }
}
```

### 결과

TILTag, Comment 도메인에 Random Iterator를 도입한 결과,

- 전체 처리 향상률: 61.55%
- 평균 향상률: 61.60%

를 달성했습니다.

<div align="center">
    <img src="https://github.com/user-attachments/assets/7eb53a6c-3704-4003-ace5-af4ec4d5c9ff"/>
</div>

## Random Iterator 무작위 전략 변경

### 기존 문제점

기존 방식에서는 무작위 ID 목록을 생성한 뒤 `findAllById()`로 조회하도록 구현하였는데, ID가 인덱스를 사용하긴 하지만 비연속적인 조회로 인해 성능 저하가 발생했습니다.

### 개선 사항

더미 데이터 특성상 무작위성이 다소 희석되어도 큰 문제가 없으므로, 완전 무작위 대신 배치 단위로 무작위 ID 범위를 조회하도록 변경하여 속도를 높였습니다. 또한 일부 무작위성을 유지하기 위해 데이터 셔플 및 중복 발생 로직을 도입했습니다.

``` java
@Override
public boolean hasNext() {
    if (profileQueue.isEmpty()) {
        fetchNextBatch();
    }

    return !profileQueue.isEmpty();
}

@Override
public Profile next() {
    if (!hasNext()) {
        throw new NoSuchElementException("ProfileRandomIterator has no more elements");
    }

    return profileQueue.poll();
}

private void fetchNextBatch() {
    for (int attempt = 0; attempt < maxFetchAttempts && profileQueue.isEmpty(); attempt++) {
        final List<Profile> profiles = profileAccessor.findAllByIdBetween(nextBatchIdRange);

        for (int index = 0; index < profiles.size(); index++) {
            if (random.nextDouble() < duplicateProbability) {
                profiles.set(index, profiles.get(random.nextInt(profiles.size())));
            }
        }

        Collections.shuffle(profiles, random);
        profileQueue.addAll(profiles);
        nextBatchIdRange = calculateNextBatchIdRange();
    }
}

private Range calculateNextBatchIdRange() {
    final long pivotId = profileIdRange.generateRandomValue();

    return new Range(
            Math.min(pivotId, profileIdRange.upperBound() - batchSize + 1),
            Math.min(pivotId + batchSize - 1, profileIdRange.upperBound())
    );
}
```

### 결과

Random Iterator를 사용하는 도메인에 위와 같은 전략을 적용한 결과,

- 전체 처리 향상률: 8.06%
- 평균 향상률: 7.99%

를 달성했습니다.

<div align="center">
    <img src="https://github.com/user-attachments/assets/4403a081-68f9-41bd-bb2c-a8cf84cd9af4"/>
</div>

## 최종 집계

위의 모든 개선 사항을 적용한 결과 초기 상태에 비해,

- 전체 처리 향상률: 99.87%
- 평균 향상률: 95.57%

를 달성했습니다.

<div align="center">
    <img src="https://github.com/user-attachments/assets/3e70d98b-cdf1-4c98-8edc-d2dd65dbc6e8" width="800"/>
</div>
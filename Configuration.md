# 데이터베이스

실제 데이터베이스를 사용하려면 테이블을 먼저 생성해야 합니다. 테이블 생성에 필요한 파일은 [src/main/resources/database](https://github.com/Devgather/TIARY-DummyData/tree/main/src/main/resources/database)에서 확인할 수 있습니다.

> [!IMPORTANT]
> TIARY-DummyData는 MySQL 데이터베이스에 최적화되어 있습니다. 다른 데이터베이스를 사용하려면 테이블 구조, 데이터베이스 드라이버, [application-development.yml](https://github.com/Devgather/TIARY-DummyData/blob/main/src/main/resources/application-development.yml) 파일을 수정해야 합니다.

<br/>

# 환경 변수

실제 데이터베이스를 사용하려면 다음과 같은 환경 변수를 설정해 주어야 합니다.

| 환경 변수 | 설명 |
| - | - |
| SPRING_DATASOURCE_URL_HOST | 데이터베이스 호스트 |
| SPRING_DATASOURCE_URL_PORT | 데이터베이스 포트 |
| SPRING_DATASOURCE_URL_DATABASE | 데이터베이스 이름 |
| SPRING_DATASOURCE_USERNAME | 데이터베이스 사용자명 |
| SPRING_DATASOURCE_PASSWORD | 데이터베이스 비밀번호 |

<br/>

# 더미 데이터 생성기

더미 데이터 생성기의 동작은 [runner.yml](https://github.com/Devgather/TIARY-DummyData/blob/main/src/main/resources/properties/runner.yml) 파일에서 설정할 수 있습니다.

## 도메인

### Profile

| 설정 항목 | 데이터 형식 | 설명 |
| - | - | - |
| enabled | Boolean | 더미 데이터 삽입 여부 |
| rows | Long | 생성할 더미 데이터 개수 |
| batch-size | Long | 한 번에 삽입할 배치 크기 |

### Account

| 설정 항목 | 데이터 형식 | 설명 |
| - | - | - |
| enabled | Boolean | 더미 데이터 삽입 여부 |
| rows | Long | 생성할 더미 데이터 개수 |
| batch-size | Long | 한 번에 삽입할 배치 크기 |

### Verification

| 설정 항목 | 데이터 형식 | 설명 |
| - | - | - |
| enabled | Boolean | 더미 데이터 삽입 여부 |
| rows | Long | 생성할 더미 데이터 개수 |
| batch-size | Long | 한 번에 삽입할 배치 크기 |

### OAuth

| 설정 항목 | 데이터 형식 | 설명 |
| - | - | - |
| enabled | Boolean | 더미 데이터 삽입 여부 |
| rows-range-per-profile | [Range](#range) | Profile당 생성할 더미 데이터 개수 |
| batch-size | Long | 한 번에 삽입할 배치 크기 |

> [!WARNING]
> 데이터베이스에 더미 데이터 생성기에서 생성하지 않은 Profile이 존재할 경우, 해당 Profile에 대해서도 OAuth 더미 데이터를 생성합니다.

### TIL

| 설정 항목 | 데이터 형식 | 설명 |
| - | - | - |
| enabled | Boolean | 더미 데이터 삽입 여부 |
| rows-range-per-profile | [Range](#range) | Profile당 생성할 더미 데이터 개수 |
| batch-size | Long | 한 번에 삽입할 배치 크기 |

> [!WARNING]
> 데이터베이스에 더미 데이터 생성기에서 생성하지 않은 Profile이 존재할 경우, 해당 Profile에 대해서도 TIL 더미 데이터를 생성합니다.

### Tag

| 설정 항목 | 데이터 형식 | 설명 |
| - | - | - |
| enabled | Boolean | 더미 데이터 삽입 여부 |
| rows | Long | 생성할 더미 데이터 개수 |
| batch-size | Long | 한 번에 삽입할 배치 크기 |

### TILTag

| 설정 항목 | 데이터 형식 | 설명 |
| - | - | - |
| enabled | Boolean | 더미 데이터 삽입 여부 |
| rows-range-per-til | [Range](#range) | TIL당 생성할 더미 데이터 개수 |
| batch-size | Long | 한 번에 삽입할 배치 크기 |

> [!NOTE]
> TIL마다 적용되는 Tag는 무작위로 선택되며, 중복되지 않는 유일한 값임이 보장됩니다. 또한 더미 데이터 생성기에서 생성하지 않은 Tag도 선택될 수 있습니다. 자세한 동작 방식은 [TilTagGenerator](https://github.com/Devgather/TIARY-DummyData/blob/main/src/main/java/me/tiary/dummydata/generator/TilTagGenerator.java)와 [TagRandomIterator](https://github.com/Devgather/TIARY-DummyData/blob/main/src/main/java/me/tiary/dummydata/iterator/TagRandomIterator.java) 클래스를 참고하세요.

> [!WARNING]
> 데이터베이스에 더미 데이터 생성기에서 생성하지 않은 TIL이 존재할 경우, 해당 TIL에 대해서도 TILTag 더미 데이터를 생성합니다.

> [!CAUTION]
> 데이터베이스에 더미 데이터 생성기에서 생성하지 않은 TILTag가 존재할 경우, 데이터베이스 개체 무결성이 깨질 위험이 있습니다.

### Comment

| 설정 항목 | 데이터 형식 | 설명 |
| - | - | - |
| enabled | Boolean | 더미 데이터 삽입 여부 |
| rows-range-per-til | [Range](#range) | TIL당 생성할 더미 데이터 개수 |
| batch-size | Long | 한 번에 삽입할 배치 크기 |

> [!NOTE]
> Comment를 작성하는 Profile은 무작위로 선택되며, TIL마다 동일한 Profile이 여러 번 선택될 수 있습니다. 또한 더미 데이터 생성기에서 생성하지 않은 Profile도 선택될 수 있습니다. 자세한 동작 방식은 [CommentGenerator](https://github.com/Devgather/TIARY-DummyData/blob/main/src/main/java/me/tiary/dummydata/generator/CommentGenerator.java)와 [ProfileRandomIterator](https://github.com/Devgather/TIARY-DummyData/blob/main/src/main/java/me/tiary/dummydata/iterator/ProfileRandomIterator.java) 클래스를 참고하세요.

> [!WARNING]
> 데이터베이스에 더미 데이터 생성기에서 생성하지 않은 TIL이 존재할 경우, 해당 TIL에 대해서도 Comment 더미 데이터를 생성합니다.

## 데이터 형식

### Range

`<하한>-<상한>` 형식을 따르며, 상한 값은 하한 값보다 크거나 같아야 합니다. 해당 형식을 사용하는 도메인에서는 [하한, 상한] 범위 내에서 무작위로 선택된 값이 더미 데이터 개수로 설정됩니다.

> [!NOTE]
> 다른 도메인의 각 행에 따라 더미 데이터를 생성하는 도메인의 경우, 각 행마다 생성되는 더미 데이터 개수는 무작위로 결정됩니다. 예를 들어 OAuth 도메인의 rows-range-per-profile 값이 0-1로 설정된 경우 첫 번째 Profile에는 1개의 OAuth가 생성되고, 두 번째 Profile에는 0개의 OAuth가 생성될 수 있습니다.
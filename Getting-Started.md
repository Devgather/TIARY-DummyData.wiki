# 실행 방법

다음 명령어를 사용하여 별도의 설정 없이 애플리케이션을 실행하고 정상적으로 동작하는지 확인할 수 있습니다:

``` sh
./gradlew bootRun
```

> [!TIP]
> 브라우저에서 [http://localhost:8080/h2-console](http://localhost:8080/h2-console)에 접속하면 테스트 데이터베이스를 확인할 수 있습니다.

| 설정 항목 | 값 |
| - | - |
| Driver Class | org.h2.Driver |
| JDBC URL | jdbc:h2:mem:tiary;MODE=MYSQL |
| User Name | sa |
| Password | |

<br/>

실제 데이터베이스를 사용하려면 추가적인 설정이 필요하며, 관련 내용은 [Configuration](https://github.com/Devgather/TIARY-DummyData/wiki/Configuration) 문서를 참고하세요. 다음 명령어를 실행하면 설정된 프로파일에 따라 더미 데이터가 삽입됩니다:

``` sh
./gradlew bootRun --args='--spring.profiles.active=development'
```

<br/>

# 빌드

다음 명령어를 실행하면 jar 파일이 빌드 되며, 결과물은 `build/libs` 디렉터리에 생성됩니다:

``` sh
./gradlew build
```

> [!TIP]
> 실제 데이터베이스를 사용하려면 다음 명령어를 실행하세요:

``` sh
java -jar -Dspring.profiles.active=development TIARY-DummyData-x.y.z.jar
```
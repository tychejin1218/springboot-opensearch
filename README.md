# springboot-opensearch

Spring Boot에서 OpenSearch Java Client로 인덱스와 문서를 다루는 예제입니다.

| 클래스 | 내용 |
|---|---|
| [OpenSearchConfig](src/main/java/com/example/opensearch/config/OpenSearchConfig.java) | OpenSearchClient 설정 |
| [SampleService](src/main/java/com/example/opensearch/sample/service/SampleService.java) | 인덱스 생성·존재 확인·삭제, 문서 저장·조회·수정·삭제 |
| [ProblemService](src/main/java/com/example/opensearch/sample/service/ProblemService.java) | 문항 풀이 기록 저장, 집계 쿼리로 평균과 정답률 조회 |

환경: Spring Boot 3.3 · JDK 17 · opensearch-java 2.11 · OpenSearch 1.3

## 실행

OpenSearch는 Docker로 띄웁니다.

```bash
docker run -p 9200:9200 -p 9600:9600 -e "discovery.type=single-node" -e DISABLE_SECURITY_PLUGIN=true opensearchproject/opensearch:1.3.17
```

실행 상태를 확인합니다.

```bash
curl -XGET http://localhost:9200
```

테스트를 실행해 동작을 확인합니다. 집계 쿼리는 `http/problem-records.http` 파일로도 직접 보내 볼 수 있습니다.

```bash
./gradlew test
```

## 참고

- [OpenSearch Docker 설치](https://opensearch.org/docs/1.0/opensearch/install/docker)
- [OpenSearch Java Client](https://opensearch.org/docs/latest/clients/java)

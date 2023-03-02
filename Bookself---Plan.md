
## 무엇을 만들 것인가?
- 검색 기능이 있는 서비스,  도메인은 아무거나 상관없지만 책이 무난해서 생각했습니다.
- 유저가 가지고 있는 책 목록을 저장하고 검색 하는 서비스
  - Title, Author 검색
  - Tag 기능
  - 입력할 때 자동 완성
- 유저 admin 기능

## 어떤 기술을 사용할 것인가?

- 검색에는 Elasticsearch
- 유저 관리는 Postgresql RDB
- 캐시가 필요하면 Redis
- 기타
  - Swagger

## Considerations
- 책 정보 저장할 때 ES, RDB 모두 저장?

## Non-Goals
- 부하 테스트

## Short term goals
- 유저 별 책 데이터베이스 만들기
- 유저의 책 데이터베이스 대상으로 검색 API
- 기본적으로 사용되는 Spring 기술 사용해보기

## TODO
- Database RDB/ES Configuration
- Book 도메인 설계, 서비스 구현

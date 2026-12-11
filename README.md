# Diary

일기를 쓰고, 랜덤하게 연결된 사람과 일기로 대화를 이어가는 서비스의 백엔드입니다. 혼자 남겨두는 기록뿐 아니라 누군가의 일기를 읽고 자신의 이야기로 답할 수 있도록 만들고 있습니다. 이 저장소에는 Spring Boot API가 있으며, README에 적힌 화면 흐름은 프론트엔드에서 이 API를 사용할 때의 기준입니다.

## 어떻게 사용하나요?

1. 회원가입과 로그인 후 날짜, 제목, 내용, 기분을 담아 일기를 작성합니다.
2. 서버가 받을 수 있는 상대를 랜덤하게 골라 일기를 전달합니다. 받을 사람이 없다면 일기만 저장되고, 나중에 다시 매칭을 시도할 수 있습니다.
3. 일기를 받은 사람은 거절하거나 24시간 안에 답장합니다. 답장이 오면 두 사람이 번갈아 일기를 주고받습니다.
4. 답장을 쓸 때마다 다음 사람에게 새 24시간 기한이 주어집니다. 자기 차례에 답하지 않으면 교환이 만료되고 연결이 끝납니다.

한 사용자가 동시에 답장을 기다리는 요청을 받을 수 있는 수는 1건입니다. 원하지 않는 상대는 차단할 수 있고, 차단 목록에서 다시 해제할 수도 있습니다.

교환 상태는 `PENDING`(첫 답장 대기), `COMPLETED`(첫 답장 이후 교환 진행 중), `REJECTED`(거절), `EXPIRED`(답장 기한 만료), `CANCELLED`(취소)로 구분합니다. 여기서 `COMPLETED`는 대화가 끝났다는 뜻이 아니라 **첫 답장이 작성되어 교환이 시작됐다**는 뜻입니다.

## 현재 제공하는 기능

- 회원가입·로그인, 내 정보 조회, 회원 탈퇴. 로그인 후에는 JWT로 사용자를 확인합니다.
- 일기 작성·상세 조회·수정·논리 삭제·복구. 내 일기 목록은 페이지, 날짜 범위, 기분으로 조회할 수 있습니다.
- 랜덤 일기 전달, 받은 일기 확인, 번갈아 답장하기, 거절·취소·재매칭.
- 답장 기한이 지난 교환의 자동 만료와 상대 차단·해제.

AI 추천과 유료 기능은 아이디어 단계이며, 현재 API에는 구현되어 있지 않습니다.

## API 한눈에 보기

회원가입·로그인·중복 확인을 제외한 API에는 `Authorization: Bearer {token}` 헤더가 필요합니다. 사용자 ID는 요청 본문에서 받지 않고 로그인 정보로 확인합니다.

| 구분 | 요청 | 하는 일 |
| --- | --- | --- |
| 계정 | `POST /api/users/signup` | 회원가입 |
| 계정 | `POST /api/users/login` | 로그인 및 JWT 발급 |
| 계정 | `GET /api/users/me` | 내 정보 조회 |
| 계정 | `POST /api/users/me/withdraw` | 회원 탈퇴 |
| 일기 | `POST /api/diaries` | 일기 작성 및 상대에게 전달 시도 |
| 일기 | `GET /api/diaries/history` | 내 일기 목록 조회 (`page`, `size`, `fromDate`, `toDate`, `mood` 선택 가능) |
| 일기 | `GET /api/diaries/{diaryId}` | 내 일기 상세 조회 |
| 일기 | `PUT /api/diaries/{diaryId}` | 일기 수정 |
| 일기 | `DELETE /api/diaries/{diaryId}` | 일기 논리 삭제 |
| 일기 | `PATCH /api/diaries/{diaryId}/restore` | 삭제한 일기 복구 |
| 교환 | `GET /api/matches/inbox` | 현재 내 답장 차례인 교환 조회 |
| 교환 | `GET /api/matches` | 내가 보냈거나 받은 교환과 상태 조회 |
| 교환 | `GET /api/diaries/{diaryId}/exchange` | 해당 일기의 교환 상태 조회 |
| 교환 | `POST /api/matches/{exchangeId}/reply` | 내 차례에 답장 작성 |
| 교환 | `POST /api/matches/{exchangeId}/reject` | 현재 교환 거절 |
| 교환 | `POST /api/matches` | 일기 ID로 재매칭 시도 |
| 교환 | `DELETE /api/matches/{exchangeId}` | 진행 중인 교환 취소 |
| 차단 | `POST /api/matches/blocks/{blockedUserId}` | 상대 차단 |
| 차단 | `GET /api/matches/blocks` | 차단한 사용자 목록 조회 |
| 차단 | `DELETE /api/matches/blocks/{blockedUserId}` | 차단 해제 |

일기 작성과 답장 요청에는 `diaryDate`, `title`, `content`가 필요하고 `mood`는 선택값입니다. 일기 작성 응답의 `exchange`가 `null`이면 현재 전달 가능한 상대가 없는 상태입니다. 교환 응답의 `nextReplyUserId`는 다음 답장을 쓸 사용자이며, `messages`에는 주고받은 답장이 순서대로 담깁니다. 재매칭은 자동으로 진행되지 않으며 작성자가 `POST /api/matches`에 `{"diaryId": 1}`을 보내 시도합니다.

## 로컬에서 실행하기

Java 21과 MySQL이 필요합니다. 먼저 사용할 데이터베이스를 만들고, 프로젝트 루트에서 환경변수 파일을 준비합니다.

```bash
cp .env.example .env
```

`.env`의 `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`를 자신의 MySQL 설정에 맞게 바꾸고, `JWT_SECRET_KEY`에는 충분히 긴 비밀키를 넣습니다. `.env`는 Git에 포함되지 않습니다.

```bash
./gradlew bootRun
```

기본 포트는 `8080`입니다. 테스트는 `./gradlew test`로 실행할 수 있습니다. 개발 환경에서는 JPA가 새 테이블·컬럼을 갱신하도록 설정되어 있습니다. 활성 일기의 날짜별 중복을 DB에서도 막으려면 [활성 일기 인덱스 SQL](src/main/resources/db/active_diary_unique.sql)을 별도로 확인해 적용해야 합니다.

## 사용 기술

Java 21, Spring Boot, Spring Security·JWT, Spring Data JPA, MySQL, Gradle을 사용합니다. 프론트엔드는 이 저장소에 포함되어 있지 않습니다.

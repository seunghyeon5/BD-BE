# Diary

일기를 쓰고 다른 사람이 쓴 일기에 답장할 수 있는 프로젝트입니다. 내가 일기를 작성하면 무작위로 연결된 사람에게 전달되고 상대가 답장을 쓰면 그때부터 서로의 이야기를 일기로 이어갈 수 있습니다.

## 일기는 어떻게 교환되나요?

예를 들어 A가 일기를 작성하면, 일기를 받을 수 있는 B에게 전달됩니다. B는 24시간 안에 답장을 쓰거나 교환을 거절할 수 있습니다. 답장을 쓰면 이번에는 A의 차례가 되고, 다시 24시간이 주어집니다. 이렇게 두 사람이 번갈아 답장하며 교환을 이어갑니다.

자기 차례에 24시간 동안 답장하지 않으면 교환은 만료되고 연결이 종료됩니다. 처음 일기를 보낼 때 받을 사람이 없거나 교환이 만료된 경우에는, 작성자가 같은 일기로 다시 상대를 찾을 수 있습니다. 새 일기를 전달할 때는 상대에게 이미 답장할 차례인 교환이 있는지 확인합니다.

## 지금 할 수 있는 것

- 일기를 작성하고, 지난 일기를 날짜나 기분별로 찾아볼 수 있습니다. 일기를 수정하거나 삭제한 뒤 복구하는 것도 가능합니다. 삭제한 날짜에는 새 일기를 다시 쓸 수 있습니다.
- 일기를 무작위로 전달하고, 받은 일기에 답장하거나 교환을 거절할 수 있습니다. 이어가고 싶지 않은 교환은 취소할 수 있습니다.
- 원하지 않는 상대를 차단하고, 차단 목록에서 다시 해제할 수 있습니다.
- 회원가입과 로그인 후 자신의 일기와 교환 내역을 확인할 수 있습니다.

AI 추천과 유료 기능은 아직 구현 전인 아이디어입니다.

## 주요 API

회원가입과 로그인 후 발급받은 토큰을 `Authorization: Bearer {token}` 헤더에 담아 요청합니다. 회원가입·로그인·이메일 및 닉네임 중복 확인은 토큰 없이 사용할 수 있습니다.

| 구분 | 요청 | 설명 |
| --- | --- | --- |
| 계정 | `POST /api/users/signup` | 회원가입 |
| 계정 | `POST /api/users/login` | 로그인 |
| 계정 | `GET /api/users/exist-email`, `GET /api/users/exist-nickname` | 이메일·닉네임 중복 확인 |
| 계정 | `GET /api/users/me`, `POST /api/users/me/withdraw` | 내 정보 조회·회원 탈퇴 |
| 일기 | `POST /api/diaries` | 일기 작성 및 상대에게 전달 |
| 일기 | `GET /api/diaries/history`, `GET /api/diaries/{diaryId}` | 내 일기 목록·상세 조회 |
| 일기 | `PUT /api/diaries/{diaryId}`, `DELETE /api/diaries/{diaryId}` | 일기 수정·삭제 |
| 일기 | `PATCH /api/diaries/{diaryId}/restore` | 삭제한 일기 복구 |
| 교환 | `GET /api/matches/inbox`, `GET /api/matches` | 답장할 일기·내 교환 목록 조회 |
| 교환 | `GET /api/diaries/{diaryId}/exchange` | 내가 쓴 일기의 교환 내역 조회 |
| 교환 | `POST /api/matches/{exchangeId}/reply` | 내 차례에 답장 작성 |
| 교환 | `POST /api/matches/{exchangeId}/reject`, `DELETE /api/matches/{exchangeId}` | 교환 거절·취소 |
| 교환 | `POST /api/matches` | 상대를 다시 찾기 |
| 차단 | `POST /api/matches/blocks/{blockedUserId}` | 상대 차단 |
| 차단 | `GET /api/matches/blocks`, `DELETE /api/matches/blocks/{blockedUserId}` | 차단 목록 조회·차단 해제 |

일기 작성과 답장에는 `diaryDate`, `title`, `content`를 보내고, `mood`는 원하는 경우에만 넣으면 됩니다. 재매칭은 `POST /api/matches`에 `{"diaryId": 1}`처럼 기존 일기의 ID를 보내면 됩니다. 일기 작성 응답에서 `exchange`가 `null`이면 지금은 전달할 상대가 없다는 뜻입니다.

교환 상태의 `PENDING`은 첫 답장을 기다리는 중이고, `COMPLETED`는 첫 답장이 작성되어 교환을 이어가는 중입니다. 답장 기한이 지나면 `EXPIRED`, 거절하면 `REJECTED`, 취소하면 `CANCELLED`가 됩니다. `COMPLETED` 상태에서도 다음 차례에 답장이 오지 않으면 `EXPIRED`로 바뀝니다.

## 실행 방법

Java 21과 MySQL이 필요합니다. 먼저 사용할 데이터베이스를 만들고, 프로젝트 루트에서 환경변수 파일을 준비합니다.

```bash
cp .env.example .env
```

`.env`의 `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`를 자신의 MySQL 설정에 맞게 바꾸고 `JWT_SECRET_KEY`를 설정합니다. 그다음 실행합니다.

```bash
./gradlew bootRun
```

기본 포트는 `8080`이고, 테스트는 `./gradlew test`로 실행할 수 있습니다. 같은 날짜에 활성 일기가 중복 저장되는 것을 DB에서도 막으려면 [활성 일기 인덱스 SQL](src/main/resources/db/active_diary_unique.sql)을 확인해 적용해야 합니다.

## 사용 기술

Java 21, Spring Boot, Spring Security·JWT, Spring Data JPA, MySQL, Gradle

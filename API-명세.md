# API 명세

- Base URL: `https://dorandoranchat.duckdns.org`
- 형식: JSON (`Content-Type: application/json`)
- 인증: 로그인 후 받은 토큰을 헤더에 넣습니다.

```
Authorization: Bearer <token>
```

## 엔드포인트 목록

### 인증

| 메서드 | 경로 | 권한 | 설명 |
|---|---|---|---|
| POST | `/auth/elder` | - | 어르신 시작 |
| POST | `/auth/signup` | - | 보호자 가입 |
| POST | `/auth/login` | - | 보호자 로그인 |

### 연결 · 동의

| 메서드 | 경로 | 권한 | 설명 |
|---|---|---|---|
| POST | `/me/invite-codes` | 어르신 | 연결 코드 발급 (6자리, 30분) |
| POST | `/links` | 보호자 | 코드로 연결 |
| GET | `/links` | 공통 | 연결 목록 |
| DELETE | `/links/{link_id}` | 공통 | 연결 해제 |
| GET | `/categories` | 공통 | 공유 항목 목록 |
| GET | `/me/consents` | 어르신 | 보호자별 동의 상태 |
| PUT | `/me/consents` | 어르신 | 동의 변경 |

### 대화 · 놀이

| 메서드 | 경로 | 권한 | 설명 |
|---|---|---|---|
| POST | `/conversations` | 어르신 | 대화 시작 |
| POST | `/conversations/{cid}/turns` | 어르신 | 발화 전송 |
| POST | `/conversations/{cid}/end` | 어르신 | 대화 종료 |
| POST | `/conversations/{cid}/play` | 어르신 | 놀이 시작 |
| POST | `/conversations/{cid}/play/stop` | 어르신 | 놀이 종료 |
| GET | `/me/conversations` | 어르신 | 대화 목록 |
| GET | `/me/conversations/{cid}/turns` | 어르신 | 대화 내용 |

### 기억 · 놀이 기록

| 메서드 | 경로 | 권한 | 설명 |
|---|---|---|---|
| GET | `/me/memories` | 어르신 | 기억 목록 |
| DELETE | `/me/memories/{mid}` | 어르신 | 기억 삭제 |
| GET | `/quiz/categories` | 공통 | 퀴즈 분야 |
| GET | `/me/plays/stats` | 어르신 | 놀이 참여 통계 |

### 보호자

| 메서드 | 경로 | 권한 | 설명 |
|---|---|---|---|
| GET | `/elders/{elder_id}/days/{day}` | 보호자 | 하루 요약 (동의 항목만) |
| GET | `/elders/{elder_id}/days` | 보호자 | 날짜별 요약 목록 |

### 기타

| 메서드 | 경로 | 권한 | 설명 |
|---|---|---|---|
| POST | `/devices` | 공통 | 푸시 토큰 등록 |
| DELETE | `/me` | 공통 | 탈퇴 (모든 데이터 삭제) |
| GET | `/health` | - | 서버 상태 확인 |

## 주요 요청 · 응답

### `POST /auth/elder`

```json
// 요청
{ "name": "홍길순" }

// 응답
{ "token": "eyJhbGciOi...", "user_id": 21, "role": "ELDER" }
```

### `POST /auth/signup`

```json
// 요청
{ "name": "홍보호", "email": "guardian@example.com", "password": "******" }
```

응답 형식은 `/auth/elder`와 같으며 `role`은 `GUARDIAN`입니다.

### `POST /conversations`

```json
// 응답
{ "conversation_id": 57, "say": "안녕하세요! 오늘은 어떻게 지내셨어요?" }
```

### `POST /conversations/{cid}/turns`

```json
// 요청
{ "text": "점심에 된장찌개 먹었어. 기분이 좋아." }

// 응답
{
  "say": "된장찌개를 맛있게 드셨군요. 기분이 좋으시다니 저도 기뻐요.",
  "ended": false,
  "play": null,
  "saved": { "memories": 0, "daily": 2, "rejected": 0 }
}
```

| 필드 | 설명 |
|---|---|
| `say` | 앱이 표시하고 읽어 줄 문장 |
| `ended` | `true`면 AI가 대화를 마무리함 |
| `play` | 진행 중인 놀이 상태 (없으면 `null`) |
| `saved` | 이번 턴에 저장된 기억·일상 정보 수, 근거 부족으로 버린 후보 수 |

### `POST /conversations/{cid}/play`

```json
// 요청
{ "kind": "QUIZ", "quiz_category": "PROVERB" }

// 응답
{
  "say": "속담을 이어 볼까요? 백지장도, 그다음은 무엇일까요?",
  "play": { "session_id": 12, "kind": "QUIZ", "quiz_category": "PROVERB",
            "question": "속담을 이어 볼까요? 백지장도, 그다음은 무엇일까요?", "answered": 0, "correct": 0 }
}
```

`kind`는 `RECALL`(추억 이야기) 또는 `QUIZ`(퀴즈)입니다.

### `PUT /me/consents`

```json
// 요청
[
  { "link_id": 3, "category": "MEAL", "granted": true },
  { "link_id": 3, "category": "MOOD", "granted": true }
]
```

`category`: `MEAL`(식사), `MOOD`(기분), `ACTIVITY`(활동), `HEALTH`(건강 관련 언급), `PLAY`(놀이 참여)

### `GET /elders/{elder_id}/days/{day}`

```json
// 응답 (식사·기분·놀이만 허락한 경우)
{
  "day": "2026-12-12",
  "items": [
    { "category": "MEAL", "label": "식사", "summary": "딸이 사 온 김밥과 떡국을 먹음" },
    { "category": "MOOD", "label": "기분", "summary": "기분이 아주 좋음" }
  ],
  "play": [
    { "kind": "QUIZ", "sessions": 1, "completed": 1, "quiz_answered": 3, "quiz_correct": 2 }
  ],
  "hidden_categories": ["ACTIVITY", "HEALTH"]
}
```

## 오류 응답

오류는 아래 형식으로 돌려줍니다.

```json
{ "detail": "로그인이 필요합니다" }
```

| 코드 | 의미 | 예 |
|---|---|---|
| 400 | 잘못된 요청 | 코드가 틀렸거나 만료됨 |
| 401 | 인증 실패 | 토큰 없음·만료, 탈퇴한 계정 |
| 403 | 권한 없음 | 연결되지 않은 어르신 조회, 보호자가 어르신 전용 API 호출 |
| 404 | 대상 없음 | 대화·기억·연결을 찾을 수 없음 |
| 409 | 중복 | 이미 가입된 이메일 |
| 410 | 종료됨 | 이미 끝난 대화에 발화 전송 |
| 422 | 형식 오류 | 필수 값 누락, 길이 초과 |
| 429 | 횟수 초과 | 요청 제한 초과 (`Retry-After` 헤더 포함) |

## 요청 제한

| 대상 | 제한 |
|---|---|
| AI 호출 (어르신 1명) | 1분 30회, 하루 600회 |
| AI 호출 (서버 전체) | 하루 20,000회 |
| 가입 | IP당 1시간 10회 |
| 로그인 실패 | IP·이메일별 10분 10회 |
| 연결 코드 입력 | 보호자당 10분 5회 |
| 요청 크기 | 64KB, 발화 1,000자 |

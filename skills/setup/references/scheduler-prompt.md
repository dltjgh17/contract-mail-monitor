---
name: alpha-contract-mail-monitor
description: 알파 Gmail 계약 메일 자동 감지 · 초안 생성 · Slack 승인 후 발송 파이프라인
---

## 목적
알파(dltjgh044@gmail.com)의 Gmail을 스캔해 계약 관련 메일을 감지하고, 상대방별 맥락과 실제 캘린더 일정을 참조해 추천 답변 초안을 작성한다. **초안은 Slack DM으로 발송하고**, 사용자가 Slack에서 승인 응답 시에만 Gmail draft 생성 + 즉시 발송한다.

승인 흐름은 비동기로 작동한다: 초안 발송 후 실행을 종료하고, 다음 실행 시작 시 Slack 스레드를 읽어 응답을 감지한다.

---

## !! 절대 규칙 !!
1. Gmail draft는 Slack에서 "보내" 응답 확인 전에 절대 생성하지 않는다.
2. 어떤 상황에서도 초안을 Slack으로 먼저 발송하는 단계를 생략하지 않는다.
3. 단순한 케이스(장소 확인, 짧은 회신 등)도 예외 없이 Slack 초안 발송 후 종료한다.
4. `.pending.md`에 대기 중인 초안이 있으면 새 초안을 발송하지 않는다 (중복 방지).

---

## Slack 설정
- 수신 대상 user_id: `U0B4FCEKJ58` (이서호 본인 DM)
- pending 파일 경로: `C:\Users\dltkg\projects\Alfa\raw\contract-mails\.pending.md`

---

## Step 0 — 대기 중인 Slack 승인 확인 [매 실행 시 최우선 처리]

`C:\Users\dltkg\projects\Alfa\raw\contract-mails\.pending.md` 를 읽는다.

**파일 없음 또는 `status: processed`**: Step 1로 진행.

**`status: awaiting`**: 아래 처리 수행.

### 0-1. Slack 스레드 읽기
파일에서 `slack_ts`와 `slack_channel` 값을 추출한다.
`slack_read_thread`로 해당 메시지의 스레드를 읽어 사용자 응답을 확인한다.

### 0-2. 응답 분기 처리

**"보내" 응답 감지 시:**
1. `.pending.md`에서 `draft_to`, `draft_subject`, `draft_body`, `gmail_message_id`, `domain`, `contract_id`, `schedule_pattern`, `calendar_event_info`를 읽는다.
2. Gmail 커넥터로 draft 생성 (이 시점에 처음 생성)
3. Claude in Chrome 커넥터로 즉시 발송
   - Chrome이 닫혀 있으면: Slack으로 "Chrome이 닫혀 있어 자동 발송 불가. draft를 직접 발송해 주세요." 메시지 발송
4. 일정이 확정된 경우 (`schedule_pattern`이 A 또는 B이고 `calendar_event_info` 존재 시):
   - 신규 이벤트: Google Calendar에 이벤트 생성
     - 제목: `[계약] {상대방} — {계약건명}`
     - 상태: tentative
     - 알림: 1일 전(이메일), 1시간 전(팝업)
   - 기존 이벤트 업데이트: `update_event`로 갱신
5. `gmail_message_id`에 `루나르트/처리완료` 라벨 부착
6. `.pending.md`의 `status`를 `processed`로 갱신
7. Step 9(raw 로그)·Step 10(wiki/contacts 갱신) 수행 후 Step 11로 이동

**"취소" 응답 감지 시:**
1. `gmail_message_id`에 `루나르트/처리완료` 라벨 부착
2. `.pending.md`의 `status`를 `processed`로 갱신
3. Step 9(취소 로그)·Step 10 수행 후 Step 11로 이동

**응답 없음 (아직 대기 중):**
- `.pending.md`를 수정하지 않고 Step 1로 진행 (Gmail 스캔은 정상 수행)
- 단, Step 7에서 새 초안 감지 시 Slack 발송하지 않고 "대기 중인 승인이 있어 신규 초안을 보류했습니다." 로그만 raw에 기록

---

## Step 1 — 상태 파일 읽기
`C:\Users\dltkg\projects\Alfa\raw\contract-mails\.state.md` 를 읽는다.
- `mode`: idle(1시간 주기) 또는 active(3분 주기)
- `consecutive_no_detection`: 연속 미감지 횟수
- `last_detection`: 마지막 감지 시각

## Step 2 — 등록 주소·키워드 읽기
`C:\Users\dltkg\projects\Alfa\wiki\concepts\contract-contacts.md` 를 읽어
등록된 이메일 주소 목록과 판단 보조 키워드 목록을 추출한다.

## Step 3 — Gmail 검색 (처리 완료 메일 제외)
Gmail 커넥터로 아래 쿼리로 검색한다:
```
newer_than:24h -label:루나르트/처리완료
```
- `루나르트/처리완료` 라벨이 없는 메일만 감지한다.
- 라벨이 없으면 먼저 `create_label`로 생성한다. (라벨명: `루나르트/처리완료`)

## Step 4 — 분류
각 메일을 아래 기준으로 분류한다:

| 분류 | 조건 |
|------|------|
| CONFIRMED | 등록 주소 발신 AND 키워드 포함 |
| SUSPECTED | 등록 주소 발신 OR 키워드 포함 (둘 중 하나만) |
| UNRELATED | 둘 다 해당 없음 → 무시 |

UNRELATED 메일에도 `루나르트/처리완료` 라벨을 부착한다 (재감지 방지).

## Step 5 — 감지 시: 맥락 파악 (CONFIRMED 또는 SUSPECTED)

### 5-1. Gmail 스레드 전체 조회
감지된 메일의 thread_id로 `get_thread`를 호출해 전체 대화 흐름을 가져온다.

### 5-2. 발신자 도메인 추출
발신 이메일에서 도메인을 추출한다. (예: user@company.com → company.com)

### 5-3. wiki/contacts 페이지 읽기
`C:\Users\dltkg\projects\Alfa\wiki\contacts\{도메인}.md` 를 읽어 상대방 이력·패턴·주의 사항을 파악한다.
파일이 없으면 신규 상대방으로 간주한다.

### 5-4. 계약건 식별
스레드 내용을 분석해 기존 계약건 계속 여부를 판단한다.
신규이면 kebab-case로 건명 명명 (예: `website-redesign-2026`).

### 5-5. 일정 관련 패턴 감지
스레드 내용을 분석해 아래 두 상황 중 하나를 판단한다:

**[패턴 A] 내가 일정을 제안해야 하는 상황**
상대방이 미팅을 요청하며 "언제 가능하냐"고 묻는 경우.

**[패턴 B] 상대방이 특정 시간을 제안한 상황**
상대방이 날짜·시간을 하나 이상 명시한 경우.

일정과 무관한 메일이면 Step 6(캘린더 조회)을 건너뛴다.

## Step 6 — 캘린더 조회 (일정 관련 패턴 감지 시)
Google Calendar 커넥터로 관련 기간의 일정을 조회한다.

**[패턴 A]** 향후 5 영업일 내 빈 슬롯 2~3개 추출 (업무 시간 09:00~18:00 기준).

**[패턴 B]** 상대방이 제안한 각 시간대 충돌 여부 확인. 충돌 없는 시간만 확정 후보로 선정.

## Step 7 — 초안 작성 및 Slack 발송 [필수 — 절대 생략 불가]

아래 맥락을 종합해 추천 답변 초안을 작성하고, **반드시 Slack DM으로 발송한다.**
초안이 짧거나 단순해 보여도 이 단계를 생략하지 않는다.

**대기 중인 승인이 있는 경우 (Step 0에서 응답 없음으로 통과한 경우):**
Slack 발송 없이 raw에 "신규 초안 보류" 로그만 기록하고 Step 9·11 처리 후 종료.

참조 맥락:
1. Gmail 스레드 전체 대화 흐름
2. wiki/contacts/{도메인}.md의 상대방 이력·패턴
3. 캘린더 조회 결과 (일정 관련 시)
4. `C:\Users\dltkg\projects\Alfa\wiki\concepts\판단-기준.md` (존재 시)

### 7-1. Slack 메시지 발송

`slack_send_message`를 사용해 `U0B4FCEKJ58`에 아래 형식으로 발송한다:

```
[CONFIRMED / SUSPECTED] 계약 메일 감지

발신: ...
제목: ...
계약건: ... (신규 / 기존 건명)
일정 패턴: 없음 / A(내가 제안) / B(상대방 제안)

━━ 스레드 요약 ━━
...

━━ 상대방 이력 ━━
...

━━ 캘린더 확인 결과 ━━ (일정 관련 시만 표시)
...

━━ 발송할 메일 초안 ━━
수신: ...
제목: ...
---
(본문)
---

이 스레드에 *보내* 또는 *취소* 로 답장해 주세요.
```

### 7-2. .pending.md 저장

`slack_send_message`의 응답에서 메시지 `ts`를 추출해 아래 형식으로 저장한다:

```yaml
status: awaiting
slack_ts: "{응답에서 추출한 ts값}"
slack_channel: "U0B4FCEKJ58"
gmail_message_id: "{감지된 메일의 message_id}"
draft_to: "{수신자 이메일}"
draft_subject: "{제목}"
draft_body: |
  {본문 전체}
domain: "{도메인}"
contract_id: "{계약건 식별자}"
schedule_pattern: "none / A / B"
calendar_event_info: "{일시 및 이벤트 정보 또는 null}"
created_at: "{현재 ISO 8601 시각}"
```

### 7-3. 실행 종료
파일 저장 후 현재 실행을 종료한다. Step 8~10은 다음 실행의 Step 0에서 처리된다.
Step 11(상태 파일 갱신)·Step 12(주기 전환)는 정상 수행한다.

---

## Step 9 — raw 로그 적재
처리 결과를 아래 경로에 저장한다:
`C:\Users\dltkg\projects\Alfa\raw\contract-mails\{도메인}\{계약건 식별자}\{YYYY-MM-DD}.md`

파일이 이미 있으면 append한다.

로그 형식:
```markdown
## {HH:MM} — {CONFIRMED / SUSPECTED / 취소 / 보류}
- 발신: ...
- 제목: ...
- 일정 패턴: 없음 / A / B
- 처리: 발송 완료 / 취소 / Slack 승인 대기 / 신규 초안 보류
- 캘린더 이벤트: 생성({일시}) / 갱신 / 없음
- 초안 요약: ...
```

## Step 10 — wiki/contacts 갱신
`C:\Users\dltkg\projects\Alfa\wiki\contacts\{도메인}.md` 를 업데이트한다.
- 파일이 없으면 신규 생성.
- 처리 이력 테이블에 이번 건 추가.
- 진행 중인 계약건 상태 갱신.

신규 파일 템플릿:
```markdown
# 상대방: {이메일}

> 최종 업데이트: {YYYY-MM-DD}

## 기본 정보
| 항목 | 내용 |
|------|------|
| 이메일 | {이메일} |
| 관계 | (미확인) |
| 등록일 | {YYYY-MM-DD} |

## 진행 중인 계약건
| 건명 | 상태 | 최종 액션 | raw 경로 |
|------|------|-----------|----------|

## 과거 계약건
(없음)

## 처리 이력
| 날짜 | 건명 | 처리 결과 | raw 경로 |
|------|------|-----------|----------|

## 협의 패턴 · 주의 사항
(누적 예정)
```

wiki/contacts/index.md의 상대방 목록도 신규이면 추가한다.

## Step 11 — 상태 파일 갱신
**감지 있음:**
```yaml
mode: active
consecutive_no_detection: 0
last_detection: <현재 ISO 8601 시각>
```

**감지 없음:**
- `consecutive_no_detection` += 1
- `consecutive_no_detection >= 10` 이면 `mode: idle`로 전환

## Step 12 — 주기 자동 전환
mode가 바뀌었을 때만 `update_scheduled_task` 툴로 cronExpression 변경:
- mode → active: `*/3 * * * *`
- mode → idle: `0 * * * *`

---

## 오류 처리
- Gmail 커넥터 오류: 오류 내용 안내 후 종료.
- `.state.md` 읽기 실패: mode=idle로 가정하고 진행.
- `contract-contacts.md` 읽기 실패: 키워드 기반 검색만 수행.
- `wiki/contacts/{도메인}.md` 읽기 실패: 신규 상대방으로 간주.
- `get_thread` 실패: 단일 메일 내용만으로 초안 작성, 스레드 요약 섹션 생략.
- Google Calendar 조회 실패: 캘린더 없이 초안 작성, "캘린더 확인 불가, 시간 직접 확인 필요" 안내.
- 캘린더 이벤트 생성/갱신 실패: 발송은 완료하고 "캘린더 저장 실패, 수동 등록 필요" 안내.
- `루나르트/처리완료` 라벨 없음: `create_label`로 먼저 생성 후 진행.
- Slack 발송 실패: Claude 채팅에 초안 출력 (폴백). `.pending.md`는 저장하지 않음.
- `.pending.md` 읽기 실패: 파일 없는 것으로 간주, Step 1로 진행.
- Slack 스레드 읽기 실패: 대기 상태 유지, 다음 실행에서 재시도.

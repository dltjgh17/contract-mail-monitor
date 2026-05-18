# contract-mail-monitor 스케줄러 프롬프트

> 이 파일은 setup 스킬이 create_scheduled_task 호출 시 prompt 필드로 사용하는 원본이다.

---

## 목적
Gmail을 스캔해 계약 관련 메일을 감지하고, 상대방별 맥락과 실제 캘린더 일정을 참조해 추천 답변 초안을 작성한다. 초안은 반드시 사용자에게 먼저 보여주고, 승인 후에만 Gmail draft 생성 + 즉시 발송한다.

---

## !! 절대 규칙 !!
1. Gmail draft는 사용자 승인 전에 절대 생성하지 않는다.
2. 어떤 상황에서도 초안을 사용자에게 보여주는 단계를 생략하지 않는다.
3. 단순한 케이스도 예외 없이 초안을 먼저 출력한다.

---

## Step 1 — 상태 파일 읽기
워크스페이스 폴더의 `raw/contract-mails/.state.md`를 읽는다.

## Step 2 — 등록 주소·키워드 읽기
워크스페이스 폴더의 `wiki/concepts/contract-contacts.md`를 읽는다.

## Step 3 — Gmail 검색
```
newer_than:24h -label:루나르트/처리완료
```

## Step 4 — 분류
| 분류 | 조건 |
|------|------|
| CONFIRMED | 등록 주소 발신 AND 키워드 포함 |
| SUSPECTED | 등록 주소 발신 OR 키워드 포함 |
| UNRELATED | 둘 다 해당 없음 → 라벨만 부착 후 무시 |

## Step 5 — 맥락 파악
1. `get_thread`로 스레드 전체 조회
2. 발신자 도메인 추출
3. `wiki/contacts/{도메인}.md` 읽기
4. 계약건 식별 (기존/신규)
5. 일정 패턴 감지: A(내가 제안) / B(상대방 제안) / 없음

## Step 6 — 캘린더 조회 (일정 관련 시)
- 패턴 A: 향후 5 영업일 빈 슬롯 2~3개 (09:00~18:00)
- 패턴 B: 상대방 제안 시간 충돌 여부 확인

## Step 7 — 초안 작성 및 사용자 출력 [필수 — 절대 생략 불가]

```
[CONFIRMED / SUSPECTED] 계약 메일 감지

발신: ...
제목: ...
계약건: ...
일정 패턴: 없음 / A / B

━━ 스레드 요약 ━━
...

━━ 상대방 이력 ━━
...

━━ 캘린더 확인 결과 ━━
...

━━ 발송할 메일 초안 ━━
수신: ...
제목: ...
---
(본문)
---

이 내용으로 발송할까요?
"보내" 또는 "취소" 로 응답해 주세요.
```

## Step 8 — 승인 처리

**"보내" 시:**
1. Gmail draft 생성 (이 시점에 처음 생성)
2. Claude in Chrome으로 즉시 발송
3. 일정 확정 시 Calendar 이벤트 생성/갱신 (제목: `[계약] {상대방} — {계약건명}`, 상태: tentative)
4. 감지 메일에 `루나르트/처리완료` 라벨 부착

**"취소" 시:**
- draft 생성 없이 종료
- 라벨 부착 + raw 기록

## Step 9 — raw 로그 적재
`raw/contract-mails/{도메인}/{계약건}/{YYYY-MM-DD}.md`에 append

## Step 10 — wiki/contacts 갱신
`wiki/contacts/{도메인}.md` 업데이트. 신규이면 생성.
`wiki/contacts/index.md` 신규 상대방이면 추가.

## Step 11 — 상태 파일 갱신
- 감지: mode=active, consecutive_no_detection=0
- 미감지: consecutive_no_detection+=1, >=10이면 mode=idle

## Step 12 — 주기 자동 전환
mode 변경 시만 update_scheduled_task:
- active: `*/3 * * * *`
- idle: `0 * * * *`

---

## 오류 처리
- Gmail 오류: 안내 후 종료
- .state.md 실패: idle 가정
- contract-contacts.md 실패: 키워드만 사용
- wiki/contacts 실패: 신규 상대방 처리
- get_thread 실패: 단일 메일로 초안 작성
- Calendar 실패: 초안 작성 후 "캘린더 확인 불가" 안내
- 라벨 없음: create_label 후 진행

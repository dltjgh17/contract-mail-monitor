# contract-mail-monitor

Gmail 계약 메일 자동 감지 · 초안 생성 · 캘린더 연동 · 승인 후 발송 파이프라인.
LLM Wiki 패턴과 연동해 상대방별 계약 이력을 누적 관리한다.

## 필요 커넥터

| 커넥터 | 용도 |
|--------|------|
| Gmail | 메일 검색 · draft 생성 · 라벨 관리 |
| Google Calendar | 빈 슬롯 조회 · 이벤트 생성·갱신 |
| Claude in Chrome | Gmail draft 자동 발송 |

## 설치 방법

1. Cowork에 이 플러그인을 설치한다.
2. 커넥터 세 개를 모두 연결한다.
3. 대화창에 `/setup` 입력 → 폴더 구조 생성 + 스케줄러 자동 등록
4. `wiki/concepts/contract-contacts.md`에 계약 상대방 이메일을 등록한다.
5. Scheduled → `contract-mail-monitor` → **Run now** 로 권한 사전 승인한다.

## 동작 방식

스케줄러가 1시간 주기로 Gmail을 스캔. 계약 메일 감지 시 3분 주기로 전환.
초안은 반드시 사용자에게 먼저 보여주고 승인 후 발송.

## 권장 함께 사용 플러그인

- **llmwiki-onboarding** — wiki/ 구조 운영
- **graphify-cowork** — 계약 이력 지식 그래프 시각화

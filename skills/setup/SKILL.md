---
name: setup
description: >
  contract-mail-monitor 플러그인 초기 설정. Gmail 계약 메일 감지 스케줄러를 등록하고
  필요한 폴더 구조와 설정 파일을 자동 생성한다.
  트리거: /setup, "계약 메일 모니터 설치", "스케줄러 설치", "contract monitor setup"
---

# contract-mail-monitor 설치 스킬

현재 Cowork 워크스페이스에 계약 메일 감지 파이프라인을 설치한다.

## 사전 확인

실행 전 아래 항목이 연결되어 있는지 확인한다. 없으면 사용자에게 알리고 중단한다.

- Gmail 커넥터
- Google Calendar 커넥터
- Claude in Chrome 커넥터

## Step 1 — 워크스페이스 폴더 확인

현재 Cowork에 선택된 워크스페이스 폴더를 확인한다.
이하 모든 파일은 해당 폴더를 루트로 생성한다.

## Step 2 — 폴더 구조 생성

아래 구조가 없으면 생성한다. 이미 있으면 덮어쓰지 않는다.

```
raw/
└── contract-mails/
    └── .state.md

wiki/
├── contacts/
│   └── index.md
└── concepts/
    └── contract-contacts.md
```

### raw/contract-mails/.state.md 초기값

```yaml
---
mode: idle
consecutive_no_detection: 0
last_detection: null
---
```

### wiki/contacts/index.md 초기값

```markdown
# Contacts Index

> 계약 메일 상대방별 히스토리 페이지 목록.

## 등록된 상대방

| 도메인 | 관계 | 페이지 |
|--------|------|--------|
```

### wiki/concepts/contract-contacts.md 초기값

```markdown
# Contract Contacts

> 계약 관련 메일이 오가는 상대방 주소 등록 목록.

## 등록된 주소

| 주소 | 관계 | 등록일 | 비고 |
|------|------|--------|------|

## 판단 보조 키워드

- 계약, contract, 협의, 조건, 검토, 승인, 서명, 견적, 발주, 납품
```

## Step 3 — Gmail 라벨 생성

Gmail 커넥터의 `create_label`로 `루나르트/처리완료` 라벨을 생성한다.
이미 존재하면 건너뛴다.

## Step 4 — 스케줄러 등록

`create_scheduled_task`를 호출해 스케줄러를 등록한다.

- taskId: `contract-mail-monitor`
- cronExpression: `0 * * * *`
- description: `Gmail 계약 메일 자동 감지 · 초안 생성 · 승인 후 발송`
- prompt: `references/scheduler-prompt.md` 전체 내용을 그대로 사용

이미 같은 taskId로 등록된 태스크가 있으면 `update_scheduled_task`로 프롬프트를 갱신한다.

## Step 5 — 설치 완료 출력

```
contract-mail-monitor 설치 완료

생성된 파일:
  - raw/contract-mails/.state.md
  - wiki/contacts/index.md
  - wiki/concepts/contract-contacts.md

Gmail 라벨: 루나르트/처리완료 생성 완료
스케줄러: contract-mail-monitor 등록 완료 (1시간 주기)

다음 단계:
  1. wiki/concepts/contract-contacts.md 에 계약 상대방 이메일 주소를 등록하세요.
  2. Scheduled → contract-mail-monitor → Run now 로 권한 사전 승인하세요.
```

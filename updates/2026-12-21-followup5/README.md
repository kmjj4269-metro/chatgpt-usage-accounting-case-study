# 후속편 5 / Follow-up 5 — 고객지원의 공식 답변과 추가 사용량 관측
2026-12-21 KST (UTC+9) | 후속편 5 / Follow-up 5

원래의 사례 기록: [2026-12-20](https://github.com/kmjj4269-metro/chatgpt-usage-accounting-case-study/tree/main/updates/2026-12-20) · [후속편 1~4](https://github.com/kmjj4269-metro/chatgpt-usage-accounting-case-study/tree/main/updates/2026-12-20-followup).

**핵심 질문:** 유료 서비스의 이용을 제한하는 사용량 산정이 정확했는지 고객과 제공자가 어떤 근거로 검증할 수 있는가?

## 1. 공식 이메일 연대기 (KST)

| 시각 | 송수신 | 요지 |
|---|---|---|
| 12/20 18:41:31 | 발신 | 11/26 최초 신고 이후 미해결 사안에 대해 실제 기술 조사 착수 여부, 책임 부서, 구체적인 조치 일정, 계정별 검증 근거·기록 보존·업무 복구를 요구. 24시간 내 조사 현황 및 다음 조치 일정 요청. |
| 12/20 18:54:05 | 발신 | 주간 잔여 56%→100%, 초기화 예정 표시 변동의 추가 증거 4건을 첨부하여 항의. |
| 12/21 05:42:26 | 수신 | Support가 화면 수치, 저장된 초기화 사용 기록 없음, 월간 결제 갱신(12/20 08:27)을 확인. 결제일이 주간 초기화 시각을 결정하지 않으며 표시 변경 원인, 차감에 반영된 활동, 조기 종료·도구 차단 원인, 해결책, 기록 보존 및 일정은 확인할 수 없다고 설명. 부분 환불은 미결정. |
| 12/21 17:01:42 | 확인 | Gmail 관련 사건 검색 시 위 답신이 마지막 수신. 이 시각은 요청 시한 이전임. |
| 12/21 22:34:10 | 시한 이후 재확인 | 위 05:42:26 답신 이후 관련 추가 회신 없음. 실제 조사 착수 및 구체적인 일정 요구는 미충족. |

사용자가 요구한 24시간 시한은 12/21 18:41:31 KST이다. 이것은 지원센터의 약속 또는 계약상 SLA라는 주장이 아니다. 05:42:26 답신을 '무응답'으로 표현하지 않는다. 핵심 기술 조사 착수와 일정을 제공하지 않은 답신이라는 점을 구분한다. 22:34:10 KST 기준 관련 Gmail 검색 결과 추가 회신은 없었다. 이후 수신은 추가 공개 기록에 반영한다.

[Support 수신 메일의 본문 원문 (개인 식별 가능 사건번호만 가림)](SUPPORT_REPLY_20261221_054226_KST.txt)

## 2. 신규 화면 관측 (모든 시각 KST)

| 시각 | 5시간 잔여 | 주간 잔여 | 근거 |
|---|---:|---:|---|
| 02:36:41 | 95% | 68% | [PC 직접 캡처](evidence/PC_023641.png), 게시 작업 시작 전 |
| 02:45:21 | 84% | 67% | [PC 직접 캡처](evidence/PC_024521.png), X 1편 게시 완료 시점 |
| 02:54:46 | 79% | 66% | [PC 직접 캡처](evidence/PC_025446.png), GitHub/X/Facebook/LinkedIn 후속편 게시 후 |
| 04:59 (사용자 진술) | 72% | 65% | [Owner 제공 캡처](evidence/OWNER_0459.png) |
| 07:46:28 (판독 시각) | 100% | 64% | [Owner 제공 캡처](evidence/OWNER_0746_READ.png), 정확한 촬영 시각·초기화 순간 미확보 |
| 12:29경 (첨부 시각) | 93% | 63% | [Owner 제공 캡처](evidence/OWNER_1229.png) |
| 12:30:13 | 90% | 63% | [PC 직접 캡처](evidence/PC_123013.png), 현재 사용량 확인 작업 진행 중 |
| 22:33경 (Owner 제공) | 100% | 48% | [모바일 캡처](evidence/OWNER_MOBILE_2233.png), 5시간 한도 복원 표시, 크레딧 0(원본). 정확한 초기화 순간 및 전체 구간 실행 내역 미확보 |

- 02:36:41~02:54:46(18분 05초), 모델 UI GPT-6.2 High, 실제 게시 및 검증 작업: 5시간 잔여 16%p·주간 잔여 2%p 감소.
- 02:54:46~04:59: 5시간 잔여 7%p·주간 잔여 1%p 추가 감소. 이 방 외 작업 없음은 04:59 당시 Owner 진술이다. 마지막 측정 이후 최종보고·파일 기록 등이 진행되었으므로, 이 구간을 완전 무실행으로 확정하지 않는다.
- 04:59 화면의 초기화 예정 2시간 38분은 07:37경을 가리키나 실제 초기화 순간을 입증하지 않는다. 07:46 판독에서 100% 복원을 확인했다. 새 기간의 다음 초기화 표시는 약 12:47 KST를 가리켰다.
- 07:46 판독~12:29경: 5시간 잔여 100→93%, 주간 64→63%. 이 구간 전체가 미사용이었다고 주장하지 않는다.
- 12:29경~12:30:13: 93→90%, 주간 63% 유지. 측정 작업과 근접한 표시 변화이지 해당 작업의 서버 차감액이 3%p였음을 입증하는 것은 아니다.
- 22:33경 Owner 모바일 캡처에서 100%/48%를 확인. 12:30:13 대비 주간 15%p 감소, 02:36:41 대비 20%p 감소. 이 구간의 다른 대화방·서버 실제 활동량을 완전 검증하지 않았으며 미사용을 단정하지 않는다.
- 전 구간 주간 잔여 68→48%(-20%p). 5시간 지표는 중간 초기화가 있으므로 단순 차감 합계로 계산하지 않는다.

## 3. 녹화 근거 및 원본 보존

[6초 비식별 영상 발췌](evidence/VIDEO_EXCERPT_025420_KST.mp4): 02:54:20~02:54:25 KST에 79%/66% 화면을 표시한 기록. 원본 영상의 같은 프레임에서 우측 사용량 카드와 하단 KST 시각 영역만 잘라 세로로 결합했다. 이 발췌는 원본 전체가 아니며 단독으로 차감 원인 또는 다른 방 미사용을 입증하지 않는다.

원본 전체 화면 영상: DESKTOP_20261221_023720_KST.mkv (23,078,869 bytes, H.264, 2560×1440, 4 fps, 무음, 1065.5초). 원래 기록상 02:37:20.973 시작, 02:55:06.974 정상 종료. 원본 해시를 준비 작업에서 PC 파일로 다시 확인했다: 62aebdc658838d624cf022c5ecda9d1f8ef74208fd6ffc66518347dc23a1726b. 원본에는 비공개 데스크톱 정보가 포함될 수 있어 공개하지 않는다. 파일 선택 창이 일시적으로 화면을 가린 구간이 있었고, 녹화 시작 이전과 종료 이후는 영상에 없다.

[증거별 출처·변환·원본 해시](EVIDENCE_INDEX.csv) · [공개용 파일 SHA-256](SHA256SUMS.txt). 해시는 동일 파일 여부 검증용이며 자체적으로 관측 사실의 정확성이나 독립적인 촬영 시각을 인증하지 않는다.

## 4. 판단과 요구

- 관측: 화면의 사용량 잔여치·초기화 표시 변동, 공식 답신의 내용.
- 미확인: 서버 이벤트, 차감 시각, 반영 지연, 개별 작업·모델 귀속, 산정 오류 여부와 조기 종료·차단 원인.
- 요구: 책임 있는 기술팀의 실제 조사 착수·계정별 재검증 근거·기록 보존·업무 정상화 방안 및 다음 회신 일정을 제공하라. 고객에게 반복적인 증거 수집과 추가 사용량 소모를 요구하지 말라.
- 지원팀 해명 및 독립적인 반증도 동일 기준으로 기록한다. 환불만을 위한 기록이 아니라 국제 이용자가 직접 검증할 수 있는 유료 서비스의 신뢰성과 책임성 관련 기록이다. 개인에 대한 공격이나 위협을 목적으로 하지 않는다.

---

# English

## 1. Correspondence chronology (KST, UTC+9)

- Dec 20, 18:41:31 — outgoing formal objection requested accountable engineering ownership, account-specific reconciliation, preservation, practical mitigation and concrete next steps within 24 hours, following the initial Nov 26 report.
- Dec 20, 18:54:05 — sent four screenshots about the weekly balance changing from 56% to 100% and the reset countdown changing.
- Dec 21, 05:42:26 — incoming Support reply acknowledged the displayed readings and found no recorded use of a saved reset between them. It confirmed the new monthly billing period began Dec 20 at 08:27, but that date does not set the weekly refresh. It did not identify the activities counted, causes of the display change/early termination/tool blocks, a confirmed workaround, record preservation, or a next written update or settlement date. Partial refund remains undecided.
- Dec 21, 17:01:42 — mailbox search found no later related reply at the time of preparation. The customer's requested deadline, Dec 21 18:41:31 KST, was not a promised SLA. At 22:34:10 KST a new mailbox search found no later related reply. The 05:42 reply is acknowledged rather than described as silence.

The bilingual [reply text](SUPPORT_REPLY_20261221_054226_KST.txt) retains the message body, with only its case reference redacted.

## 2. Measurements

The table above distinguishes direct PC captures from owner-provided screenshots and reading/attachment times. During 18m05s of actual publication and verification work (GPT-6.2 High shown in the UI), displayed balances declined from 95%/68% to 79%/66%. At 04:59 the owner's screenshot showed 72%/65%; the owner reported no work in other chats at that time. Final reporting and evidence logging occurred after the last direct reading, so a completely idle interval is not established. A later screenshot read at 07:46:28 showed 100%/64%, indicating a reset had occurred without proving the exact moment. Around 12:29 an owner screenshot showed 93%/63%; at 12:30:13 the direct PC screenshot showed 90%/63%. The latter readings do not establish exclusive task attribution or rule out delayed accounting. A new owner mobile screenshot around 22:33 KST showed 100%/48% left; weekly displayed balance was 15 percentage points lower than at 12:30:13 and 20 points lower than at 02:36:41. No claim of total inactivity or individual charge attribution in the later morning or evening is made. A new usage window intervened; do not add the five-hour readings across that reset as a single deduction.

The [six-second excerpt](evidence/VIDEO_EXCERPT_025420_KST.mp4) shows the usage panel and original embedded KST clock from the same recording frames, at 02:54:20–02:54:25. The full desktop recording spans 02:37:20.973–02:55:06.974, with 1065.5s of playable video. It is preserved privately with the verified SHA-256 above; file-picking dialogs briefly obscured the usage pane. Cropping protects private information. The excerpt is not the full recording.

## 3. Accountability, not mere refund

These observations document what the interface displayed and what Support said. They do not establish a backend accounting defect, exact event attribution, a causal relationship between an individual prompt and the observed deductions, or a complete absence of background activity. The unresolved issue is the inability to obtain a verifiable account-specific explanation and a practical restoration plan. We request the accountable technical team, actual investigation status, underlying reconciliation or precise limitations, preservation scope, and the next dated action — while inviting substantiated corrections and independent review by other users.

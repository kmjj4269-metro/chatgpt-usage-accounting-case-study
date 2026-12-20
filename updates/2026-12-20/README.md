# OpenAI의 ChatGPT, 과연 신뢰할 수 있는 업무 플랫폼인가?
## Can ChatGPT be trusted as a work platform? — 20 December 2026 update

한 개인 Plus 이용자의 2026년 11월 26일부터 12월 20일까지의 관측 및 지원팀 대응 기록이다. 단순 환불 문제가 아니다. 업무를 맡길 수 있을 정도로 사용량 산정·모델 귀속·실행 완료·고객 대응을 신뢰할 수 있는지 독립적인 검증을 요청한다. 아래는 계정 화면과 보존 기록 및 발신·수신 이메일에 근거한 사례이며 서버 원인·고의·법적 책임을 단정하지 않는다. 시간은 한국 표준시(KST), 퍼센트는 달리 표시하지 않는 한 잔여 한도다.

This is a personal Plus subscriber's documented case from Nov 26 to Dec 20, 2026. It concerns reliability of allowance accounting, model attribution, work completion and support—not merely reimbursement. Account displays and correspondence are evidence of observations, not proof of backend causes, intent or legal liability. All times are KST; percentages refer to remaining allowances unless otherwise indicated.

## 1. 장애 및 사용량 관측 연대기 / Incident and allowance chronology

| 날짜 | 관측·업무 영향 | Observation / qualification |
|---|---|---|
| 11/26 | 6분 27초 사이 99%→2%, 별도 98%→0%; 일반 채팅에서도 미완료인데 최종답변으로 종료 | Sharp drops and unfinished final reply; support later distinguished this from a rate-limit rejection for that specific response. |
| 11/27–28 | 인덱스·기록 및 중단 문제; 약 42분간 5시간/주간 93/13%→9/0% | Record/index and interruption issues; displayed figures, not server-side deduction proof. |
| 11/29 | 사업 연구 도중 안전차단 보고 | User-reported block; exact backend cause unknown. |
| 12/01 | 등록기 지시 전 83%→81%; 이후 약 13분간 81/97%→0/84% | Displayed allowance decreased; task-level charge unresolved. |
| 12/03 | 약 21분간 100/100%→0/84% | Support confirmed limit enforcement and later identified Astra Light and a specific free Luna safety check. |
| 12/06–08 | 선택된 네 관측 구간 총 66분 36초, 주간 잔량 합계 49%p 감소 | Sum of selected observation windows, not continuous compute time. |
| 12/07–08 | 12/7 13:34:43 등록기 작업 중단; 12/8 프로젝트 중지. 12/20까지 업무 정상화되지 않음 | Rework and handoff disruption; independent registrar defects must not be attributed automatically to OpenAI. |
| 12/07·19 | LUNA 분류 1,955/2,596 메시지(75.3%) 및 별도 30일 창 1,759/2,023(86.95%). 동일 표시일 12/6 LUNA 10→26, 전체 메시지 13→33. 이용자는 Luna를 의도적으로 선택하지 않았다고 진술 | Different rolling windows; changes for the same displayed date require explanation. Message attribution is not equivalent to quota consumption; one specific free check does not explain every Luna entry. |
| 12/12–18 | 집계상 메시지 3개, Astra 0개인데 Astra 및 에이전트 생성 채팅 비중 각각 89.8%; 12/15 메시지 0개, 두 비중 각각 100% | Charts may have different scopes, time cutoffs and denominators; this is not proof of a mathematical contradiction or that both categories are additive. |
| 12/19 | 07:25:56 62/85%→07:35:15 38/81% (병행 작업); 단독 작업 구간 08:09–08:43 일부 관측에서 1/76% 유지. 09:04:25 후임방 재개 지시 후 약 21초 뒤 0/75% | Association, not causal proof; already-low allowance, possible lag or other factors. |
| 12/19 | 15:55:56 72/69%→17:01:50 5/58%; 22:29:20 95/57%→22:31:04 93/56%, 이용자는 다른 활성 작업이 없었다고 보고 | Owner-reported activity; account-wide backend activity not independently established. |
| 12/19–20 | 주간 잔량 56%→100%, 예상 초기화 시간이 5일15시간→6일23시간으로 변화. 12/20 다시 99%. 아래 화면 참조 | Unexplained weekly balance/reset display change and subsequent decline; no assertion of an unauthorized reset or charged Instant turn. |

## 2. 12월 20일 추가 증거 / Latest evidence

- 12/19 22:32:14: 5시간 93%, 주간 56%, 주간 초기화 5일 15시간.  
  ![Dec 19 22:32:14 KST](20261219_223214_usage.png)
- 12/20 16:04:25: 97%, 100%, 주간 초기화 6일 23시간.  
  ![Dec 20 16:04:25 KST](20261220_160425_usage.png)
- 12/20 16:10:40: 91%, 99%, 주간 초기화 6일 23시간.  
  ![Dec 20 16:10:40 KST](20261220_161040_usage.png)
- 12/20 16:12:13: 최근 30일 수동 초기화 내역 표시에는 12/6, 11/30 사용과 11/26 수령만 나타남.  
  ![Dec 20 16:12:13 KST](20261220_161213_reset_history.png)

후임방 생성·최초 메시지·6회 인계 테스트는 실제 실행되지 않았다는 보고와 사용량 변화가 함께 발생했다. 15:59 100/100 수치는 당시 어시스턴트 보고이며 직접 캡처가 아니다. 16:04 화면의 High 표시와 이후 Instant 선택 화면은 서로 다른 시점의 UI 상태일 뿐 개별 응답의 실제 실행 모델을 증명하지 않는다. 다른 대화와 계정 전체 활동도 통제되지 않았다. 따라서 **Instant 자체가 차감되었다고 단정할 수 없다.** 주간 잔량과 초기화 예정 시각 변화의 원인, 실제 차감 작업과 모델, 집계 반영 시점에 대한 설명이 필요하다.

The planned successor conversation, initial message and six handover tests were reported not performed. The 15:59 100/100 figure is an assistant report, not a retained screenshot. A High label at 16:04 and later Instant UI selection do not establish actual execution model per turn. Other conversation/account activity was not controlled. **No claim that Instant itself was charged is established.** The change in displayed weekly balance and reset countdown requires reconciliation.

Images are unresized crops of retained screenshots (personal information omitted); timestamps follow capture records. [Crop and source SHA-256 manifest](capture_manifest.json). Hashes support later integrity comparison, not independent attestation of capture time.

## 3. 이메일 발신·수신 통합 연대기 / Two-way support chronology

12/20 확인한 지원 관련 Gmail 3개 스레드 총 53통(발신 37, 수신 16). 발신에는 녹화 파일 17분할이 포함되므로 독립 민원 37건이라는 의미가 아니다. 다른 기관과의 별도 교신은 제외했다. 아래는 원문 인용이 아닌 요약이다. 이메일 수신·발신 기록은 첨부 전체를 상대가 검토했다는 뜻이 아니다.

53 distinct emails in three confirmed support-related Gmail threads: 37 outbound (including 17 recording parts), 16 inbound. Separate regulator correspondence excluded. Summaries, not verbatim quotations. Recorded correspondence does not establish that every attachment was reviewed.

| KST | 방향 / Direction | 요지 (한국어) | Summary (English) |
|---|---|---|---|
| 11/26 10:42 | 수신 / In | 급격한 감소 확인, 정확성·원인 미확인 | Acknowledged sharp drops; accuracy and cause undetermined |
| 11/26 12:14 | 발신 / Out | 조기종료 누락 지적, 증거 제출 | Reported omitted premature termination and submitted evidence |
| 11/26 12:21 | 발신 / Out | 일반 Chat과 Work/Codex 구분 요청 | Requested distinction between ordinary Chat and Work/Codex |
| 11/26 12:46 | 수신 / In | 공유 정책 적용 및 원인 미확인, ZIP 2개 내용 미검토 | Policy applicability and causes unresolved; two ZIP contents not examined |
| 11/26 13:50 | 발신 / Out | 증거 미검토에 항의 | Objected to lack of evidence review |
| 11/26 14:31 | 수신 / In | 계정·사용 환경·모델·설정 등 요청 | Requested account, surface, model, settings |
| 11/26 16:25 | 발신 / Out | 요청 정보 제공 | Provided requested information |
| 11/27 13:29 | 발신 / Out | 기술팀 조사 착수와 일정 확인 요청 | Requested technical investigation start and timeline |
| 11/27 21:20 | 수신 / In | 미완료 상태 최종답변 및 급감 기록 확인, 조사 착수·일정 확인 불가 | Reviewed unfinished final reply and sharp drops; start/timeline unconfirmed |
| 11/27 23:55 | 발신 / Out | 지속 피해와 상위 이관 요구 | Reported continued disruption; requested escalation |
| 11/28 01:17 | 발신 / Out | 약 42분간 주간한도 소진 추가 증거 | Submitted evidence of weekly allowance depletion in about 42 minutes |
| 11/28 14:05 | 수신 / In | 전문 담당 이관, 해결책·정정 미확인 | Specialist escalation; workaround or adjustment unconfirmed |
| 11/29 06:03 | 발신 / Out | 사업 조사 안전차단 문제 제기 | Reported safety block during business research |
| 11/30 21:55 | 발신 / Out | 55시간 경과에도 실질 결과 부재 지적 | Reported no substantive result after 55 hours |
| 12/01 02:07 | 발신 / Out | 자동 사용량 측정 및 작업 중단 증거 | Submitted automated allowance measurements and interruption |
| 12/04 06:03 | 수신 / In | 12/1·3 한도 적용 확인; 11/26 조기종료 해당 응답 한도 거절 없음 | Confirmed Dec 1/3 limit enforcement; no rate-limit rejection for Nov 26 early final |
| 12/04 07:52 | 발신 / Out | 산정 정확성 및 기술 해결 요청 | Requested accounting accuracy and technical remedy |
| 12/06 23:40 | 수신 / In | 모든 차감 정확성 미확정, 중복 귀속·지연·표시 오류 배제 못함 | Not all deductions verified; duplicate attribution, lag or display discrepancy not ruled out |
| 12/07 07:51–08:02 | 발신 ×17 / Out | 녹화 자료 17분할 발송(첫 메일 추가 요구 포함) | Sent 17 recording parts; first included additional request |
| 12/07 17:39 | 발신 / Out | LUNA 모델 귀속 문제 제기 | Raised Luna model attribution question |
| 12/09 23:52 | 수신 / In | 12/3 특정 Luna 무료 자동 검사와 Astra Light 확인 | Identified a specific free Luna automated check and Astra Light on Dec 3 |
| 12/10 06:11 | 발신 / Out | 위 답변에 항의 | Disputed response |
| 12/10 23:27 | 수신 / In | 검증 가능한 12/3 사건에서 오류 미발견, 세부 차감량 제공 불가, 해당 검토 완료 입장 | No error found in verifiable Dec 3 events; exact task usage unavailable; review considered complete for that event |
| 12/15 14:37 | 수신 / In | 일반적 요인으로 과거 특정 차감 정확성 독립 입증 불가 | General factors cannot independently establish accuracy of specific past deductions |
| 12/15 21:48 | 발신 ×3 / Out | 현황·기술 조사 및 기록 보존, ISC 요청, 개인정보 접근 요청 | Sent status and technical-record request, ISC request, personal-data access request |
| 12/15 21:49 | 수신 / In | AI 지원 답변으로 ISC 범위·일정·언어 질의 | AI-assisted reply seeking ISC scope, schedule and language |
| 12/17 11:59 | 수신 / In | 일반 데이터 내보내기 안내 | General data export guidance |
| 12/18 14:07 | 수신 / In | 작업·요청·도구·하위 에이전트 세부 내역 제공 불가; 일반 설명으로 과거 정확성 입증 불가 | Granular task/request/tool/subagent records unavailable; general explanation cannot prove past accuracy |
| 12/19 16:02–16:03 | 발신 ×3 / Out | 추가 증거, ISC·한국어 통역, 데이터 접근 | Additional evidence, ISC/Korean interpreter, data access |
| 12/19 16:04 | 수신 / In | 개인 플랜 세부 산정 검증 불가; Instant와 무료 안전검사 차감 제외; 안전차단 상세·시간대 문의 | No granular verification for personal plans; Instant and free safety checks excluded; asked about safety block and time slots |
| 12/19 16:46 | 수신 / In | 재이관, 확정 일정 없음; 반복 재현·재송부 불필요 | Re-escalated, no guaranteed timeline; no repeat reproduction or evidence needed |
| 12/19 22:31 | 발신 / Out | 실제 이관·보존 확인, 추가 차감 보고 | Requested escalation and preservation confirmation; reported further decline |
| 12/19 23:40 | 수신 / In | 표시 잔량·급감 원인과 정확성 검증 불가; 작업별 Luna/Astra 귀속·보존·다음 서면 답변일 미확정; 일부 환불 별도 검토 | Observed balances/drops do not establish causes or correctness; task-level Luna/Astra attribution, preservation and next written date unconfirmed; partial refund separately pending |

## 4. 핵심 쟁점과 요구 / What needs to be answered

1. 5시간·주간 잔량 산정 및 갱신·초기화 시각의 설명과 사건별 대조 가능한 기록.
2. 기능·모델·화면·턴별 집계 범위와 분모, 에이전트 생성 채팅·Luna 및 Astra 귀속의 정의, 변경·지연·중복 가능성.
3. 미완료 작업의 조기종료·안전차단 재현 및 실효성 있는 해결 방안.
4. 증거 보존, 기술 검토의 실제 진척·책임 있는 서면 답변·일정, 오류가 확인되는 경우 교정 및 합당한 업무 피해 대응.

1. Reconciliable records for allowance accounting and changes in reset times.
2. Definitions, denominator and scope of function/model/surface/turn breakdowns, agent-created chats and Luna/Astra attribution; changes, lag and duplicate accounting.
3. Effective investigation and remediation of premature termination and safety blocks.
4. Evidence preservation, demonstrable technical progress, a responsible written response and timeline; correction and appropriate handling of disruption if errors are established.

OpenAI 공식 안내: [공유 사용량](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits), [개인 플랜 지원](https://help.openai.com/en/articles/20001730-support-for-chatgpt-and-codex-usage-on-personal-plans). ChatGPT와 Codex는 공유 한도이며 Instant 채팅은 안내상 차감 대상이 아니다. 해당 한도는 5시간 연속 계산시간 보장이 아니며 일반적 설명만으로 특정 사건의 산정 정확성을 입증할 수는 없다.

The concern is that rapid feature expansion appears to be outpacing observable operational accountability and consistency. That is the user's inference from this case, not a proven claim about the company's internal management or motives. I invite independent review, comparable documented cases and substantive technical explanations. Refund alone does not restore trust in a platform used for consequential work.

**환불만으로는 업무 플랫폼에 대한 신뢰를 회복할 수 없다.** 기능 확대 속도에 비해 관리·검증 체계가 충분히 따라오지 못하는 것 아니냐는 의문을 제기한다. 이는 이 사례에 근거한 추론이지 내부 운영이나 고의를 입증한 주장이 아니다. 독립적인 검증과 유사한 증거 사례, 구체적인 기술 답변을 요청한다.

[Earlier evidence archive and case materials](../../README.md)

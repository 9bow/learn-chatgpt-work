# 용어 기준

이 사이트는 [AI/ML 용어집](https://terms.kr/llms.txt)의 수록 용어를 우선 사용한다.
공개 용어집 263개 항목의 표제어·한국어 의미·동의어와 대조해 별도 항목이 없는 제품·운영 용어를 아래에 정리했다.
`context`의 기본 표기는 **문맥**, `컨텍스트`는 공식 동의어다. `token`은 **토큰**,
`prompt`는 **프롬프트**, `workflow`는 **워크플로**를 따른다.
MCP는 수록된 **모델 컨텍스트 프로토콜(model context protocol)**의 동의어이므로 추가 용어로 분류하지 않는다.
제품명과 UI 명칭은 불필요하게 번역하지 않는다.

| 용어 | 권장 표기 | 이 사이트에서의 뜻 | 근거 |
|---|---|---|---|
| ChatGPT Work | ChatGPT Work | ChatGPT에서 결과물을 만들고 업무를 처리하는 기능을 가리키던 탭 이름. 통합 화면에서는 같은 대화에서 사용한다 | [Chat and Work](https://learn.chatgpt.com/docs/whats-new/chat-and-work) |
| Plan mode | Plan 모드 | 실행 전에 접근법을 검토하고 합의하는 작업 모드 | [Long-running work](https://learn.chatgpt.com/docs/long-running-work) |
| subagent | 서브에이전트 | 특정 역할을 맡아 병렬로 작업하는 하위 에이전트 | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| plugin | 플러그인 | ChatGPT 또는 Codex 기능을 확장하는 설치 가능한 패키지 | [Plugins](https://learn.chatgpt.com/docs/plugins) |
| connector | 커넥터 | 외부 서비스와 데이터를 연결하는 통합 | [Apps and connectors](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors) |
| scheduled task | 예약 작업 | 시간 또는 지원되는 이벤트를 기준으로 실행하는 자동화 작업 | [Automations](https://learn.chatgpt.com/docs/automations) |
| workspace agent | 워크스페이스 에이전트 | 워크스페이스 안에서 공유·실행하는 목적별 에이전트 | [Workspace agents](https://openai.com/business/workspace-agents/) |
| Computer Use | Computer Use | 데스크톱 앱을 보고 조작하도록 승인하는 기능 | [Computer use](https://learn.chatgpt.com/docs/computer-use) |
| Appshot | Appshot | 앞에 있는 앱 창의 이미지와 이용 가능한 텍스트를 대화에 전달하는 기능 | [Appshots](https://learn.chatgpt.com/docs/appshots) |
| Computer History | Computer History | 허용한 앱·웹 활동을 최근 작업의 요약과 시간선으로 만드는 기능 | [Computer History](https://learn.chatgpt.com/docs/customization/computer-history) |
| cloud browser | 클라우드 브라우저 | 클라우드 실행 환경에서 웹 작업에 쓰는 브라우저 | [Browser](https://learn.chatgpt.com/docs/browser) |
| Site tools | 사이트 도구 | 사이트가 에이전트에 노출하는 WebMCP 기반 도구 | [WebMCP](https://learn.chatgpt.com/docs/webmcp) |
| WebMCP | WebMCP | 웹사이트가 에이전트가 호출할 수 있는 도구를 노출하는 방식 | [WebMCP](https://learn.chatgpt.com/docs/webmcp) |
| event trigger | 이벤트 트리거 | 외부 서비스의 사건을 시작 조건으로 쓰는 자동화 방식 | [Automations](https://learn.chatgpt.com/docs/automations) |
| Record & Replay | Record & Replay | 시연한 반복 작업을 스킬 초안으로 바꾸는 기능 | [Record & Replay](https://learn.chatgpt.com/docs/extend/record-and-replay) |
| reasoning effort | 추론 수준 | 작업에 사용할 모델의 추론 깊이 설정 | [Models](https://learn.chatgpt.com/docs/models) |
| approval policy | 승인 정책 | 위험하거나 외부 상태를 바꾸는 동작에 적용하는 승인 규칙 | [Permission modes](https://learn.chatgpt.com/docs/permission-modes) |
| RBAC | 역할 기반 접근 제어(RBAC) | 역할에 따라 기능과 관리 권한을 나누는 접근 제어 방식 | [Work admin FAQ](https://learn.chatgpt.com/docs/enterprise/work-admin-faq) |

2026-10-23 공식 문서 검토에서 추가한 제품 용어:

| 용어 | 권장 표기 | 이 사이트에서의 뜻 | 근거 |
|---|---|---|---|
| Space | Space | 관련 파일과 Pages·슬라이드를 모아 직접 또는 에이전트와 편집하고 공유하는 공간 | [Space](https://learn.chatgpt.com/docs/space/getting-started) |
| Page | 페이지(Page) | Space에서 직접 또는 에이전트와 편집하고 공유하는 문서 | [Pages](https://learn.chatgpt.com/docs/space/pages) |
| dot | dot | 대화 사이에도 맡긴 일을 이어가며 결과와 결정이 필요한 사항을 알려 주는 클라우드 에이전트 | [Dots](https://learn.chatgpt.com/docs/dots) |
| Team Task | 팀 작업(Team Task) | 팀 서비스 계정과 승인된 연결로 실행하는 예약·이벤트 기반 클라우드 작업 | [Team Tasks](https://learn.chatgpt.com/docs/enterprise/teams) |
| workspace connection | 워크스페이스 연결 | 관리자가 승인한 팀과 업무에 회사 관리 앱 계정을 사용하도록 허용하는 연결 | [Workspace connections](https://learn.chatgpt.com/docs/enterprise/shared-connections) |
| Agent Security | Agent Security | 작업 조정과 실행 환경의 정책을 관리하는 관리자 화면 | [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security) |
| Ultrafast | Ultrafast | 지원 모델의 출력 속도를 높이는 별도 설정. 추론 수준 Ultra와 구분한다 | [Speed](https://learn.chatgpt.com/docs/agent-configuration/speed) |

2026-12-26에 terms.kr에서 별도 항목을 찾지 못한 제품 용어를 추가했다.
`Local computer access with Work Cloud`와 `Locked chats`, `Agent Traces`는 2026-12-31에 terms.kr의
263개 표제어·한국어 표기·동의어와 대조했고, 같은 항목이 없어 추가했다.

| 용어 | 권장 표기 | 이 사이트에서의 뜻 | 근거 |
|---|---|---|---|
| Instant | Instant | 간단한 질문에 빠르게 답하는 설정. 복잡한 작업에서는 추론 수준이 높아질 수 있다 | [Chat and Work](https://learn.chatgpt.com/docs/whats-new/chat-and-work) |
| usage allowance | 사용 한도 | 플랜에 포함된 사용량. 일부 계정은 ChatGPT와 Codex가 이 한도를 공유한다 | [Pricing](https://learn.chatgpt.com/docs/pricing) |
| Persistent mode | Persistent 모드 | Codex가 사용자의 추가 요청 없이 여러 단계를 계속 수행할 수 있는 모드 | [Long-running work](https://learn.chatgpt.com/docs/long-running-work) |
| Skydive | Skydive | 음성이나 글로 받은 요청에 따라 화면 속 앱을 실시간으로 조작하는 기능 | [Skydive](https://learn.chatgpt.com/docs/features/skydive) |
| inherited access | 상속 접근 권한 | 상위 Page나 Space의 공유 설정에서 하위 문서로 적용되는 권한 | [공식 문서](https://learn.chatgpt.com/docs/space/collaboration) |
| Local computer access with Work Cloud | 로컬 컴퓨터 접근(Allow local computer access) | 클라우드가 조정하는 작업이 연결된 내 컴퓨터의 파일·앱을 쓰는 기능 | [공식 문서](https://learn.chatgpt.com/docs/enterprise/cloud-local-access) |
| Locked chats | 잠근 대화(Locked chats) | 계정 PIN으로 일반 기록과 검색에서 가린 대화 | [도움말](https://help.openai.com/en/articles/20001411-using-locked-chats-in-chatgpt) |
| Agent Traces | Agent Traces | 클라우드에서 실행된 에이전트 작업의 도구 호출과 결과를 이어서 보여 주는 관리자용 기록 | [공식 문서](https://learn.chatgpt.com/docs/enterprise/compliance-api) |
| Work Sync | Work Sync(작업 동기화) | 기기 간에 새 작업을 이어 가는 기능의 발표 당시 명칭. 로컬 자료를 쓰려면 별도 접근이 필요하다 | [공식 문서](https://learn.chatgpt.com/docs/whats-new/devday-2026) |
| service account | 서비스 계정 | 개인 대신 자동화된 팀 업무가 사용하는 실행 신원 | [공식 문서](https://learn.chatgpt.com/docs/enterprise/teams) |
| MCP Events | MCP Events | MCP 서버가 웹훅으로 보낸 변경 알림에 따라 요청한 작업을 실행하는 기능 | [공식 문서](https://learn.chatgpt.com/docs/whats-new/devday-2026) |
| Writing style | Writing style(문체 개인화) | 연결 앱의 본인 글을 참고하도록 별도로 설정한 ChatGPT 웹의 문체 기능 | [공식 문서](https://learn.chatgpt.com/docs/personalize) |
| heartbeat | 하트비트 | 기존 문서에서 같은 대화로 결과가 돌아오는 반복 예약 실행을 부르던 용어 | [공식 문서](https://learn.chatgpt.com/docs/automations) |
| compaction | 압축 | 긴 작업을 이어가도록 오래된 대화 문맥을 요약하는 처리 | [공식 문서](https://learn.chatgpt.com/docs/long-running-work) |
| context pollution | 문맥 오염 | 유용한 정보가 잡음이 많은 중간 결과 아래 묻히는 상태 | [공식 문서](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| context rot | 문맥 부식 | 관련 없는 세부가 대화에 쌓이며 성능이 저하되는 상태 | [공식 문서](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| guardrail | 가드레일 | 업무가 벗어나지 않도록 정한 범위·승인·검토 조건 | [공식 문서](https://learn.chatgpt.com/docs/enterprise/work-admin-faq) |
| progressive disclosure | 점진적 공개 | 필요한 스킬을 선택한 뒤 전체 지침과 자료를 불러오는 방식 | [공식 문서](https://learn.chatgpt.com/docs/skills-and-plugins) |
| data residency | 데이터 레지던시 | 지원되는 저장 데이터가 유지될 지역에 관한 제품·계약 조건 | [공식 문서](https://learn.chatgpt.com/docs/enterprise/work-admin-faq) |
| inference residency | 추론 레지던시 | 지원되는 추론 처리가 실행될 지역에 관한 제품·계약 조건 | [공식 문서](https://learn.chatgpt.com/docs/enterprise/work-admin-faq) |

아래 두 항목은 2027-01-03에 terms.kr에서 찾지 못해 추가했다.

| 용어 | 권장 표기 | 이 사이트에서의 뜻 | 근거 |
|---|---|---|---|
| add-in | 추가 기능 | Excel·PowerPoint·Word의 사이드바에서 ChatGPT를 쓰게 하는 확장 | [도움말](https://help.openai.com/articles/20001242) |
| @ChatGPT | @ChatGPT | Slack·Microsoft Teams 대화에서 조직의 서비스 계정으로 답하는 어시스턴트 | [도움말](https://help.openai.com/articles/20001537) |

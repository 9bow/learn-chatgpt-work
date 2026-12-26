# ChatGPT Work 콘텐츠 감사 — 2026-10-05

> 이 문서는 2026년 10월 5일 원고의 검토 기록입니다. 당시의 기능, 장과 문항 수, 검증 결과 및 배포 상태는 이후에 변경되었을 수 있습니다. 현재 구성은 [README](../README.md)와 [학습 자료](../src/content/docs/)를 참고하세요.

## 검토 범위와 목차 결정

기존 32개 장의 본문·프롬프트·그림·참고 자료, 홈, 9개 섹션 퀴즈의 모든 선택지와 해설을 검토했다. 9개 섹션은 유지하고 4-4 Space·Pages, 6-5 dots를 추가해 34개 장으로 확장했다. 최근 기능을 기존 문단에만 넣으면 문서 협업과 지속 업무의 권한·중지·검증을 실습하기 어렵기 때문에 두 독립 수업을 추가했다. MCP Events는 비개발자가 알아야 할 연결 조건으로 5-1에, Team Tasks는 6-4에, Work Sync는 1-2와 관련 권한 장에 배치했다. 개발자용 MCP 서버 구현 수업은 이 과정의 대상과 맞지 않아 추가하지 않았다.

사이드바는 섹션 디렉터리를 자동 생성하므로 구성 파일 변경 없이 새 장이 순서에 들어간다. 04·06 섹션 퀴즈는 새 마지막 장으로 이동했고 다른 7개 퀴즈의 마지막 장 배치를 유지했다. 홈과 README의 장 수·학습 흐름·기준일을 갱신했다. 실제 패키지의 Astro 7에 맞춰 설명도 갱신했다.

## 장별 판정

모든 참고 자료의 확인일은 해당 장의 frontmatter에 기록했다. 아래 출처는 각 장이 유지하거나 바꾼 설명을 뒷받침하는 실제 참고 자료이며, 출시 발표일과 확인일은 구분했다.

| 경로 / 제목 | 변경 및 유지 판정 | 공식 근거 |
|---|---|---|
| `src/content/docs/01-intro/1-1-what-is-chatgpt-work.mdx`<br>ChatGPT Work란 무엇인가 | GPT-6.1 계열과 Windows Appshots 현황을 반영. Work 모드·사람의 검토·산출물 중심 설명 유지. | [자료 1](https://learn.chatgpt.com/docs/use-chatgpt), [자료 2](https://learn.chatgpt.com/docs/get-started-with-work), [자료 3](https://learn.chatgpt.com/docs/whats-new), [자료 4](https://openai.com/chatgpt-work/) |
| `src/content/docs/01-intro/1-2-getting-started.mdx`<br>시작하기: 플랜·플랫폼·로컬과 클라우드 | Work Sync의 새 작업 범위·클라우드 조정·로컬 컴퓨터 필요 조건·턴 도중 전환 제한 추가. 시작 실습 유지. | [자료 1](https://learn.chatgpt.com/docs/get-started-with-work), [자료 2](https://learn.chatgpt.com/docs/app), [자료 3](https://learn.chatgpt.com/docs/web), [자료 4](https://learn.chatgpt.com/docs/whats-new), [자료 5](https://learn.chatgpt.com/docs/enterprise/cloud-local-access) |
| `src/content/docs/01-intro/1-3-first-three-tasks.mdx`<br>첫 세 가지 작업: 발표자료·비교 스프레드시트·정기 업데이트 | 공식 첫 세 작업 예시와 완료 기준 유지. 현재 공식 출처 및 문맥 용어 확인. | [자료 1](https://learn.chatgpt.com/docs/get-started-with-work), [자료 2](https://learn.chatgpt.com/docs/use-chatgpt), [자료 3](https://learn.chatgpt.com/docs/automations) |
| `src/content/docs/01-intro/1-4-models-and-credits.mdx`<br>GPT-6.1 Sol·Astra·Luna와 크레딧 이해 | GPT-6.1 Sol/Astra/Luna, 기본 모델의 가변성, 추론 수준과 속도 구분, 공유 사용량·크레딧, GPT-5.5 종료 예고로 재구성. | [자료 1](https://learn.chatgpt.com/docs/models), [자료 2](https://learn.chatgpt.com/docs/pricing), [자료 3](https://learn.chatgpt.com/docs/agent-configuration/speed), [자료 4](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/02-deliverables/2-1-docs-decks-sheets.mdx`<br>문서·발표자료·스프레드시트 만들기 | Docs·Slides·Sheets 작성·수정·내보내기 설명 유지. GPT-5.5 최초 발표를 역사 자료로 표시하고 종료 예고 연결. | [자료 1](https://learn.chatgpt.com/docs/artifacts-viewer), [자료 2](https://learn.chatgpt.com/docs/get-started-with-work), [자료 3](https://openai.com/chatgpt-work/), [자료 4](https://openai.com/index/chatgpt-for-excel/) |
| `src/content/docs/02-deliverables/2-2-working-with-files.mdx`<br>파일 다루기: 업로드부터 편집까지 | 파일 읽기·요약·수정·결과 검증 실습 유지. 지원 형식과 원본 확인 원칙을 공식 자료와 대조. | [자료 1](https://learn.chatgpt.com/docs/artifacts-viewer), [자료 2](https://openai.com/academy/working-with-files/), [자료 3](https://learn.chatgpt.com/docs/image-inputs), [자료 4](https://learn.chatgpt.com/docs/use-chatgpt) |
| `src/content/docs/02-deliverables/2-3-images-and-appshots.mdx`<br>이미지: 입력·생성·편집과 Appshot | Windows 양쪽 Alt, macOS 양쪽 Command Appshot 및 떠 있는 컨트롤의 플랫폼 차이 반영. 기존 화면은 캡처 시점 자료로 표시. | [자료 1](https://learn.chatgpt.com/docs/image-generation), [자료 2](https://learn.chatgpt.com/docs/image-inputs), [자료 3](https://learn.chatgpt.com/docs/appshots), [자료 4](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/02-deliverables/2-4-visualizations-and-analysis.mdx`<br>시각화와 데이터 분석 | Visualize 가용성과 대화 내 도구 유지. Page의 /Visualize와 문서 공유까지 이어지는 사용 맥락 추가. | [자료 1](https://learn.chatgpt.com/docs/visualizations), [자료 2](https://openai.com/academy/data-analysis/), [자료 3](https://learn.chatgpt.com/docs/artifacts-viewer), [자료 4](https://openai.com/chatgpt-work/) |
| `src/content/docs/03-working-with-agent/3-1-plan-mode.mdx`<br>Plan 모드: 착수 전에 접근법 합의하기 | Plan 모드의 계획·질문·실행 구분 및 계획 검토 실습 유지. 현재 문서와 출처 대조. | [자료 1](https://openai.com/chatgpt-work/), [자료 2](https://learn.chatgpt.com/docs/prompting), [자료 3](https://learn.chatgpt.com/docs/reference/slash-commands), [자료 4](https://learn.chatgpt.com/docs/long-running-work) |
| `src/content/docs/03-working-with-agent/3-2-steering-and-approvals.mdx`<br>작업 조종하기: 개입·대기열·승인 | 개입·승인·되돌릴 수 있는 작업과 외부 영향의 구분 유지. 문맥 용어와 현재 출처 확인. | [자료 1](https://learn.chatgpt.com/docs/prompting), [자료 2](https://learn.chatgpt.com/docs/permission-modes), [자료 3](https://learn.chatgpt.com/docs/features/voice), [자료 4](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/03-working-with-agent/3-3-long-running-work-and-notifications.mdx`<br>장시간 작업, Goal 모드, 알림 | 장시간 목표·압축·실행 위치 설명 유지. macOS 절전 제어 범위와 pet 상태·웹 알림 채널 추가. | [자료 1](https://learn.chatgpt.com/docs/long-running-work), [자료 2](https://learn.chatgpt.com/docs/notifications), [자료 3](https://learn.chatgpt.com/docs/reference/slash-commands), [자료 4](https://learn.chatgpt.com/docs/get-started-with-work), [자료 5](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/03-working-with-agent/3-4-subagents.mdx`<br>서브에이전트로 병렬 처리하기 | 웹 Ultra의 자동 위임과 로컬의 명시적 위임 조건 구분. Luna의 Ultra 미지원 반영. 분업 검증 실습 유지. | [자료 1](https://learn.chatgpt.com/docs/agent-configuration/subagents), [자료 2](https://learn.chatgpt.com/docs/projects), [자료 3](https://learn.chatgpt.com/docs/long-running-work), [자료 4](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/04-prompting-context/4-1-prompting-for-work.mdx`<br>Work를 위한 프롬프팅 | 결과·근거·제약·완료 기준 프롬프트 유지. 문맥의 공식 한국어와 예시 용례 확인. | [자료 1](https://learn.chatgpt.com/docs/get-started-with-work), [자료 2](https://learn.chatgpt.com/docs/prompting), [자료 3](https://learn.chatgpt.com/docs/use-chatgpt) |
| `src/content/docs/04-prompting-context/4-2-personalization.mdx`<br>개인화와 Computer History | Writing style 연결 절차·비활성화 경로, Personality의 소통 범위, 로컬/웹 기억·유휴 처리 조건 반영. | [자료 1](https://learn.chatgpt.com/docs/personalize), [자료 2](https://learn.chatgpt.com/docs/customization/memories), [자료 3](https://learn.chatgpt.com/docs/customization/computer-history) |
| `src/content/docs/04-prompting-context/4-3-projects.mdx`<br>프로젝트로 문맥 관리하기 | Project 경계와 공유 문맥 설명 유지. 과거 로컬 한정 설명의 시점을 표시하고 Work Sync 연결. 퀴즈를 4-4로 이동. | [자료 1](https://learn.chatgpt.com/docs/projects), [자료 2](https://openai.com/academy/projects/), [자료 3](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/04-prompting-context/4-4-space-and-pages.mdx`<br>Space와 Pages로 공동 문서 관리하기 | 신규. Space·Pages의 문서 블록·자료 멘션·직접 및 상속 접근·원본 권한·Keep updated 가용성·실제 예약 확인을 실습. | [자료 1](https://learn.chatgpt.com/docs/space/getting-started), [자료 2](https://learn.chatgpt.com/docs/space/pages), [자료 3](https://learn.chatgpt.com/docs/space/agents), [자료 4](https://learn.chatgpt.com/docs/space/collaboration) |
| `src/content/docs/05-connect-tools/5-1-plugins-and-connectors.mdx`<br>플러그인과 커넥터: 업무 도구 연결하기 | Customize > Plugins, 개인/회사 연결, MCP Events의 MCP 2.0·웹훅 요건, 제한된 Sign in with ChatGPT 상용 시험, 클라우드 훅 제약 반영. | [자료 1](https://learn.chatgpt.com/docs/plugins), [자료 2](https://learn.chatgpt.com/docs/skills-and-plugins), [자료 3](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors), [자료 4](https://learn.chatgpt.com/docs/whats-new), [자료 5](https://learn.chatgpt.com/docs/enterprise/shared-connections) |
| `src/content/docs/05-connect-tools/5-2-web-search-and-research.mdx`<br>웹 검색과 리서치 | 검색과 자료 연결·근거 추적·Deep research의 활용 기준 유지. 공식 제품/발표 자료 대조. | [자료 1](https://learn.chatgpt.com/docs/web-search), [자료 2](https://learn.chatgpt.com/docs/glossary), [자료 3](https://openai.com/academy/search-and-deep-research/), [자료 4](https://openai.com/chatgpt-work/) |
| `src/content/docs/05-connect-tools/5-3-browser-and-chrome-extension.mdx`<br>내장 브라우저와 브라우저 확장으로 웹에서 일하기 | 브라우저·Chrome 확장·로그인된 페이지의 접근/권한 구분 유지. 실제 문서 캡처 시점 표시. | [자료 1](https://learn.chatgpt.com/docs/browser), [자료 2](https://learn.chatgpt.com/docs/chrome-extension), [자료 3](https://learn.chatgpt.com/docs/whats-new), [자료 4](https://openai.com/chatgpt-work/) |
| `src/content/docs/05-connect-tools/5-4-computer-use.mdx`<br>Computer Use로 앱을 직접 조작하기 | 컴퓨터 사용의 승인·로컬 실행 조건 유지. Windows Appshots 지원에 맞춰 플랫폼 설명 수정. | [자료 1](https://learn.chatgpt.com/docs/computer-use), [자료 2](https://learn.chatgpt.com/docs/appshots), [자료 3](https://learn.chatgpt.com/docs/whats-new), [자료 4](https://learn.chatgpt.com/docs/browser) |
| `src/content/docs/06-automation/6-1-skills-basics.mdx`<br>스킬 기초: 반복 워크플로를 재사용하기 | 스킬의 재사용 절차·설치 위치·SKILL.md 개념 유지. 공식 Agent Skills 표준 및 제품 자료 대조. | [자료 1](https://openai.com/academy/skills/), [자료 2](https://learn.chatgpt.com/docs/skills-and-plugins), [자료 3](https://learn.chatgpt.com/docs/build-skills), [자료 4](https://agentskills.io/home) |
| `src/content/docs/06-automation/6-2-build-skills-and-record-replay.mdx`<br>스킬 만들기와 Record & Replay | 스킬 제작·Record/Replay·권한 검토·재현 확인 실습 유지. 현행 공식 자료 대조. | [자료 1](https://openai.com/academy/skills/), [자료 2](https://learn.chatgpt.com/docs/build-skills), [자료 3](https://learn.chatgpt.com/docs/extend/record-and-replay), [자료 4](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/06-automation/6-3-scheduled-tasks.mdx`<br>예약 작업으로 반복 업무 돌리기 | GPT-5.5 10월 14일 종료 예고와 모델 점검 반영. Work Sync에서도 로컬 자원은 컴퓨터 연결이 필요함을 설명. | [자료 1](https://learn.chatgpt.com/docs/automations), [자료 2](https://learn.chatgpt.com/docs/get-started-with-work), [자료 3](https://learn.chatgpt.com/docs/glossary), [자료 4](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/06-automation/6-4-workspace-agents.mdx`<br>워크스페이스 에이전트 만들고 공유하기 | Workspace agents 기본 활용 유지. Team Tasks의 서비스 계정·공유 연결·실행 기록 공개 범위·일시정지 조건 추가. 퀴즈를 6-5로 이동. | [자료 1](https://openai.com/academy/workspace-agents/), [자료 2](https://openai.com/index/introducing-workspace-agents-in-chatgpt/), [자료 3](https://openai.com/business/workspace-agents/), [자료 4](https://learn.chatgpt.com/docs/enterprise/teams) |
| `src/content/docs/06-automation/6-5-dots.mdx`<br>dots에 지속 업무 맡기고 검토하기 | 신규. dots의 지속 책임·Astra 실행·컴퓨터/앱 접근·자료 범위·Activity/예약/전체 중지의 차이·가용성·사용량을 실습. | [자료 1](https://learn.chatgpt.com/docs/dots), [자료 2](https://learn.chatgpt.com/docs/whats-new/devday-2026), [자료 3](https://learn.chatgpt.com/docs/get-started-with-work) |
| `src/content/docs/07-sites/7-1-build-internal-tools.mdx`<br>Sites로 내부 도구 만들기 | Sites를 지속되는 도구로 만드는 실습 유지. 연결된 데이터는 조건부 지원으로 수정하고 dots 학습 흐름 연결. | [자료 1](https://learn.chatgpt.com/docs/sites), [자료 2](https://openai.com/academy/chatgpt-sites/), [자료 3](https://learn.chatgpt.com/docs/whats-new), [자료 4](https://openai.com/chatgpt-work/) |
| `src/content/docs/07-sites/7-2-deploy-access-and-updates.mdx`<br>배포·접근 관리·최신화 | 방문자 자신의 승인된 연결, 캐시/갱신, 명시적 쓰기 승인, 워크스페이스 편집자와 최초 게시자의 데이터 권한 반영. | [자료 1](https://learn.chatgpt.com/docs/sites), [자료 2](https://openai.com/academy/chatgpt-sites/), [자료 3](https://learn.chatgpt.com/docs/automations) |
| `src/content/docs/08-trust-governance/8-1-permissions-and-approvals.mdx`<br>권한·승인·샌드박스 이해하기 | 권한·승인·외부 발송/쓰기 검토와 샌드박스 설명 유지. 실제 실행별 권한 범위를 현재 문서로 확인. | [자료 1](https://learn.chatgpt.com/docs/permission-modes), [자료 2](https://learn.chatgpt.com/docs/computer-use), [자료 3](https://learn.chatgpt.com/docs/glossary), [자료 4](https://learn.chatgpt.com/docs/whats-new) |
| `src/content/docs/08-trust-governance/8-2-data-protection-and-admin.mdx`<br>데이터 보호와 관리자 제어 | 개인/공유 연결, Work Cloud/Local/Codex Local, Sync·dots·Space·Sites 권한 및 감사 자료 범위 반영. 초기 프리뷰 설명 갱신. | [자료 1](https://openai.com/enterprise-privacy/), [자료 2](https://learn.chatgpt.com/docs/enterprise/work-admin-faq), [자료 3](https://learn.chatgpt.com/docs/enterprise/governance), [자료 4](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors) |
| `src/content/docs/08-trust-governance/8-3-verification-routines.mdx`<br>결과물 검증 루틴 만들기 | 출처·수치·원본·반례·최종 사람 검토 루틴 유지. 현재 공식 검증/권한 자료와 대조. | [자료 1](https://learn.chatgpt.com/docs/use-chatgpt), [자료 2](https://learn.chatgpt.com/docs/get-started-with-work), [자료 3](https://learn.chatgpt.com/docs/prompting), [자료 4](https://openai.com/academy/responsible-and-safe-use/) |
| `src/content/docs/09-scenarios/9-1-role-based-workflows.mdx`<br>직무별 워크플로 | 직무별 입력·산출물·검증·승인 실습 유지. Workspace agents 공식 예시와 비교. | [자료 1](https://openai.com/academy/skills/), [자료 2](https://openai.com/academy/workspace-agents/), [자료 3](https://openai.com/chatgpt-work/), [자료 4](https://learn.chatgpt.com/docs/get-started-with-work) |
| `src/content/docs/09-scenarios/9-2-manager-and-planner-workflows.mdx`<br>관리자·기획자 워크플로 | 관리자·기획자 업무 실습 유지. 연결 자료·승인·결과 검증 범위 확인. | [자료 1](https://openai.com/academy/managers/), [자료 2](https://openai.com/academy/operations/), [자료 3](https://openai.com/academy/skills/), [자료 4](https://learn.chatgpt.com/docs/automations) |
| `src/content/docs/09-scenarios/9-3-everyday-life.mdx`<br>일상에서 활용하기 | 일상 업무 사례 유지. 개인 플랜 Sites가 워크스페이스 연결 기능을 자동 제공한다는 오해를 방지. | [자료 1](https://learn.chatgpt.com/docs/prompting), [자료 2](https://learn.chatgpt.com/docs/projects), [자료 3](https://learn.chatgpt.com/docs/automations), [자료 4](https://learn.chatgpt.com/docs/sites), [자료 5](https://learn.chatgpt.com/docs/customization/memories) |
| `src/content/docs/09-scenarios/9-4-thirty-day-rollout.mdx`<br>30일 도입 로드맵 | 30일 도입 단계·실패 확인 실습 유지. 공유/연결 데이터에 대한 오래된 오해 항목 수정. | [자료 1](https://learn.chatgpt.com/docs/enterprise/work-admin-faq), [자료 2](https://openai.com/academy/skills/), [자료 3](https://openai.com/academy/workspace-agents/), [자료 4](https://openai.com/academy/operations/), [자료 5](https://learn.chatgpt.com/docs/automations) |

## 홈과 퀴즈

| 파일 | 판정 |
|---|---|
| `src/content/docs/index.mdx` | 기준일·34개 장·현재 모델·Space/Pages·dots 학습 흐름 갱신. |
| `public/data/quiz/01-intro.json` | 13문항. Luna·기본 모델·GPT-5.5 종료 및 Work Sync 조건 수정/추가. |
| `public/data/quiz/02-deliverables.json` | 13문항. Windows 양쪽 Alt Appshot 문항 추가. |
| `public/data/quiz/03-working-with-agent.json` | 12문항. 장시간 작업과 위임 문항의 용어·실행 조건 점검. |
| `public/data/quiz/04-prompting-context.json` | 14문항. Computer History 명칭 확인. Space 상속 권한·실제 예약 확인 문항 추가. |
| `public/data/quiz/05-connect-tools.json` | 12문항. 연결·검색·브라우저·컴퓨터 사용 문항과 본문 근거를 대조하여 유지. |
| `public/data/quiz/06-automation.json` | 14문항. 클라우드/로컬 조건 보완. dots 중지·Team Tasks 실행 계정 문항 추가. |
| `public/data/quiz/07-sites.json` | 12문항. 편집자와 방문자 권한·방문자 자신의 연결에 맞춰 수정. |
| `public/data/quiz/08-trust-governance.json` | 12문항. 공유 계정 접근과 감사 범위 해설 수정. |
| `public/data/quiz/09-scenarios.json` | 12문항. 도입·일상 사례의 검증 기준 유지하고 문맥 용어 확인. |

총 114문항. 선택지 네 개, 정답 인덱스 범위, 장별 근거와 설명을 점검했다.

## 1차 자료 조사

확인일: **2026-10-05**. 공식 문서 색인과 검색으로 페이지를 찾은 뒤 공식 Markdown 원문 또는 공식 웹 페이지 본문을 가져와 비교했다. 기존 장의 서로 다른 참고 URL 55개와 새 기능 관련 문서를 조사했다. Workspace agents 최초 발표 URL 한 개는 재조회에서 HTTP 429였으므로 기존 확인일을 유지했고, 현행 제품 설명은 공식 Academy·제품 페이지와 Team Tasks 관리 문서로 교차 확인했다. 9월 7일 Appshots 업데이트, 9월 14일 GPT-5.5 종료 예고, 9월 21일 GPT-6.1 Sol/Luna, 9월 28일~10월 2일 주차 및 DevDay 2026 항목을 함께 확인했다.

| 주요 변경 | 근거 |
|---|---|
| 최신 모델·추론 수준·기본값·크레딧·속도 | [Models](https://learn.chatgpt.com/docs/models), [Pricing](https://learn.chatgpt.com/docs/pricing), [Speed](https://learn.chatgpt.com/docs/agent-configuration/speed), [What's new](https://learn.chatgpt.com/docs/whats-new) |
| Work Sync·로컬과 클라우드 접근 | [Cloud-local access](https://learn.chatgpt.com/docs/enterprise/cloud-local-access), [App](https://learn.chatgpt.com/docs/app) |
| Space·Pages·직접 및 상속 권한 | [Space](https://learn.chatgpt.com/docs/space/getting-started), [Pages](https://learn.chatgpt.com/docs/space/pages), [Collaboration](https://learn.chatgpt.com/docs/space/collaboration) |
| 지속 업무·Team Tasks·공유 계정 | [dots](https://learn.chatgpt.com/docs/dots), [Teams](https://learn.chatgpt.com/docs/enterprise/teams), [Shared connections](https://learn.chatgpt.com/docs/enterprise/shared-connections) |
| MCP Events·워크스페이스 연결·동기화된 Work 훅 제한 | [What's new](https://learn.chatgpt.com/docs/whats-new), [Plugins](https://learn.chatgpt.com/docs/plugins), [Cloud-local access](https://learn.chatgpt.com/docs/enterprise/cloud-local-access) |
| Sites의 방문자별 데이터·편집자 | [Sites](https://learn.chatgpt.com/docs/sites) |

## 용어와 그림

PoC 용어집의 기존 요청 경로는 404였고, 동일 프로젝트의 현재 [terms.kr](https://terms.kr/)와 [공개 저장소](https://github.com/PyTorchKR/terms-kr)를 확인했다. 23개 JSON의 263개 항목에서 영어 이름·한국어 표기·동의어를 함께 대조했다. `context`의 주 표기는 문맥, 동의어는 컨텍스트이므로 일반 설명에는 문맥을 사용했다. 동의어를 틀린 표기로 취급하지 않았고 제품·규격 이름에 대한 기계적 치환은 하지 않았다. 추가 용어와 아직 수록되지 않은 제품 용어의 대응은 `TERMS.md`에 기록했다.

기존 공식 UI 캡처는 캡처 시점의 참고 화면임을 표시했다. 현재 플랫폼과 맞지 않는 Appshots 설명은 본문으로 교정했다. 새 수업은 기존 AI 생성 개념 도해와 표를 재사용했고 실제 UI를 새로 꾸며 만들지 않았다. 이미지 사용 목적과 사실의 근거를 구분한다.

## 검증과 한계

- `node scripts/check-chapters.mjs`: 34개 장 통과. frontmatter·순서·장 길이·이미지·참고 자료·퀴즈 배치 확인.
- `git diff --check`: 통과.
- 퀴즈 JSON 파싱·네 선택지·정답 범위·문항 수 및 섹션당 단일 Quiz 배치 별도 확인.
- 전체 빌드는 authoring-guide의 총괄 담당자 단일 실행 규칙에 따라 이 작업에서 실행하지 않았다. 총괄 담당자가 변경을 모은 뒤 빌드와 렌더링을 검증한다.
- 제품 문서에 따른 검토이며 유료 플랜·조직 계정별 실제 기능을 로그인해 실행한 검증은 아니다. 모델 기본값, rollout, 지역, 관리 설정, 사용량은 계정별로 달라질 수 있다.
- Space의 Keep updated는 출시 시점 가용성 제한과 실제 예약 확인을 명시했다. dots의 지역·플랜·관리 설정 및 Sites의 워크스페이스 연결 제한을 일반 가용성으로 확대하지 않았다.

## 총괄 렌더링 검증

총괄 담당자가 최종 `pnpm build`와 장 검사를 실행했고 모두 성공했다. HTML 36개와 내부 링크 2,299개에 누락된 경로·앵커, Markdown 표의 텍스트 출력, KaTeX 오류가 없었다. 34개 장의 경로가 이 감사 문서에 모두 기록돼 있다.

실제 브라우저에서 새 Space/Pages 장의 표 2개와 14문항 퀴즈를 확인했다. 상속 권한 문항의 정답을 선택하자 응답·정답 수, 해설이 표시되고 해당 선택지가 비활성화됐다.

GitHub topics에는 기존 항목을 보존하면서 `computer-use`, `knowledge-work`를 추가하고 원격 조회로 반영을 확인했다. 본문 변경은 로컬 작업 트리에 있다.

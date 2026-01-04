# System Specification: AI-Dev-Team (Advanced)

## 1. System Architecture & Workflow
AI-Dev-Team은 로컬 환경에서 실행되며, LLM의 한계를 구조적 검증으로 보완하는 자율 개발 오케스트레이터입니다. **다중 Repository 병렬 처리**와 **자동 수정 루프**를 지원합니다.

### Workflow Diagram
1. **Trigger**: GitHub Issue 생성 (Label: `needs-plan`).
2. **Planning**: Gemini가 이슈 분석 후 플랜 작성 (관련 Repository 컨텍스트 포함).
3. **Review**: Cursor가 5개 페르소나로 검토 반복 (Label: `플랜 검토`).
4. **Approval**: 사람이 `플랜 확인` 라벨로 변경.
5. **Development**: Claude가 Git Worktree에서 TDD 방식으로 개발 (Label: `developing`).
6. **PR & QA**: PR 생성 및 CI 통과 확인 (Label: `testing`).
7. **Auto-Fix Loop**: PR 실패 감지 시 자동 수정 스케줄링 및 재시도.
8. **Finalize**: Merge 후 E2E 테스트 및 이슈 종료.

## 2. Agent Technical Specs

### 2.1 PlanningAgent (Gemini)
- **Focus**: High-level architecture and logical decomposition.
- **Input**: Issue description + Repository Context + Project Shared Context + Existing codebase.
- **Output**: Detailed task list, file changes, and test requirements.
- **Cross-Repo Analysis**: GitHub Project 내 관련 Repository 컨텍스트 활용.

### 2.2 ReviewerAgent (Cursor / Claude)
- **Focus**: Critical evaluation and quality gatekeeping.
- **Mechanism**: AutoGen GroupChat을 통한 5단계 페르소나 순환 검토.
- **Goal**: 기획 단계에서 발생할 수 있는 결함을 사전에 90% 이상 차단.

### 2.3 DeveloperAgent (Claude)
- **Focus**: Reliable code implementation and self-correction.
- **Tools**: Bash tool (for git, tests, lint), File manipulation tools.
- **Success Criteria**: 모든 작성된 테스트 케이스 통과 + 린트 에러 0개.
- **Auto-Fix Mode**: PR 실패 시 자동 수정 (Merge Conflict, Test Failure, Lint Error).

## 3. Infrastructure & Integration

### 3.1 GitHub App Strategy
- **Permissions**:
  - Issues: Read & Write (Comments, Labels)
  - Pull Requests: Read & Write
  - Repository Contents: Read (for analysis)
  - Metadata: Read-only
- **Auth**: App ID + Installation ID + Private Key (.pem)를 이용한 JWT 인증.

### 3.2 Git Worktree Strategy
- **Isolation**: `/tmp/ai-dev-team/worktrees/{owner}__{repo-name}/issue_{id}` 경로에 생성.
- **Lifecycle**: 이슈 할당 시 생성 -> 작업 완료/PR 생성 후 유지 -> 머지 완료 시 삭제.

### 3.3 State Management
- **Repository별 상태**: `projects/{project_id}__{name}/repositories/{owner}__{repo-name}/state.json`
- **전역 상태**: `.ai-dev-team/global_state.json`
- **PR 실패 상태**: 각 이슈의 `state.json`에 `pr_status` 및 `failures` 필드로 추적

### 3.4 다중 프로젝트 관리
- **GitHub Project**: 여러 Repository를 묶는 컨텍스트 그룹
- **Repository**: 실제 개발 작업 단위
- **병렬 처리**: Repository당 최대 5개 이슈 동시 처리
- **컨텍스트 공유**: Project 레벨에서 관련 Repository 간 컨텍스트 공유

## 4. 신규 기능 명세

### 4.1 SDD 프로젝트 초기화
- **템플릿 시스템**: 프로젝트 타입별 SDD 스펙 템플릿 제공
  - `web_app`: 웹 애플리케이션
  - `api_service`: API 서비스
  - `library`: 라이브러리
  - `monorepo`: 모노레포
- **자동 구조 생성**: 초기화 스크립트로 Repository별 SDD 디렉토리 구조 자동 생성
- **커스터마이징**: 템플릿 변수를 통한 프로젝트별 맞춤 설정

### 4.2 PR 자동 수정 시스템
- **실패 감지**: PR Monitor가 다음 항목을 실시간 감지
  - Merge Conflict (mergeable: false)
  - 테스트 실패 (CI/CD 파이프라인 실패)
  - 린트 에러 (코드 품질 검사 실패)
- **자동 스케줄링**: 실패 항목을 다음 스케줄에 자동 수정 작업 예약
- **수정 실행**: DeveloperAgent가 Auto-Fix Mode로 실행
  - Merge Conflict 해결
  - 테스트 실패 원인 분석 및 수정
  - 린트 에러 자동 수정
- **재시도 전략**: 최대 3회 재시도, 실패 시 알림 발송

### 4.3 리소스 관리 및 스로틀링
- **전역 제한**: 전체 시스템 레벨 병렬 처리 제한
- **Repository별 제한**: 각 Repository당 최대 5개 이슈 동시 처리
- **토큰 예산 관리**: 시간당 토큰 사용량 추적 및 예산 초과 방지
- **Rate Limit 관리**: LLM API Rate Limit 자동 관리

### 4.4 동시성 제어
- **파일 레벨 락**: 같은 파일을 수정하는 이슈 간 충돌 방지
- **Repository 레벨 락**: Repository 전체 작업 시 락 적용
- **충돌 감지**: 동시 수정 충돌 자동 감지 및 알림

## 5. Best Practices & Guardrails
- **Token Management**: 장시간 실행 시 토큰 사용량 폭증을 막기 위해 에이전트별 최대 턴(Turn) 제한 설정.
- **Security**: 에이전트가 로컬 파일 시스템의 중요 설정 파일(`.env`, `.ssh` 등)에 접근하지 못하도록 경로 제한.
- **Logging**: 모든 대화 및 실행 결과는 `.ai-dev-team/logs/` 폴더에 마크다운 형식으로 저장하여 사람이 실시간 모니터링 가능하도록 구현.
- **컨텍스트 캐싱**: 프로젝트 구조 및 의존성 그래프를 캐싱하여 반복 분석 비용 절감.
- **체크포인트**: 장시간 작업의 경우 주기적 체크포인트 저장으로 복구 가능성 보장.

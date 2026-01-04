# System Architecture: AI-Dev-Team

## 1. 전체 시스템 개요

AI-Dev-Team은 AutoGen 프레임워크를 기반으로 한 멀티 에이전트 자율 개발 오케스트레이터입니다. GitHub 이슈를 트리거로 하여 Gemini(Planner), Cursor(Reviewer), Claude(Developer) 세 에이전트가 협업하여 코드를 설계, 검토, 개발하는 완전 자동화된 워크플로우를 제공합니다.

**핵심 특징:**
- **다중 Repository 병렬 처리**: 여러 Repository를 동시에 관리하며 각 Repository당 최대 5개 이슈 병렬 처리
- **GitHub Project 컨텍스트 그룹**: 관련 Repository들을 묶어 컨텍스트 공유
- **SDD 기반 개발**: 프로젝트 초기화 시 템플릿 기반 SDD 스펙 자동 생성
- **자동 수정 루프**: PR 생성 후 컨플릭트, 테스트 실패, 린트 에러 자동 감지 및 수정

## 2. 아키텍처 다이어그램

### 2.1 전체 워크플로우

```
┌─────────────────┐
│  GitHub Issue   │
│  (needs-plan)   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│      Issue Monitor Agent            │
│  (GitHub API Polling/Webhook)      │
│  + Resource Manager (스로틀링)      │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│    PlanningAgent (Gemini)           │
│  - Context Analysis                 │
│  - Cross-Repo Context (Project)    │
│  - Architecture Design              │
│  - Test Case Design                 │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  ReviewerAgent (Cursor)             │
│  AutoGen GroupChat (5 Rounds)       │
│  1. Architect                      │
│  2. Security Guard                 │
│  3. Performance Optimizer           │
│  4. QA/Tester                      │
│  5. Finalizer                      │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│      Human Approval                 │
│  (Label: 플랜 확인)                 │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│   DeveloperAgent (Claude)           │
│  - Git Worktree Creation            │
│  - TDD Loop (Red-Green-Refactor)    │
│  - Self-Correction (Max 3x)         │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│      PR Creation                    │
│  + CI/CD Pipeline                   │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│   PR Status Monitor                 │
│  - Merge Conflict Detection         │
│  - Test Failure Detection           │
│  - Lint Error Detection             │
└────────┬────────────────────────────┘
         │
    실패 감지?
         │
         ▼
┌─────────────────────────────────────┐
│   Auto-Fix Scheduler                │
│  (다음 스케줄에 수정 작업 예약)      │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│   DeveloperAgent (Auto-Fix Mode)    │
│  - Conflict Resolution              │
│  - Test Fix                         │
│  - Lint Fix                         │
└────────┬────────────────────────────┘
         │
         ▼
    PR 재확인 → 성공 시 E2E Test
```

### 2.2 컴포넌트 구조

```
ai-dev-team/
├── templates/                         # SDD 프로젝트 템플릿
│   ├── project_types/
│   │   ├── web_app/                  # 웹 애플리케이션 템플릿
│   │   ├── api_service/               # API 서비스 템플릿
│   │   ├── library/                  # 라이브러리 템플릿
│   │   └── monorepo/                 # 모노레포 템플릿
│   └── init_script.py                # 프로젝트 초기화 스크립트
├── src/
│   ├── orchestrator.py               # 메인 오케스트레이터
│   ├── agents/
│   │   ├── planning_agent.py         # Gemini 기반 Planner
│   │   ├── reviewer_agent.py         # Cursor 기반 Reviewer
│   │   └── developer_agent.py        # Claude 기반 Developer
│   ├── tools/
│   │   ├── github_client.py          # GitHub API 연동
│   │   ├── worktree_manager.py       # Git Worktree 관리
│   │   └── state_manager.py          # 상태 관리
│   ├── initializers/
│   │   └── project_initializer.py    # 프로젝트 초기화 (신규)
│   ├── monitors/
│   │   └── pr_monitor.py             # PR 상태 모니터링 (신규)
│   ├── schedulers/
│   │   └── auto_fix_scheduler.py     # 자동 수정 스케줄러 (신규)
│   ├── managers/
│   │   ├── resource_manager.py       # 리소스 관리 (신규)
│   │   └── concurrency_manager.py    # 동시성 제어 (신규)
│   └── utils/
│       ├── context_indexer.py        # 프로젝트 컨텍스트 분석
│       └── logger.py                 # 로깅 유틸리티
├── projects/                          # GitHub Project별 관리
│   └── {project_id}__{project_name}/
│       ├── config.json                # Project 설정
│       ├── shared_context/           # Project 레벨 공유 컨텍스트
│       └── repositories/              # Repository별 작업
│           └── {owner}__{repo-name}/
│               ├── specs/             # Repository별 SDD 스펙
│               ├── state.json         # Repository별 상태
│               └── worktrees/
│                   └── issue_{id}/
├── docs/
│   ├── agents/                        # 에이전트별 지침
│   ├── specs/                         # SDD 스펙 문서
│   └── architecture.md                # 본 문서
└── .ai-dev-team/
    ├── global_state.json              # 전역 상태
    ├── scheduled_fixes.json           # 예약된 수정 작업
    ├── cache/                         # 컨텍스트 캐시
    ├── locks/                         # 동시성 제어 락
    └── logs/                          # 대화 및 실행 로그
```

## 3. 핵심 컴포넌트 상세

### 3.1 Orchestrator (`src/orchestrator.py`)
- **역할**: 전체 워크플로우를 조율하는 중앙 제어기
- **책임**:
  - GitHub 이슈 모니터링 (폴링 또는 Webhook)
  - 다중 Repository 병렬 처리 조율
  - 에이전트 간 작업 순서 관리
  - 상태 전이(State Transition) 제어
  - 에러 핸들링 및 복구
  - 리소스 관리 및 스로틀링

### 3.2 PlanningAgent (`src/agents/planning_agent.py`)
- **모델**: Gemini
- **입력**: GitHub Issue + Repository 컨텍스트 + Project 공유 컨텍스트
- **출력**: 상세 구현 플랜 (마크다운 형식)
- **특징**:
  - Deep Context Scan을 통한 전체 코드베이스 분석
  - GitHub Project 내 관련 Repository 컨텍스트 활용
  - 5단계 페르소나 자가 검토 수행
  - 테스트 케이스 설계 포함

### 3.3 ReviewerAgent (`src/agents/reviewer_agent.py`)
- **모델**: Cursor Agent (Claude)
- **메커니즘**: AutoGen GroupChat을 통한 5회 반복 검토
- **페르소나 순환**:
  1. Architect → 2. Security Guard → 3. Performance Optimizer → 4. QA/Tester → 5. Finalizer
- **출력**: 검토 피드백 및 플랜 수정 요청

### 3.4 DeveloperAgent (`src/agents/developer_agent.py`)
- **모델**: Claude
- **작업 환경**: 독립된 Git Worktree (`/tmp/ai-dev-team/worktrees/{owner}__{repo-name}/issue_{id}`)
- **워크플로우**:
  1. TDD Red: 실패하는 테스트 작성
  2. TDD Green: 테스트 통과 코드 구현
  3. Refactor: 코드 품질 개선
  4. Self-Correction: 에러 발생 시 최대 3회 자가 수정
- **자동 수정 모드**:
  - Merge Conflict 해결
  - 테스트 실패 수정
  - 린트 에러 수정

### 3.5 Project Initializer (`src/initializers/project_initializer.py`)
- **역할**: 새 프로젝트의 SDD 구조 초기화
- **기능**:
  - 프로젝트 타입별 템플릿 선택 (web_app, api_service, library, monorepo)
  - Repository별 SDD 스펙 디렉토리 구조 생성
  - 기본 스펙 문서 템플릿 적용
  - Project 설정 파일 생성

### 3.6 PR Monitor (`src/monitors/pr_monitor.py`)
- **역할**: PR 상태 실시간 모니터링 및 실패 감지
- **기능**:
  - PR mergeable 상태 확인 (컨플릭트 감지)
  - CI/CD 파이프라인 상태 확인
  - 테스트 결과 분석
  - 린트 에러 수집
  - 실패 항목 분류 및 우선순위 설정

### 3.7 Auto-Fix Scheduler (`src/schedulers/auto_fix_scheduler.py`)
- **역할**: PR 실패 항목의 자동 수정 작업 스케줄링
- **기능**:
  - 실패 항목을 다음 스케줄에 예약
  - 수정 작업 우선순위 관리
  - 재시도 횟수 추적 (최대 3회)
  - 실패 시 알림 발송

### 3.8 Resource Manager (`src/managers/resource_manager.py`)
- **역할**: 시스템 리소스 관리 및 스로틀링
- **기능**:
  - 전체 시스템 레벨 병렬 처리 제한
  - Repository별 병렬 이슈 수 제한 (기본 5개)
  - 토큰 사용량 추적 및 예산 관리
  - Rate Limit 관리

### 3.9 Concurrency Manager (`src/managers/concurrency_manager.py`)
- **역할**: 동시성 제어 및 충돌 방지
- **기능**:
  - 파일 레벨 락 관리
  - Repository 레벨 락 관리
  - 동시 수정 충돌 감지
  - 충돌 해결 전략 적용

### 3.10 GitHub Client (`src/tools/github_client.py`)
- **인증**: GitHub App (JWT 기반)
- **권한**: Issues, Pull Requests, Labels, Repository Contents (Read)
- **기능**:
  - 이슈 생성/수정/라벨 변경
  - PR 생성 및 머지
  - PR 상태 조회
  - 코멘트 작성

### 3.11 Worktree Manager (`src/tools/worktree_manager.py`)
- **기능**:
  - Repository별 독립된 워크트리 생성
  - 브랜치 관리
  - 작업 완료 후 워크트리 정리
  - 고아 워크트리 자동 정리

### 3.12 State Manager (`src/tools/state_manager.py`)
- **저장소**: `.ai-dev-team/projects/{project_id}__{name}/repositories/{owner}__{repo-name}/state.json`
- **추적 정보**:
  - 이슈별 현재 단계
  - 리뷰 회차 및 페르소나
  - 워크트리 경로
  - PR 번호 및 상태
  - PR 실패 항목 및 자동 수정 이력
  - 토큰 사용량

## 4. 데이터 흐름

### 4.1 프로젝트 초기화 흐름
```
New Project → ProjectInitializer → Template Selection → SDD Structure Generation → Config Creation
```

### 4.2 플랜 생성 흐름
```
Issue → PlanningAgent → Context Analysis (Repo + Project Context) → Plan Draft → Self-Review (5 Personas) → Plan Output
```

### 4.3 검토 흐름
```
Plan → ReviewerAgent (Round 1: Architect) → Feedback → Plan Update
  → ReviewerAgent (Round 2: Security) → Feedback → Plan Update
  → ... (5 Rounds) → Final Plan
```

### 4.4 개발 흐름
```
Final Plan → DeveloperAgent → Worktree Creation → TDD Loop → Code → Tests → PR
```

### 4.5 자동 수정 흐름
```
PR 생성 → CI 실행 → 실패 감지 (PRMonitor) → 실패 항목 분석 → 스케줄 예약 (AutoFixScheduler)
  → 다음 스케줄 도착 → DeveloperAgent (Auto-Fix Mode) → 수정 적용 → PR 재확인
  → 성공 시 E2E Test, 실패 시 재시도 (최대 3회)
```

## 5. 상태 머신 (State Machine)

```
needs-plan → planning → 플랜 검토 → 플랜 확인 → developing → testing → completed
    ↑           │            │            │            │          │         │
    └───────────┴────────────┴────────────┴────────────┴──────────┴─────────┘
                    (에러 발생 시 이전 단계로 롤백)

testing 단계에서:
  PR 생성 → CI 실행
    ├─ 성공 → E2E Test → completed
    └─ 실패 → auto-fixing (자동 수정 모드)
         ├─ 수정 성공 → PR 재확인
         └─ 수정 실패 (3회 시도) → 알림 발송
```

## 6. 다중 프로젝트 관리

### 6.1 GitHub Project 구조
- **Project**: 여러 Repository를 묶는 컨텍스트 그룹
- **Repository**: 실제 개발 작업 단위
- **관계**: Project 내 Repository들은 서로의 컨텍스트를 참조 가능

### 6.2 병렬 처리 전략
- **전역 제한**: 전체 시스템에서 동시 처리 가능한 Repository 수 제한
- **Repository별 제한**: 각 Repository당 최대 5개 이슈 동시 처리
- **리소스 관리**: 토큰 사용량 및 Rate Limit 모니터링

### 6.3 컨텍스트 공유
- **Project 레벨**: 공유 컨텍스트 (API 계약, 데이터 모델 등)
- **Repository 레벨**: 독립적인 SDD 스펙 및 상태 관리
- **캐싱**: 컨텍스트 인덱스 캐시를 통한 성능 최적화

## 7. 보안 및 격리 전략

- **워크트리 격리**: 각 이슈는 독립된 파일 시스템 경로에서 작업
- **경로 제한**: 에이전트가 `.env`, `.ssh` 등 민감 파일 접근 차단
- **GitHub App 권한**: 최소 권한 원칙 (필요한 권한만 부여)
- **토큰 관리**: API 키는 환경 변수로 관리, 코드에 하드코딩 금지
- **동시성 제어**: 파일 및 Repository 레벨 락을 통한 충돌 방지

## 8. 확장성 고려사항

- **비동기 처리**: AutoGen의 비동기 이벤트 기반 아키텍처 활용
- **병렬 처리**: 여러 Repository 및 이슈를 동시에 처리할 수 있는 구조
- **모듈식 설계**: 에이전트, 도구, 모델을 쉽게 교체 가능한 구조
- **캐싱 전략**: 컨텍스트 인덱스 및 의존성 그래프 캐싱
- **리소스 관리**: 토큰 예산 및 Rate Limit 자동 관리

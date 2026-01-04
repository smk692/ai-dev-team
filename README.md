# AI-Dev-Team

AutoGen 프레임워크 기반의 멀티 에이전트 자율 개발 오케스트레이터

## 개요

AI-Dev-Team은 GitHub 이슈를 트리거로 하여 세 개의 AI 에이전트(Gemini, Cursor, Claude)가 협업하여 코드를 설계, 검토, 개발하는 완전 자동화된 시스템입니다.

**핵심 특징:**
- **다중 Repository 병렬 처리**: 여러 Repository를 동시에 관리하며 각 Repository당 최대 5개 이슈 병렬 처리
- **GitHub Project 컨텍스트 그룹**: 관련 Repository들을 묶어 컨텍스트 공유
- **SDD 기반 개발**: 프로젝트 초기화 시 템플릿 기반 SDD 스펙 자동 생성
- **자동 수정 루프**: PR 생성 후 컨플릭트, 테스트 실패, 린트 에러 자동 감지 및 수정

## 시스템 아키텍처

```
GitHub Issue → PlanningAgent (Gemini) → ReviewerAgent (Cursor, 5회 검토) 
  → Human Approval → DeveloperAgent (Claude, TDD) → PR 생성
  → PR 실패 감지 → 자동 수정 스케줄링 → DeveloperAgent (Auto-Fix) → E2E Test
```

## 프로젝트 구조

```
ai-dev-team/
├── .cursorrules                    # Cursor 전역 규칙
├── templates/                      # SDD 프로젝트 템플릿
│   ├── project_types/
│   │   ├── web_app/               # 웹 애플리케이션 템플릿
│   │   ├── api_service/           # API 서비스 템플릿
│   │   ├── library/               # 라이브러리 템플릿
│   │   └── monorepo/              # 모노레포 템플릿
│   └── init_script.py            # 프로젝트 초기화 스크립트
├── docs/                           # 문서 및 스펙
│   ├── agents/                    # 에이전트별 지침
│   │   ├── GEMINI.md              # PlanningAgent 지침
│   │   └── CLAUDE.md              # DeveloperAgent 지침
│   ├── specs/                     # SDD 스펙 문서
│   │   ├── github_integration.md
│   │   ├── worktree_management.md
│   │   ├── state_management.md
│   │   ├── project_initialization.md
│   │   ├── pr_auto_fix.md
│   │   └── resource_management.md
│   ├── specification.md           # 시스템 전체 기술 명세
│   └── architecture.md            # 아키텍처 설계 문서
├── projects/                       # GitHub Project별 관리
│   └── {project_id}__{project_name}/
│       ├── config.json            # Project 설정
│       ├── shared_context/        # Project 레벨 공유 컨텍스트
│       └── repositories/           # Repository별 작업
│           └── {owner}__{repo-name}/
│               ├── specs/          # Repository별 SDD 스펙
│               ├── state.json      # Repository별 상태
│               └── worktrees/
│                   └── issue_{id}/
├── src/                            # 구현 코드 (예정)
│   ├── agents/
│   ├── tools/
│   ├── initializers/
│   ├── monitors/
│   ├── schedulers/
│   ├── managers/
│   └── orchestrator.py
├── tests/                          # 테스트 코드 (예정)
└── .ai-dev-team/                   # 런타임 데이터
    ├── global_state.json           # 전역 상태
    ├── scheduled_fixes.json        # 예약된 수정 작업
    ├── cache/                      # 컨텍스트 캐시
    ├── locks/                      # 동시성 제어 락
    └── logs/                       # 대화 및 실행 로그
```

## 개발 방식

본 프로젝트는 **SDD (Specification-Driven Development)** 방식으로 진행됩니다:
1. 스펙 문서 작성 (`docs/specs/`)
2. 스펙 검토 및 승인
3. 스펙 기반 코드 구현
4. 스펙 요구사항 충족 여부 검증

## 주요 기능

### 핵심 워크플로우
- **자동 플랜 생성**: Gemini가 이슈를 분석하여 상세한 구현 플랜 작성 (관련 Repository 컨텍스트 포함)
- **5단계 페르소나 검토**: Cursor가 Architect, Security, Performance, QA, Finalizer 관점에서 검토
- **TDD 기반 개발**: Claude가 독립된 Git Worktree에서 테스트 주도 개발 수행
- **자동 PR 생성**: 개발 완료 후 자동으로 Pull Request 생성

### 신규 기능
- **SDD 프로젝트 초기화**: 프로젝트 타입별 템플릿을 사용한 자동 구조 생성
- **PR 자동 수정**: PR 실패 시 (컨플릭트, 테스트, 린트) 자동 감지 및 수정
- **다중 프로젝트 관리**: GitHub Project를 컨텍스트 그룹으로 활용한 관련 Repository 관리
- **리소스 관리**: 토큰 예산, Rate Limit, 병렬 처리 제한 자동 관리

### 상태 관리
- **영속적 상태 추적**: 모든 작업 상태를 영속적으로 저장하여 재시작 후에도 재개 가능
- **PR 실패 추적**: PR 실패 항목 및 자동 수정 이력 상세 기록
- **토큰 사용량 추적**: 에이전트별 토큰 사용량 및 비용 추적

## 문서

- [시스템 명세서](docs/specification.md)
- [아키텍처 설계](docs/architecture.md)
- [에이전트 지침](docs/agents/)
- [SDD 스펙 문서](docs/specs/)

## 라이선스

MIT

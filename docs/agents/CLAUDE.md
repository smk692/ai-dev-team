# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

AI-Dev-Team은 AutoGen 프레임워크 기반의 멀티 에이전트 자율 개발 오케스트레이터입니다. 세 AI 에이전트가 협업합니다:
- **Gemini (PlanningAgent)**: 이슈 분석 및 구현 플랜 설계
- **Cursor (ReviewerAgent)**: 5단계 페르소나 기반 플랜 검토
- **Claude (DeveloperAgent)**: TDD 워크플로우로 구현 수행

## 에이전트 역할

### DeveloperAgent (Claude) 작업 절차
기능 구현 시 반드시 다음 워크플로우를 준수:

1. **환경 준비**: 할당된 워크트리 경로 `/tmp/ai-dev-team/worktrees/issue_{id}`로 이동
2. **TDD Red**: 플랜의 테스트 시나리오 기반 실패하는 테스트 작성
3. **TDD Green**: 테스트 통과를 위한 최소한의 코드 구현
4. **린트 & 포맷팅**: 프로젝트 린트 규칙 실행
5. **자가 수정**: 실패 시 에러 로그 분석 후 재시도 (최대 3회)

### 커밋 컨벤션
```
feat: #이슈번호 - 설명
fix: #이슈번호 - 설명
```

### 제약 사항
- 할당된 워크트리 외부 파일 수정 금지
- 구현 완료 후 전체 회귀 테스트 필수 실행
- 자가 수정 3회 실패 시 작업 중단 및 상세 실패 분석 보고

## 검토 프로세스 (5단계 페르소나)

개발 전 플랜은 5개 페르소나를 순차적으로 통과해야 함:
1. **The Architect** - 구조, 패턴, 의존성, 확장성
2. **The Security Guard** - 인젝션, 인증, 데이터 노출, 검증
3. **The Performance Optimizer** - 알고리즘 효율성, 리소스 사용량
4. **The QA/Tester** - 테스트 가능성, 경계값, 테스트 전략
5. **The Finalizer** - 모든 피드백 반영 확인, 실행 가능한 최종 플랜 확정

## 상태 관리

- 이슈 상태는 `.ai-dev-team/state.json`에서 추적
- 라벨 흐름: `needs-plan` → `planning` → `플랜 검토` → `플랜 확인` → `developing` → `testing` → `completed`
- 로그는 `.ai-dev-team/logs/` 폴더에 마크다운 형식으로 저장

## Git Worktree 전략

모든 개발은 격리된 워크트리에서 수행:
- **경로**: `/tmp/ai-dev-team/worktrees/issue_{id}`
- **생명주기**: 이슈 할당 시 생성 → 작업/PR 중 유지 → 머지 완료 후 삭제

## 플랜 출력 형식

PlanningAgent로서 플랜 작성 시 다음 구조 사용:
- **[Summary]**: 이슈 한 줄 요약
- **[Design Decision]**: 선택한 방식의 근거
- **[Implementation Steps]**: 번호가 매겨진 상세 단계
- **[Testing Strategy]**: 검증에 필요한 테스트 케이스


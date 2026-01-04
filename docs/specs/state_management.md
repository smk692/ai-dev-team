# State Management Specification

## 1. 개요
시스템의 런타임 상태를 영속적으로 저장하고 관리하는 모듈의 상세 명세입니다.

## 2. 목적
- **영속성**: 시스템 재시작 후에도 작업 상태 유지
- **추적성**: 이슈별 진행 상황 및 리소스 사용량 모니터링
- **복구**: 중단된 작업의 재개 가능

## 3. 데이터 모델

### 3.1 전체 상태 구조 (Repository별)

```json
{
  "repository": "myorg/frontend-app",
  "version": "1.0.0",
  "last_updated": "2024-01-04T15:30:00Z",
  "active_issues": {
    "123": {
      "stage": "testing",
      "current_persona": null,
      "review_round": 5,
      "worktree_path": "/tmp/ai-dev-team/worktrees/myorg__frontend-app/issue_123",
      "plan_version": "1.2",
      "pr_number": 456,
      "pr_status": {
        "mergeable": false,
        "ci_status": "failure",
        "last_checked": "2024-01-04T15:30:00Z",
        "failures": [
          {
            "type": "merge_conflict",
            "files": ["src/api/user.py"],
            "detected_at": "2024-01-04T15:00:00Z",
            "scheduled_fix": "2024-01-04T16:00:00Z",
            "fix_attempts": 0,
            "max_attempts": 3,
            "status": "pending"
          },
          {
            "type": "test_failure",
            "test_name": "test_user_creation",
            "error_message": "AssertionError: Expected status 200, got 404",
            "detected_at": "2024-01-04T15:00:00Z",
            "scheduled_fix": "2024-01-04T16:00:00Z",
            "fix_attempts": 0,
            "max_attempts": 3,
            "status": "pending"
          },
          {
            "type": "lint_error",
            "file": "src/utils/helper.py",
            "line": 42,
            "rule": "E501",
            "message": "line too long (120 > 100 characters)",
            "detected_at": "2024-01-04T15:00:00Z",
            "scheduled_fix": "2024-01-04T16:00:00Z",
            "fix_attempts": 0,
            "max_attempts": 3,
            "status": "pending"
          }
        ]
      },
      "auto_fix_history": [
        {
          "attempt": 1,
          "timestamp": "2024-01-04T14:00:00Z",
          "fixes_applied": ["merge_conflict"],
          "result": "partial_success",
          "remaining_failures": ["test_failure", "lint_error"]
        }
      ],
      "token_usage": {
        "planning": { "prompt": 4500, "completion": 1200 },
        "reviewing": { "prompt": 3200, "completion": 800 },
        "development": { "prompt": 5600, "completion": 1800 },
        "auto_fix": { "prompt": 1200, "completion": 400 }
      },
      "created_at": "2024-01-04T10:00:00Z",
      "last_updated": "2024-01-04T15:30:00Z"
    }
  },
  "completed_issues": {
    "100": {
      "completed_at": "2024-01-03T18:00:00Z",
      "total_duration": "PT2H30M",
      "final_stage": "completed",
      "pr_number": 200,
      "auto_fix_attempts": 2
    }
  }
}
```

### 3.1.1 전역 상태 구조

```json
{
  "version": "1.0.0",
  "last_updated": "2024-01-04T15:30:00Z",
  "projects": {
    "123": {
      "project_id": 123,
      "project_name": "My Product",
      "repositories": [
        {"owner": "myorg", "name": "frontend-app"},
        {"owner": "myorg", "name": "backend-api"}
      ],
      "last_synced": "2024-01-04T15:00:00Z"
    }
  },
  "scheduled_fixes": [
    {
      "issue_number": 123,
      "repository": "myorg/frontend-app",
      "scheduled_time": "2024-01-04T16:00:00Z",
      "failures": ["merge_conflict", "test_failure", "lint_error"],
      "priority": "high"
    }
  ],
  "resource_usage": {
    "current_parallel_repositories": 2,
    "current_parallel_issues": 8,
    "token_usage_today": {
      "prompt": 45000,
      "completion": 12000
    }
  }
}
```

### 3.2 이슈 상태 (Issue State)

```python
@dataclass
class IssueState:
    issue_number: int
    stage: str  # "planning" | "reviewing" | "approved" | "developing" | "testing" | "completed"
    current_persona: Optional[str]  # Reviewer 페르소나 (reviewing 단계에서만)
    review_round: int  # 현재 리뷰 회차 (1-5)
    worktree_path: Optional[str]
    plan_version: str
    pr_number: Optional[int]  # PR 번호 (testing 단계에서 설정)
    pr_status: Optional[PRStatus]  # PR 상태 및 실패 항목
    auto_fix_history: List[AutoFixAttempt]  # 자동 수정 이력
    token_usage: Dict[str, TokenUsage]
    created_at: datetime
    last_updated: datetime

@dataclass
class PRStatus:
    mergeable: bool
    ci_status: str  # "success" | "failure" | "pending"
    last_checked: datetime
    failures: List[Failure]

@dataclass
class Failure:
    type: str  # "merge_conflict" | "test_failure" | "lint_error"
    files: Optional[List[str]]  # merge_conflict인 경우
    test_name: Optional[str]  # test_failure인 경우
    error_message: Optional[str]
    file: Optional[str]  # lint_error인 경우
    line: Optional[int]
    rule: Optional[str]
    message: Optional[str]
    detected_at: datetime
    scheduled_fix: datetime
    fix_attempts: int
    max_attempts: int
    status: str  # "pending" | "in_progress" | "fixed" | "failed"

@dataclass
class AutoFixAttempt:
    attempt: int
    timestamp: datetime
    fixes_applied: List[str]  # 수정된 실패 항목 타입들
    result: str  # "success" | "partial_success" | "failed"
    remaining_failures: Optional[List[str]]
```

### 3.3 토큰 사용량 (Token Usage)

```python
@dataclass
class TokenUsage:
    prompt: int
    completion: int
    
    @property
    def total(self) -> int:
        return self.prompt + self.completion
```

## 4. 인터페이스 정의

### 4.1 StateManager 클래스

```python
class StateManager:
    def __init__(self, repo: str, state_file_path: Optional[str] = None)
    # repo: "owner/repo-name" 형식
    
    def get_issue_state(self, issue_number: int) -> Optional[IssueState]
    def update_issue_stage(self, issue_number: int, stage: str) -> None
    def update_review_progress(self, issue_number: int, persona: str, round: int) -> None
    def set_worktree_path(self, issue_number: int, path: str) -> None
    def set_pr_number(self, issue_number: int, pr_number: int) -> None
    def update_pr_status(self, issue_number: int, pr_status: PRStatus) -> None
    def add_failure(self, issue_number: int, failure: Failure) -> None
    def update_failure_status(self, issue_number: int, failure_index: int, status: str) -> None
    def record_auto_fix_attempt(self, issue_number: int, attempt: AutoFixAttempt) -> None
    def record_token_usage(self, issue_number: int, agent: str, prompt: int, completion: int) -> None
    def mark_issue_completed(self, issue_number: int) -> None
    def get_all_active_issues(self) -> List[IssueState]
    def get_issues_with_scheduled_fixes(self) -> List[IssueState]
    def cleanup_old_issues(self, days: int = 30) -> int

class GlobalStateManager:
    def __init__(self, global_state_path: str = ".ai-dev-team/global_state.json")
    
    def register_project(self, project_id: int, project_name: str, repositories: List[Dict]) -> None
    def get_project_config(self, project_id: int) -> Optional[Dict]
    def add_scheduled_fix(self, issue_number: int, repo: str, scheduled_time: datetime, failures: List[str]) -> None
    def get_scheduled_fixes(self, before_time: Optional[datetime] = None) -> List[Dict]
    def remove_scheduled_fix(self, issue_number: int) -> None
    def update_resource_usage(self, usage: Dict) -> None
    def get_resource_usage(self) -> Dict
```

## 5. 주요 기능 명세

### 5.1 상태 조회
- **입력**: `issue_number`
- **출력**: `IssueState` 객체 또는 `None`
- **동작**: JSON 파일에서 해당 이슈의 상태를 읽어 객체로 변환
- **캐싱**: 메모리 캐시를 사용하여 빈번한 파일 읽기 방지

### 5.2 상태 업데이트
- **입력**: `issue_number`, 업데이트할 필드들
- **동작**:
  1. 현재 상태 로드
  2. 필드 업데이트
  3. `last_updated` 타임스탬프 갱신
  4. JSON 파일에 저장 (원자적 쓰기)
- **동시성**: 파일 잠금을 사용하여 동시 쓰기 방지

### 5.3 단계 전이 (Stage Transition)
- **유효한 전이**:
  - `planning` → `reviewing`
  - `reviewing` → `approved` (사람 승인)
  - `approved` → `developing`
  - `developing` → `testing`
  - `testing` → `completed` 또는 `auto-fixing` (PR 실패 시)
  - `auto-fixing` → `testing` (수정 완료 후 재확인)
- **검증**: 유효하지 않은 전이 시 `InvalidStateTransitionError` 발생

### 5.6 PR 상태 관리
- **PR 생성 시**: `pr_number` 및 초기 `pr_status` 설정
- **실패 감지 시**: `failures` 배열에 실패 항목 추가 및 `scheduled_fix` 설정
- **자동 수정 시도 시**: `fix_attempts` 증가 및 `status` 업데이트
- **수정 완료 시**: `auto_fix_history`에 기록 추가

### 5.7 자동 수정 스케줄링
- **스케줄 추가**: 실패 감지 시 전역 상태에 예약 정보 추가
- **스케줄 조회**: 특정 시간 이전의 예약된 수정 작업 조회
- **스케줄 제거**: 수정 완료 또는 최대 시도 횟수 초과 시 제거

### 5.4 토큰 사용량 기록
- **목적**: 비용 추적 및 최적화
- **기록 시점**: 각 에이전트의 작업 완료 시
- **집계**: 일별, 주별, 월별 통계 생성 가능

### 5.5 완료된 이슈 관리
- **이동**: `active_issues`에서 `completed_issues`로 이동
- **보관 기간**: 기본 30일 (설정 가능)
- **정리**: 오래된 완료 이슈는 주기적으로 삭제

## 6. 파일 형식 및 위치

### 6.1 파일 경로
- **Repository별 상태**: `projects/{project_id}__{name}/repositories/{owner}__{repo-name}/state.json`
- **전역 상태**: `.ai-dev-team/global_state.json`
- **예약된 수정 작업**: `.ai-dev-team/scheduled_fixes.json` (또는 global_state.json 내부)
- 설정 가능: 환경 변수로 경로 변경 가능

### 6.2 파일 형식
- **형식**: JSON (UTF-8 인코딩)
- **들여쓰기**: 2 스페이스 (가독성)
- **백업**: 업데이트 전 자동 백업 (`.state.json.bak`)

## 7. 에러 핸들링

### 7.1 예외 클래스
```python
class StateError(Exception): pass
class InvalidStateTransitionError(StateError): pass
class StateFileCorruptedError(StateError): pass
class ConcurrentWriteError(StateError): pass
```

### 7.2 복구 전략
- **파일 손상**: 백업 파일에서 복구 시도
- **동시 쓰기**: 재시도 로직 (최대 3회)
- **권한 오류**: 파일 권한 확인 및 오류 보고

## 8. 성능 요구사항
- **읽기 시간**: 상태 조회에 50ms 이내
- **쓰기 시간**: 상태 업데이트에 100ms 이내
- **동시성**: 최대 10개 스레드에서 동시 접근 가능

## 9. 보안 고려사항
- **파일 권한**: 상태 파일은 소유자만 읽기/쓰기 가능 (600)
- **민감 정보**: API 키 등은 상태 파일에 저장하지 않음
- **검증**: JSON 스키마 검증을 통한 데이터 무결성 보장

## 10. 테스트 시나리오

### 10.1 성공 케이스
1. 상태 생성 → 업데이트 → 조회 → 완료 처리
2. 여러 이슈 동시 상태 관리
3. 시스템 재시작 후 상태 복구

### 10.2 실패 케이스
1. 유효하지 않은 단계 전이 시도 → `InvalidStateTransitionError`
2. 손상된 JSON 파일 읽기 → 백업에서 복구
3. 동시 쓰기 충돌 → 재시도 로직 작동


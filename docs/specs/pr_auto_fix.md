# PR Auto-Fix Specification

## 1. 개요
PR 생성 후 발생하는 실패 항목(컨플릭트, 테스트 실패, 린트 에러)을 자동으로 감지하고 수정하는 시스템의 상세 명세입니다.

## 2. 목적
- **자동화**: PR 실패 시 수동 개입 없이 자동 수정
- **효율성**: 개발자가 볼 때는 이미 모든 검사를 통과한 상태
- **신뢰성**: 최대 재시도 제한을 통한 무한 루프 방지
- **추적성**: 모든 수정 시도와 결과를 기록

## 3. 실패 항목 타입

### 3.1 Merge Conflict
- **감지 방법**: GitHub API의 `mergeable` 필드가 `false`
- **원인**: Base 브랜치와의 충돌
- **수정 방법**: 충돌 파일 분석 및 자동 해결

### 3.2 Test Failure
- **감지 방법**: CI/CD 파이프라인의 테스트 단계 실패
- **원인**: 테스트 코드 또는 구현 코드의 오류
- **수정 방법**: 에러 로그 분석 및 코드 수정

### 3.3 Lint Error
- **감지 방법**: CI/CD 파이프라인의 린트 단계 실패 또는 린트 도구 출력
- **원인**: 코드 스타일 또는 품질 규칙 위반
- **수정 방법**: 린트 규칙에 맞게 코드 자동 수정

## 4. 인터페이스 정의

### 4.1 PRMonitor 클래스

```python
class PRMonitor:
    def __init__(self, github_client: GitHubClient)
    
    def check_pr_status(self, pr_number: int, repo: str) -> PRStatus
    def detect_failures(self, pr_status: PRStatus) -> List[Failure]
    def get_conflict_files(self, pr_number: int, repo: str) -> List[str]
    def get_test_failures(self, pr_number: int, repo: str) -> List[TestFailure]
    def get_lint_errors(self, pr_number: int, repo: str) -> List[LintError]
```

### 4.2 AutoFixScheduler 클래스

```python
class AutoFixScheduler:
    def __init__(self, global_state_manager: GlobalStateManager)
    
    def schedule_fix(
        self,
        issue_number: int,
        repo: str,
        failures: List[Failure],
        scheduled_time: Optional[datetime] = None
    ) -> None
    
    def get_scheduled_fixes(self, before_time: Optional[datetime] = None) -> List[ScheduledFix]
    def process_scheduled_fixes(self) -> List[FixResult]
    def cancel_scheduled_fix(self, issue_number: int) -> None
```

### 4.3 DeveloperAgent 확장 (Auto-Fix Mode)

```python
class DeveloperAgent:
    def fix_pr_failures(
        self,
        worktree_path: str,
        failures: List[Failure],
        original_plan: Plan
    ) -> FixResult
    
    def resolve_merge_conflict(
        self,
        worktree_path: str,
        conflict_file: str,
        base_branch: str
    ) -> ConflictResolution
    
    def fix_test_failures(
        self,
        worktree_path: str,
        test_failures: List[TestFailure]
    ) -> TestFixResult
    
    def fix_lint_errors(
        self,
        worktree_path: str,
        lint_errors: List[LintError]
    ) -> LintFixResult
```

### 4.4 데이터 모델

#### PRStatus
```python
@dataclass
class PRStatus:
    mergeable: bool
    ci_status: str  # "success" | "failure" | "pending"
    last_checked: datetime
    conflicts: List[str]  # 충돌 파일 목록
    test_results: Optional[TestResults]
    lint_results: Optional[LintResults]
```

#### Failure
```python
@dataclass
class Failure:
    type: str  # "merge_conflict" | "test_failure" | "lint_error"
    severity: str  # "high" | "medium" | "low"
    details: Dict[str, Any]  # 타입별 상세 정보
    detected_at: datetime
```

#### TestFailure
```python
@dataclass
class TestFailure:
    test_name: str
    error_message: str
    stack_trace: Optional[str]
    file_path: Optional[str]
    line_number: Optional[int]
```

#### LintError
```python
@dataclass
class LintError:
    file_path: str
    line_number: int
    column_number: Optional[int]
    rule: str
    message: str
    severity: str  # "error" | "warning"
```

#### FixResult
```python
@dataclass
class FixResult:
    issue_number: int
    attempt_number: int
    timestamp: datetime
    fixes_applied: List[str]  # 수정된 실패 항목 타입들
    remaining_failures: List[Failure]
    success: bool
    error_message: Optional[str]
```

## 5. 주요 기능 명세

### 5.1 PR 상태 모니터링
- **주기**: PR 생성 후 1분마다 상태 확인 (또는 Webhook 사용)
- **확인 항목**:
  1. `mergeable` 상태
  2. CI/CD 파이프라인 상태
  3. 테스트 결과
  4. 린트 결과
- **실패 감지**: 위 항목 중 하나라도 실패하면 실패 항목 리스트 생성

### 5.2 자동 수정 스케줄링
- **스케줄 시간**: 기본적으로 다음 스케줄 주기 (예: 1시간 후)
- **우선순위**: 실패 항목의 심각도에 따라 우선순위 설정
- **중복 방지**: 이미 예약된 이슈는 재예약하지 않음
- **상태 업데이트**: 이슈 상태를 `auto-fixing`으로 변경

### 5.3 Merge Conflict 해결
- **충돌 파일 분석**: Git conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) 분석
- **컨텍스트 이해**: 충돌 발생 원인 파악 (Base 브랜치 변경사항 분석)
- **자동 해결**: 충돌 해결 전략 적용
  - Base 브랜치 변경사항이 단순한 경우 자동 병합
  - 복잡한 경우 DeveloperAgent가 논리적으로 해결
- **검증**: 해결 후 테스트 실행하여 정상 동작 확인

### 5.4 테스트 실패 수정
- **에러 로그 분석**: 테스트 실패 원인 파악
- **코드 수정**: 실패 원인에 따라 코드 수정
  - Assertion 실패 → 로직 수정
  - 예외 발생 → 예외 처리 추가
  - 타임아웃 → 성능 최적화
- **재실행**: 수정 후 테스트 재실행하여 통과 확인

### 5.5 린트 에러 수정
- **규칙 분석**: 각 린트 에러의 규칙 및 메시지 분석
- **자동 수정**: 규칙에 맞게 코드 자동 수정
  - 줄 길이 초과 → 줄 나누기
  - 들여쓰기 오류 → 들여쓰기 수정
  - 사용하지 않는 import → 제거
- **수동 수정 필요 시**: 자동 수정 불가능한 경우 알림

### 5.6 재시도 전략
- **최대 시도 횟수**: 실패 항목당 최대 3회
- **백오프**: 각 시도 간 시간 간격 증가 (1시간 → 2시간 → 4시간)
- **실패 처리**: 3회 시도 후에도 실패 시 알림 발송 및 상태 업데이트

## 6. 워크플로우

```
PR 생성
  ↓
CI 실행
  ↓
PR 상태 확인 (PRMonitor)
  ↓
실패 감지?
  ├─ No → E2E Test 진행
  └─ Yes → 실패 항목 분석
       ↓
    스케줄 예약 (AutoFixScheduler)
       ↓
    다음 스케줄 도착
       ↓
    DeveloperAgent 실행 (Auto-Fix Mode)
       ├─ Merge Conflict 해결
       ├─ Test Failure 수정
       └─ Lint Error 수정
       ↓
    수정 사항 커밋 및 Push
       ↓
    PR 상태 재확인
       ├─ 성공 → E2E Test 진행
       └─ 실패 → 재시도 (최대 3회)
            └─ 3회 실패 → 알림 발송
```

## 7. 에러 핸들링

### 7.1 예외 클래스
```python
class AutoFixError(Exception): pass
class ConflictResolutionError(AutoFixError): pass
class TestFixError(AutoFixError): pass
class LintFixError(AutoFixError): pass
class MaxRetriesExceededError(AutoFixError): pass
```

### 7.2 복구 전략
- **수정 실패**: 이전 상태로 롤백 후 재시도
- **네트워크 오류**: 재시도 로직 적용
- **권한 오류**: GitHub API 권한 확인 및 오류 보고

## 8. 성능 요구사항
- **PR 상태 확인**: 평균 2초 이내
- **실패 감지**: 평균 5초 이내
- **수정 실행**: 실패 항목당 평균 5분 이내
- **전체 처리 시간**: 단일 PR의 모든 실패 항목 수정에 최대 30분

## 9. 보안 고려사항
- **코드 검토**: 자동 수정된 코드는 반드시 PR로 관리
- **권한 제한**: Worktree 내에서만 수정 작업 수행
- **변경 추적**: 모든 수정 사항은 Git 히스토리로 추적 가능

## 10. 테스트 시나리오

### 10.1 성공 케이스
1. Merge Conflict 자동 해결 → PR mergeable 상태로 변경
2. 테스트 실패 수정 → 모든 테스트 통과
3. 린트 에러 수정 → 린트 통과
4. 복합 실패 (여러 타입) → 모든 항목 수정 완료

### 10.2 실패 케이스
1. 복잡한 Merge Conflict (자동 해결 불가) → 수동 개입 필요 알림
2. 테스트 실패 원인 불명확 → 최대 시도 횟수 초과 후 알림
3. 린트 규칙 위반 (자동 수정 불가) → 알림 발송


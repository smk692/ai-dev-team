# Git Worktree Management Specification

## 1. 개요
각 GitHub 이슈별로 독립된 Git Worktree를 생성하고 관리하는 모듈의 상세 명세입니다.

## 2. 목적
- **격리성**: 메인 브랜치에 영향을 주지 않는 독립된 개발 환경 제공
- **병렬 처리**: 여러 이슈를 동시에 처리할 수 있는 구조
- **안전성**: 작업 실패 시 메인 저장소에 영향 없음

## 3. 인터페이스 정의

### 3.1 WorktreeManager 클래스

```python
class WorktreeManager:
    def __init__(self, base_repo_path: str, worktree_base_path: str = "/tmp/ai-dev-team/worktrees")
    
    def create_worktree(self, issue_number: int, branch_name: str) -> str
    def get_worktree_path(self, issue_number: int) -> Optional[str]
    def list_worktrees(self) -> List[WorktreeInfo]
    def remove_worktree(self, issue_number: int) -> None
    def cleanup_orphaned_worktrees(self) -> int
```

### 3.2 데이터 모델

#### WorktreeInfo
```python
@dataclass
class WorktreeInfo:
    issue_number: int
    path: str
    branch_name: str
    created_at: datetime
    last_accessed: datetime
    status: str  # "active" | "stale" | "merged"
```

## 4. 주요 기능 명세

### 4.1 Worktree 생성
- **입력**:
  - `issue_number`: GitHub 이슈 번호
  - `branch_name`: 생성할 브랜치명 (형식: `issue-{issue_number}`)
- **출력**: 생성된 워크트리의 절대 경로
- **경로 형식**: `/tmp/ai-dev-team/worktrees/issue_{issue_number}`
- **동작**:
  1. 베이스 저장소에서 새 브랜치 생성 (`git checkout -b {branch_name}`)
  2. 워크트리 경로에 브랜치 체크아웃 (`git worktree add {path} {branch_name}`)
  3. 상태 파일에 워크트리 정보 기록
- **예외**: 이미 존재하는 워크트리면 `WorktreeExistsError` 발생

### 4.2 Worktree 조회
- **입력**: `issue_number`
- **출력**: 워크트리 경로 또는 `None` (존재하지 않을 경우)
- **검증**: 경로가 존재하고 유효한 Git 저장소인지 확인

### 4.3 Worktree 삭제
- **입력**: `issue_number`
- **동작**:
  1. 워크트리 경로에서 Git 작업 정리 (`git worktree remove {path}`)
  2. 브랜치 삭제 (선택적, 설정에 따라)
  3. 상태 파일에서 정보 제거
- **예외**: 존재하지 않는 워크트리면 `WorktreeNotFoundError` 발생
- **안전성**: 작업 중인 워크트리는 삭제하지 않음 (검증 로직 필요)

### 4.4 고아 Worktree 정리
- **목적**: PR이 머지된 후 남아있는 워크트리 자동 정리
- **조건**: PR 상태가 "merged"이고 24시간 이상 경과한 워크트리
- **출력**: 정리된 워크트리 개수

## 5. 생명주기 관리

### 5.1 생성 시점
- 이슈에 `플랜 확인` 라벨이 추가될 때
- DeveloperAgent가 작업을 시작할 때

### 5.2 유지 기간
- 작업 중: 계속 유지
- PR 생성 후: 머지 완료까지 유지
- 머지 완료 후: 24시간 후 자동 정리 (또는 수동 정리)

### 5.3 삭제 시점
- PR 머지 완료 후 (자동)
- 이슈가 닫힌 후 (수동 또는 자동)
- 명시적 정리 요청 시

## 6. 상태 추적

### 6.1 상태 파일 위치
- `.ai-dev-team/worktrees.json` (또는 `state.json` 내부)

### 6.2 상태 정보
```json
{
  "worktrees": {
    "123": {
      "path": "/tmp/ai-dev-team/worktrees/issue_123",
      "branch_name": "issue-123",
      "created_at": "2024-01-04T10:00:00Z",
      "last_accessed": "2024-01-04T15:30:00Z",
      "status": "active"
    }
  }
}
```

## 7. 에러 핸들링

### 7.1 예외 클래스
```python
class WorktreeError(Exception): pass
class WorktreeExistsError(WorktreeError): pass
class WorktreeNotFoundError(WorktreeError): pass
class InvalidWorktreeError(WorktreeError): pass
class WorktreeInUseError(WorktreeError): pass
```

### 7.2 복구 전략
- **Git 충돌**: 워크트리 생성 실패 시 기존 워크트리 정리 후 재시도
- **디스크 공간 부족**: 오래된 워크트리 자동 정리 후 재시도
- **권한 오류**: 경로 권한 확인 및 오류 보고

## 8. 보안 고려사항
- **경로 검증**: 워크트리 경로가 허용된 디렉토리 내에 있는지 검증
- **심볼릭 링크 방지**: 악의적인 심볼릭 링크 생성 방지
- **권한 제한**: 워크트리 내에서 민감 파일 접근 차단

## 9. 성능 요구사항
- **생성 시간**: 워크트리 생성에 5초 이내
- **조회 시간**: 워크트리 경로 조회에 100ms 이내
- **동시 처리**: 최대 20개 워크트리 동시 관리 가능

## 10. 테스트 시나리오

### 10.1 성공 케이스
1. 워크트리 생성 → 개발 작업 → PR 생성 → 머지 → 자동 정리
2. 여러 워크트리 동시 생성 및 관리

### 10.2 실패 케이스
1. 이미 존재하는 워크트리 생성 시도 → `WorktreeExistsError`
2. 존재하지 않는 워크트리 삭제 시도 → `WorktreeNotFoundError`
3. 작업 중인 워크트리 강제 삭제 시도 → `WorktreeInUseError`


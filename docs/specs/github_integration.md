# GitHub Integration Specification

## 1. 개요
GitHub API를 통한 이슈 모니터링, 라벨 관리, PR 생성 등의 기능을 제공하는 모듈의 상세 명세입니다.

## 2. 인증 (Authentication)

### 2.1 GitHub App 인증
- **방식**: JWT (JSON Web Token) 기반 인증
- **필수 정보**:
  - `app_id`: GitHub App ID
  - `installation_id`: GitHub App Installation ID
  - `private_key`: PEM 형식의 Private Key 파일 경로

### 2.2 권한 스코프 (Permissions)
- **Issues**: Read & Write (이슈 읽기, 코멘트 작성, 라벨 변경)
- **Pull Requests**: Read & Write (PR 생성, 머지, 리뷰)
- **Repository Contents**: Read (코드베이스 분석용)
- **Metadata**: Read-only

## 3. 인터페이스 정의

### 3.1 GitHubClient 클래스

```python
class GitHubClient:
    def __init__(self, app_id: str, installation_id: str, private_key_path: str, repo_owner: str, repo_name: str)
    
    def get_issues_with_label(self, label: str) -> List[Issue]
    def get_issue(self, issue_number: int) -> Issue
    def add_comment(self, issue_number: int, comment: str) -> Comment
    def update_labels(self, issue_number: int, labels: List[str]) -> None
    def create_pull_request(self, title: str, body: str, head: str, base: str) -> PullRequest
    def get_pull_request(self, pr_number: int) -> PullRequest
    def merge_pull_request(self, pr_number: int, merge_method: str = "squash") -> MergeResult
```

### 3.2 데이터 모델

#### Issue
```python
@dataclass
class Issue:
    number: int
    title: str
    body: str
    labels: List[str]
    state: str  # "open" | "closed"
    created_at: datetime
    updated_at: datetime
    assignee: Optional[str]
```

#### PullRequest
```python
@dataclass
class PullRequest:
    number: int
    title: str
    body: str
    head: str  # 브랜치명
    base: str  # 베이스 브랜치명
    state: str  # "open" | "closed" | "merged"
    mergeable: bool
    created_at: datetime
```

## 4. 주요 기능 명세

### 4.1 이슈 모니터링
- **입력**: 라벨 이름 (예: "needs-plan")
- **출력**: 해당 라벨을 가진 모든 열린 이슈 리스트
- **폴링 주기**: 기본 60초 (설정 가능)
- **예외 처리**: API Rate Limit 초과 시 백오프 전략 적용

### 4.2 라벨 관리
- **라벨 흐름**: `needs-plan` → `planning` → `플랜 검토` → `플랜 확인` → `developing` → `testing` → `completed`
- **동작**: 기존 라벨을 제거하고 새 라벨을 추가 (덮어쓰기 방식)
- **검증**: 유효하지 않은 라벨 전이 시 `InvalidLabelTransitionError` 발생

### 4.3 PR 생성
- **입력**:
  - `title`: PR 제목 (형식: `feat: #이슈번호 - 설명`)
  - `body`: PR 본문 (플랜 요약 및 변경 사항 포함)
  - `head`: 소스 브랜치 (워크트리 브랜치)
  - `base`: 타겟 브랜치 (보통 "main" 또는 "develop")
- **출력**: 생성된 PR 객체
- **검증**: 브랜치가 존재하지 않으면 `BranchNotFoundError` 발생

## 5. 에러 핸들링

### 5.1 예외 클래스
```python
class GitHubAPIError(Exception): pass
class RateLimitExceededError(GitHubAPIError): pass
class InvalidLabelTransitionError(GitHubAPIError): pass
class BranchNotFoundError(GitHubAPIError): pass
class AuthenticationError(GitHubAPIError): pass
```

### 5.2 재시도 전략
- **Rate Limit**: 429 응답 시 `Retry-After` 헤더 값만큼 대기 후 재시도
- **일시적 오류**: 500대 응답 시 지수 백오프 (최대 3회)
- **인증 오류**: 즉시 실패 (재시도 불가)

## 6. 성능 요구사항
- **응답 시간**: API 호출당 평균 500ms 이하
- **동시 처리**: 최대 10개 이슈 동시 모니터링 가능
- **Rate Limit**: GitHub API 제한 내에서 동작 (시간당 5000 요청)

## 7. 테스트 시나리오

### 7.1 성공 케이스
1. 이슈 생성 → 라벨 추가 → 코멘트 작성 → PR 생성 → 머지
2. 여러 이슈 동시 모니터링 및 처리

### 7.2 실패 케이스
1. 잘못된 라벨 전이 시도 → `InvalidLabelTransitionError`
2. 존재하지 않는 브랜치로 PR 생성 시도 → `BranchNotFoundError`
3. Rate Limit 초과 → 자동 백오프 및 재시도


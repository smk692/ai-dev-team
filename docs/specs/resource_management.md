# Resource Management Specification

## 1. 개요
시스템 리소스(토큰, API Rate Limit, 병렬 처리 용량)를 관리하고 스로틀링을 수행하는 모듈의 상세 명세입니다.

## 2. 목적
- **비용 관리**: 토큰 사용량 추적 및 예산 초과 방지
- **Rate Limit 관리**: LLM API Rate Limit 자동 관리
- **병렬 처리 제어**: 시스템 안정성을 위한 동시 처리 제한
- **성능 최적화**: 리소스 사용 효율성 극대화

## 3. 관리 대상 리소스

### 3.1 토큰 사용량
- **Prompt Tokens**: 입력 토큰 수
- **Completion Tokens**: 출력 토큰 수
- **Total Tokens**: 전체 토큰 수
- **비용 추적**: 모델별 토큰 비용 계산

### 3.2 API Rate Limit
- **Requests per Minute**: 분당 요청 수 제한
- **Requests per Hour**: 시간당 요청 수 제한
- **Tokens per Minute**: 분당 토큰 수 제한
- **모델별 제한**: 각 LLM 모델의 고유 제한

### 3.3 병렬 처리 용량
- **전역 병렬 Repository 수**: 전체 시스템에서 동시 처리 가능한 Repository 수
- **Repository별 병렬 이슈 수**: 각 Repository당 동시 처리 가능한 이슈 수 (기본 5개)
- **전역 병렬 에이전트 수**: 전체 시스템에서 동시 실행 가능한 에이전트 수

## 4. 인터페이스 정의

### 4.1 ResourceManager 클래스

```python
class ResourceManager:
    def __init__(self, config: ResourceConfig)
    
    def check_token_budget(self, required_tokens: int) -> bool
    def consume_tokens(self, agent: str, model: str, prompt: int, completion: int) -> None
    def get_token_usage(self, period: str = "today") -> TokenUsage
    def reset_token_budget(self) -> None
    
    def check_rate_limit(self, model: str) -> bool
    def wait_for_rate_limit(self, model: str) -> None
    def get_rate_limit_status(self, model: str) -> RateLimitStatus
    
    def acquire_repository_slot(self, repo: str) -> bool
    def release_repository_slot(self, repo: str) -> None
    def get_available_repository_slots(self) -> int
    
    def acquire_agent_slot(self) -> bool
    def release_agent_slot(self) -> None
    def get_available_agent_slots(self) -> int
```

### 4.2 데이터 모델

#### ResourceConfig
```python
@dataclass
class ResourceConfig:
    max_parallel_repositories: int = 3
    max_parallel_issues_per_repo: int = 5
    max_total_concurrent_agents: int = 15
    token_budget_per_hour: int = 1000000
    token_budget_per_day: int = 10000000
    rate_limit_strategy: str = "token_bucket"  # "token_bucket" | "sliding_window"
```

#### TokenUsage
```python
@dataclass
class TokenUsage:
    prompt: int
    completion: int
    total: int
    cost: float  # USD
    period: str  # "hour" | "day" | "month"
    timestamp: datetime
    
    @property
    def cost_per_1k_tokens(self) -> float:
        # 모델별 비용 계산
        pass
```

#### RateLimitStatus
```python
@dataclass
class RateLimitStatus:
    model: str
    requests_remaining: int
    tokens_remaining: int
    reset_time: datetime
    limit_exceeded: bool
```

## 5. 주요 기능 명세

### 5.1 토큰 예산 관리
- **시간당 예산**: 기본 1,000,000 토큰
- **일일 예산**: 기본 10,000,000 토큰
- **예산 초과 시**: 작업 대기 또는 우선순위 조정
- **예산 추적**: 실시간 사용량 모니터링 및 알림

### 5.2 Rate Limit 관리
- **Token Bucket 알고리즘**: 토큰 버킷을 사용한 Rate Limit 관리
- **Sliding Window 알고리즘**: 슬라이딩 윈도우를 사용한 정확한 제한
- **자동 대기**: Rate Limit 초과 시 자동으로 대기 시간 계산 및 대기
- **재시도 전략**: Rate Limit 해제 후 자동 재시도

### 5.3 병렬 처리 제어
- **Repository 슬롯**: 전체 시스템에서 동시 처리 가능한 Repository 수 제한
- **이슈 슬롯**: 각 Repository당 동시 처리 가능한 이슈 수 제한
- **에이전트 슬롯**: 전체 시스템에서 동시 실행 가능한 에이전트 수 제한
- **우선순위 큐**: 슬롯이 부족할 때 우선순위에 따라 할당

### 5.4 리소스 모니터링
- **실시간 메트릭**: 현재 리소스 사용량 실시간 추적
- **히스토리**: 과거 리소스 사용 패턴 분석
- **알림**: 예산 초과 또는 Rate Limit 임박 시 알림
- **대시보드**: 리소스 사용 현황 시각화

## 6. 스로틀링 전략

### 6.1 Token Bucket 알고리즘
- **버킷 크기**: 시간당 예산과 동일
- **토큰 충전 속도**: 시간당 예산 / 3600초
- **토큰 소비**: 작업 실행 시 토큰 소비
- **대기**: 토큰 부족 시 충전 대기

### 6.2 우선순위 기반 스로틀링
- **높은 우선순위**: 사람 승인된 플랜, 자동 수정 작업
- **중간 우선순위**: 일반 플랜 작성, 검토 작업
- **낮은 우선순위**: 백그라운드 작업, 정리 작업

### 6.3 적응형 스로틀링
- **부하 감지**: 시스템 부하가 높을 때 자동으로 제한 강화
- **여유 감지**: 리소스가 여유로울 때 제한 완화
- **동적 조정**: 실시간으로 리소스 제한 동적 조정

## 7. 에러 핸들링

### 7.1 예외 클래스
```python
class ResourceError(Exception): pass
class TokenBudgetExceededError(ResourceError): pass
class RateLimitExceededError(ResourceError): pass
class NoAvailableSlotError(ResourceError): pass
```

### 7.2 복구 전략
- **토큰 예산 초과**: 다음 시간/날로 예산 리셋 대기
- **Rate Limit 초과**: Rate Limit 리셋 시간까지 대기
- **슬롯 부족**: 우선순위 큐에 추가하여 대기

## 8. 성능 요구사항
- **리소스 확인 시간**: 평균 10ms 이내
- **슬롯 할당 시간**: 평균 5ms 이내
- **토큰 추적 오버헤드**: 작업 시간의 1% 이하

## 9. 보안 고려사항
- **예산 정보**: 민감 정보이므로 접근 제한
- **Rate Limit 정보**: API 키 노출 방지를 위한 안전한 관리
- **리소스 로그**: 리소스 사용 로그는 암호화하여 저장

## 10. 테스트 시나리오

### 10.1 성공 케이스
1. 토큰 예산 내에서 작업 수행 → 정상 처리
2. Rate Limit 내에서 API 호출 → 정상 처리
3. 병렬 처리 슬롯 할당 및 해제 → 정상 동작

### 10.2 실패 케이스
1. 토큰 예산 초과 시도 → `TokenBudgetExceededError` 및 대기
2. Rate Limit 초과 시도 → 자동 대기 후 재시도
3. 슬롯 부족 시도 → 우선순위 큐에 추가


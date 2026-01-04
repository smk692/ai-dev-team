# Project Initialization Specification

## 1. 개요
새로운 GitHub Project 및 Repository를 시스템에 등록하고 SDD 기반 개발을 위한 초기 구조를 생성하는 모듈의 상세 명세입니다.

## 2. 목적
- **표준화**: 프로젝트 타입별 표준 SDD 구조 제공
- **자동화**: 수동 설정 작업 최소화
- **일관성**: 모든 프로젝트가 동일한 구조와 프로세스를 따르도록 보장
- **확장성**: 커스터마이징 가능한 템플릿 시스템

## 3. 프로젝트 타입

### 3.1 지원 프로젝트 타입
- **web_app**: 웹 애플리케이션 (Frontend + Backend)
- **api_service**: RESTful 또는 GraphQL API 서비스
- **library**: 재사용 가능한 라이브러리/패키지
- **monorepo**: 여러 패키지를 포함하는 모노레포

### 3.2 타입별 특징

#### web_app
- Frontend 및 Backend Repository 분리 또는 통합
- 빌드 및 배포 파이프라인 설정
- E2E 테스트 전략 포함

#### api_service
- API 엔드포인트 설계 및 문서화
- 인증/인가 전략
- 데이터베이스 스키마 관리

#### library
- 패키지 배포 전략
- 버전 관리 전략
- API 안정성 보장

#### monorepo
- 멀티 패키지 구조 관리
- 패키지 간 의존성 관리
- 통합 빌드 및 테스트 전략

## 4. 인터페이스 정의

### 4.1 ProjectInitializer 클래스

```python
class ProjectInitializer:
    def __init__(self, templates_dir: str = "templates/project_types")
    
    def initialize_project(
        self,
        project_id: int,
        project_name: str,
        project_type: str,  # "web_app" | "api_service" | "library" | "monorepo"
        repositories: List[Dict[str, str]],  # [{"owner": "...", "name": "..."}]
        template_customizations: Optional[Dict] = None
    ) -> ProjectConfig
    
    def generate_sdd_structure(
        self,
        repo: str,  # "owner/repo-name"
        project_type: str,
        custom_phases: Optional[List[str]] = None
    ) -> SDDStructure
    
    def list_available_templates(self) -> List[str]
    def get_template_info(self, template_name: str) -> TemplateInfo
```

### 4.2 데이터 모델

#### ProjectConfig
```python
@dataclass
class ProjectConfig:
    project_id: int
    project_name: str
    project_type: str
    repositories: List[Dict[str, str]]
    created_at: datetime
    config_path: str  # "projects/{project_id}__{name}/config.json"
```

#### SDDStructure
```python
@dataclass
class SDDStructure:
    repo: str
    base_path: str  # "projects/{project_id}__{name}/repositories/{owner}__{repo-name}"
    specs_dir: str  # "specs/"
    phases: List[PhaseSpec]
    
@dataclass
class PhaseSpec:
    name: str  # "phase1_core_infra", "phase2_agents", etc.
    file_path: str
    template_path: str
    description: str
```

## 5. 주요 기능 명세

### 5.1 프로젝트 초기화
- **입력**:
  - `project_id`: GitHub Project ID
  - `project_name`: 프로젝트 이름
  - `project_type`: 프로젝트 타입
  - `repositories`: Repository 목록
- **동작**:
  1. 프로젝트 디렉토리 구조 생성
  2. `config.json` 파일 생성
  3. 각 Repository에 대해 SDD 구조 생성
  4. 공유 컨텍스트 디렉토리 생성
- **출력**: `ProjectConfig` 객체

### 5.2 SDD 구조 생성
- **템플릿 선택**: 프로젝트 타입에 맞는 템플릿 선택
- **변수 치환**: 템플릿 내 변수들을 실제 값으로 치환
  - `{{repo_owner}}`, `{{repo_name}}`
  - `{{project_name}}`, `{{init_date}}`
  - `{{package_manager}}` (프로젝트 타입에 따라 자동 감지)
- **파일 생성**: 스펙 문서 파일들을 지정된 경로에 생성
- **커스터마이징**: 사용자 정의 Phase 추가 가능

### 5.3 템플릿 시스템
- **템플릿 위치**: `templates/project_types/{project_type}/`
- **템플릿 파일**: `.template` 확장자 또는 `{filename}.template`
- **템플릿 변수**: Jinja2 또는 유사한 템플릿 엔진 사용
- **템플릿 검증**: 템플릿 파일의 유효성 검사

## 6. 템플릿 구조 예시

### 6.1 web_app 템플릿 구조

```
templates/project_types/web_app/
├── config.json.template
├── specs/
│   ├── phase1_core_infra.md.template
│   ├── phase2_frontend.md.template
│   ├── phase3_backend.md.template
│   └── phase4_integration.md.template
└── README.md.template
```

### 6.2 템플릿 파일 예시 (phase1_core_infra.md.template)

```markdown
# Phase 1: Core Infrastructure Specification

## 프로젝트 정보
- **Repository**: {{repo_owner}}/{{repo_name}}
- **프로젝트 타입**: {{project_type}}
- **초기화 일자**: {{init_date}}
- **프로젝트**: {{project_name}}

## 1. 프로젝트 구조
[템플릿에 따라 자동 생성]

## 2. 의존성 관리
- **패키지 매니저**: {{package_manager}}
- **의존성 파일**: {{dependency_file}}

## 3. 빌드 및 배포
[템플릿에 따라 자동 생성]

## 4. 개발 환경 설정
[템플릿에 따라 자동 생성]
```

## 7. 생성되는 디렉토리 구조

```
projects/{project_id}__{project_name}/
├── config.json                        # 프로젝트 설정
├── shared_context/                    # Project 레벨 공유 컨텍스트
│   ├── api_contracts.json
│   ├── data_models.json
│   └── integration_points.md
└── repositories/
    └── {owner}__{repo-name}/
        ├── specs/
        │   ├── phase1_core_infra.md
        │   ├── phase2_*.md
        │   └── ...
        └── state.json
```

## 8. 에러 핸들링

### 8.1 예외 클래스
```python
class InitializationError(Exception): pass
class InvalidProjectTypeError(InitializationError): pass
class TemplateNotFoundError(InitializationError): pass
class RepositoryNotFoundError(InitializationError): pass
class TemplateValidationError(InitializationError): pass
```

### 8.2 복구 전략
- **템플릿 누락**: 기본 템플릿으로 대체 또는 오류 보고
- **Repository 접근 불가**: GitHub API 권한 확인 및 오류 보고
- **디렉토리 생성 실패**: 권한 확인 및 오류 보고

## 9. 성능 요구사항
- **초기화 시간**: 프로젝트당 10초 이내
- **템플릿 처리**: 템플릿 파일당 100ms 이내
- **동시 초기화**: 최대 3개 프로젝트 동시 초기화 가능

## 10. 테스트 시나리오

### 10.1 성공 케이스
1. web_app 타입 프로젝트 초기화 → 모든 파일 생성 확인
2. 커스터마이징된 Phase 추가 → 사용자 정의 Phase 포함 확인
3. 여러 Repository 동시 초기화 → 각 Repository별 구조 생성 확인

### 10.2 실패 케이스
1. 존재하지 않는 프로젝트 타입 지정 → `InvalidProjectTypeError`
2. 템플릿 파일 누락 → `TemplateNotFoundError`
3. Repository 접근 권한 없음 → `RepositoryNotFoundError`


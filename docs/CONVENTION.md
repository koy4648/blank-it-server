# 🛠 blank-it Project Conventions

본 문서는 **blank-it** 프로젝트의 일관된 코드 품질과 원활한 협업을 위한 개발 가이드라인을 정의합니다.

---

## 1. 🌿 Git Convention

### 💬 Commit Message Format
기본적으로 [Angular Commit Message Guidelines](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines)를 따릅니다.

> **`<type>: <description>`** (예: `feat: add post entity and status enum`)

| Type | Description |
| :--- | :--- |
| **feat** | 새로운 기능 추가 |
| **fix** | 버그 수정 |
| **docs** | 문서 수정 (README, CONVENTION 등) |
| **style** | 코드 의미에 영향을 주지 않는 수정 (Formatting, Linting) |
| **refactor** | 코드 리팩토링 |
| **test** | 테스트 코드 추가 및 수정 |
| **chore** | 빌드 업무, 패키지 설정, .gitignore 수정 등 |

### 🌳 Branch Strategy
- **main**: 프로덕션 배포용 브랜치
- **develop**: 개발 통합 브랜치
- **feature/**: 기능 개발용 브랜치 (예: `feature/post-api`)

---

## 2. ☕ Java/Spring Boot Coding Convention
### 📷 Code Style
- **Style Guide**: [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)를 기본으로 합니다.
- **Formatter**: IntelliJ 플러그인 `google-java-format`을 사용합니다.

### 🏷 Naming Rules
- **Classes**: PascalCase (예: `PostService`)
- **Methods/Variables**: camelCase (예: `findPublishedPosts`)
- **Constants**: UPPER_SNAKE_CASE (예: `MAX_POST_LIMIT`)
- **Packages**: 기능 중심의 계층형 구조 사용
    - `com.blankit.domain.[domain_name].[layer]`

### 🏗 Entity Design Principles (Lombok & JPA)
- **Setter 사용 지양**: 객체의 상태 변경은 의미 있는 비즈니스 메서드를 통해 수행합니다.
- **Lombok 활용**:
    - `@Getter` 사용
    - `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 사용하여 무분별한 객체 생성 방지
- **불변성 유지**: 가능한 경우 생성자 주입과 `final` 키워드를 활용합니다.

---

## 3. 🌐 API Design Convention

### 🔗 URL Structure
- 리소스 중심의 케밥 케이스(`kebab-case`)를 사용합니다.
- 버전 정보를 명시합니다: `/api/v1/...`
- 예: `POST /api/v1/posts`, `GET /api/v1/posts/{id}`

### 📦 Common Response Format
모든 API 응답은 아래와 같은 공통 구조를 유지합니다.
```json
{
  "success": true,
  "data": { ... },
  "error": {
    "code": "ERROR_CODE",
    "message": "Error description"
  }
}
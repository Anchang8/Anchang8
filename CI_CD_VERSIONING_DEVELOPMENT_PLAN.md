# CI/CD & Versioning 운영 정책 개발 계획서 (수정본)

## 문서 개요

본 문서는 **CI/CD & Versioning 운영 정책서**에 명시된 요구사항을 구현하기 위한 상세 개발 계획을 담고 있습니다.

**작성일**: 2025-01-XX  
**대상 프로젝트**: AXP (AI Platform)  
**정책 문서**: `CI_CD_VERSIONING_POLICY.md` (참조)

---

## 0. 수정 사항 요약

다음 항목은 기존 설계에서 실제 동작 문제가 발생할 수 있는 부분을 보완한 내용입니다.

1. **버전 산출 기준 일치**
   - **stg는 dev 버전 재사용**, **prd는 stg 기준 Minor +1**로 명확히 정리
   - `CURRENT_VERSION_DEV/STG/PRD`의 **조회 기준과 업데이트 기준**을 분리
2. **핫픽스 버전 흐름 보완**
   - `CURRENT_VERSION_HOTFIX` 변수 도입(핫픽스 Patch 보존)
   - hotfix/dev → hotfix/stg → hotfix/prd 순서 보장
3. **Trigger 규칙 정비**
   - `TARGET_PACKAGE=all`이면 변경 감지(`changes`)를 무시하고 **모든 패키지 빌드**
4. **수동 빌드 태그 생성 방식 수정**
   - YAML 변수에서 쉘 치환을 제거하고 **job script에서 태그 생성**
5. **Parent → Child 버전 전달 명시**
   - `dotenv`는 같은 파이프라인 내에서만 유효하므로 **trigger job에서 변수를 명시적으로 전달**

---

## 1. 현재 상태 분석

### 1.1 기존 CI/CD 구조

#### 1.1.1 Parent-Child Pipeline 구조
- **메인 파이프라인**: `.gitlab-ci.yml` (Root)
- **템플릿**: `.gitlab-ci-template.yml` (공통 규칙 및 템플릿)
- **패키지별 파이프라인**: 각 패키지 디렉토리의 `.gitlab-ci.yml`

**현재 구조:**
```
.gitlab-ci.yml (Root)
  └─> trigger_* jobs (Parent)
      └─> 각 패키지의 .gitlab-ci.yml (Child Pipeline)
```

#### 1.1.2 변경 감지 메커니즘 (기존 활용)
현재 GitLab CI는 이미 `changes:` 키워드를 사용하여 변경된 패키지를 감지합니다:

```yaml
.trigger_template:
  rules:
    # 모든 패키지 빌드 강제
    - if: '$TARGET_PACKAGE == "all"'
      when: on_success
    # 변경 감지 기반 빌드
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event" || $CI_PIPELINE_SOURCE == "push"'
      changes:
        - $PACKAGE_HOME/**/*
        - shared/**/*
```

**활용 방안:**
- **일반 릴리즈 (dev/stg/prd MR)**: `TARGET_PACKAGE=all` 자동 설정 → 모든 패키지 빌드
- **핫픽스**: 변경된 패키지 목록만 빌드 (동적 Child Pipeline)
- **수동 빌드**: 사용자가 `TARGET_PACKAGE` 선택
- MR diff 기반 변경 감지는 `$CI_MERGE_REQUEST_DIFF_BASE_SHA`와 `$CI_COMMIT_SHA`를 사용

#### 1.1.3 Harbor 설정
- **Harbor URL**: `$HARBOR_URL` (CI/CD Variables)
- **인증**: `$HARBOR_USER`, `$HARBOR_PASSWORD`
- **현재 이미지 태그**: `ci-optimization-${MAJOR_VERSION}_${CI_COMMIT_SHORT_SHA}` (제거 예정)

**필요한 변경:**
- Internal Harbor와 External Harbor 구분
- 환경별 Harbor 선택 로직 추가
- **이미지 태그 정책**:
  - 일반 릴리즈: `v{Major}.{Minor}.{Patch}[-suffix]` (예: `v1.6.3-dev`, `v1.6.3-stg`, `v1.6.0`)
  - 수동 빌드: `YYYY-MM-DD-{CI_COMMIT_SHORT_SHA}` (예: `2025-01-15-a1b2c3d4`)
  - `ci-optimization-` 접두사 제거

#### 1.1.4 버전 관리 현황
- **현재 상태**: 버전 관리 파일(`state.yml`) 없음
- **이미지 태그**: 커밋 기반 해시 사용
- **Git Tag**: 수동 생성

**필요한 작업:**
- GitLab Project Variables 기반 버전 관리 시스템 구축
- 버전 관리 로직 정합성 보완

---

## 2. 개발 범위 및 목표

### 2.1 핵심 목표

1. **MR 기반 배포 자동화**
   - `working/*` → `release` → `dev` → `stg` → `prd` 흐름 자동화
   - 각 단계별 자동 버전 증가 및 이미지 빌드

2. **GitLab Variables 기반 버전 관리**
   - `CURRENT_VERSION_DEV`, `CURRENT_VERSION_STG`, `CURRENT_VERSION_PRD` 관리
   - **핫픽스 패치 추적용 `CURRENT_VERSION_HOTFIX` 추가**
   - API 기반 버전 갱신 (Git Commit 없음)

3. **핫픽스 프로세스 자동화**
   - PRD Tag 기반 핫픽스 브랜치 생성
   - 변경된 패키지만 선택적 빌드
   - 자동 Backporting (후순위)

4. **빌드 범위 정책**
   - **일반 릴리즈 (dev/stg/prd MR)**: 모든 패키지 빌드 (버전 일관성)
   - **핫픽스**: 변경된 패키지만 빌드 (빠른 배포)
   - **수동 빌드**: 선택적 빌드 (개발/테스트 목적)

### 2.2 QA 프로세스 고려사항

**중요**: 현재 QA 파이프라인이 마련되지 않았으므로, QA는 **패키징 이후 별도로 진행**합니다.

- 패키징 성공 후 GitLab Variables 업데이트
- QA 실패 시 버전 증가 없이 재빌드 가능하도록 설계
- QA 승인은 수동 프로세스로 진행 (향후 자동화 예정)

---

## 3. 상세 개발 계획

### 3.1 브랜치 구조 설계

#### 3.1.1 일반 릴리즈 브랜치

| 브랜치 | 역할 | CI/CD 동작 |
|--------|------|-----------|
| `working/*` | 기능 개발 | 빌드 없음 (또는 웹에서 선택적 테스트 빌드) |
| `release` | 배포 준비 관문 | 빌드 없음, 코드 검증만 |
| `dev` | QA 개발 환경 | Patch +1, Internal Harbor 빌드, **모든 패키지 빌드** |
| `stg` | QA 스테이지 환경 | dev 버전 재사용, External Harbor 빌드, **모든 패키지 빌드** |
| `prd` | 고객 배포 환경 | Minor +1, Patch=0, External Harbor, Git Tag 생성, **모든 패키지 빌드** |

#### 3.1.2 핫픽스 브랜치

| 브랜치 | 역할 | CI/CD 동작 |
|--------|------|-----------|
| `hotfix` | 핫픽스 준비 관문 | 빌드 없음 |
| `hotfix/dev` | 핫픽스 QA 개발 | Patch +1, dev Harbor, 변경 패키지만 빌드 |
| `hotfix/stg` | 핫픽스 QA 스테이지 | 동일 Patch, stg Harbor, 변경 패키지만 빌드 |
| `hotfix/prd` | 핫픽스 고객 배포 | Suffix 제거, stg Harbor, Git Tag 생성 |

**구현 작업:**
- 브랜치 생성 가이드 문서 작성
- 브랜치 보호 규칙 설정 (GitLab UI에서 수동 설정 필요)

---

### 3.2 버전 관리 시스템 구축

#### 3.2.1 GitLab Variables 설정

**필수 Variables:**
```
CURRENT_VERSION_DEV: v1.0.0-dev (초기값)
CURRENT_VERSION_STG: v1.0.0-stg (초기값)
CURRENT_VERSION_PRD: v1.0.0 (초기값)
CURRENT_VERSION_HOTFIX: v1.0.0 (핫픽스 Patch 기준, 필요 시만 사용)
```

**API 토큰:**
```
GITLAB_API_TOKEN: Project Access Token (Maintainer 권한, api scope)
```

> `CURRENT_VERSION_HOTFIX`는 **hotfix/dev에서만 갱신**하며, hotfix/stg, hotfix/prd는 해당 값을 재사용합니다.

#### 3.2.2 버전 관리 로직 (CI 파일 내 직접 구현)

**구현 방식**: CI 파일 내에서 curl과 쉘 스크립트로 직접 처리  
**장점**: 별도 스크립트 파일 불필요, Python 의존성 없음

**버전 계산 로직 (수정본):**

```yaml
# .gitlab-ci-template.yml

.determine_version_template:
  stage: .pre
  image: alpine/curl
  resource_group: version_lock
  before_script:
    - apk add --no-cache jq
  script:
    - |
      set -eu

      # RELEASE_TYPE: normal | hotfix
      # TARGET_ENV: dev | stg | prd
      if [ "$RELEASE_TYPE" = "hotfix" ]; then
        case "$TARGET_ENV" in
          dev) BASE_VAR_NAME="CURRENT_VERSION_PRD" ;;
          stg|prd) BASE_VAR_NAME="CURRENT_VERSION_HOTFIX" ;;
          *) echo "Invalid TARGET_ENV: $TARGET_ENV"; exit 1 ;;
        esac
      else
        case "$TARGET_ENV" in
          dev) BASE_VAR_NAME="CURRENT_VERSION_DEV" ;;
          stg) BASE_VAR_NAME="CURRENT_VERSION_DEV" ;;
          prd) BASE_VAR_NAME="CURRENT_VERSION_STG" ;;
          *) echo "Invalid TARGET_ENV: $TARGET_ENV"; exit 1 ;;
        esac
      fi

      CURRENT_VERSION=$(curl -s --header "PRIVATE-TOKEN: $GITLAB_API_TOKEN" \
        "$CI_API_V4_URL/projects/$CI_PROJECT_ID/variables/$BASE_VAR_NAME" | \
        jq -r '.value')

      if [ -z "$CURRENT_VERSION" ] || [ "$CURRENT_VERSION" = "null" ]; then
        echo "Version variable $BASE_VAR_NAME is empty"; exit 1
      fi

      # v1.6.3-dev -> 1.6.3
      VERSION_CORE="${CURRENT_VERSION#v}"
      VERSION_CORE="${VERSION_CORE%%-*}"

      MAJOR="${VERSION_CORE%%.*}"
      REST="${VERSION_CORE#*.}"
      MINOR="${REST%%.*}"
      PATCH="${VERSION_CORE##*.}"

      if [ "$RELEASE_TYPE" = "hotfix" ]; then
        case "$TARGET_ENV" in
          dev)
            NEW_PATCH=$((PATCH + 1))
            CALCULATED_VERSION="v${MAJOR}.${MINOR}.${NEW_PATCH}-hotfix-dev"
            HOTFIX_BASE_VERSION="v${MAJOR}.${MINOR}.${NEW_PATCH}"
            ;;
          stg)
            CALCULATED_VERSION="v${MAJOR}.${MINOR}.${PATCH}-hotfix-stg"
            HOTFIX_BASE_VERSION="v${MAJOR}.${MINOR}.${PATCH}"
            ;;
          prd)
            CALCULATED_VERSION="v${MAJOR}.${MINOR}.${PATCH}"
            HOTFIX_BASE_VERSION="v${MAJOR}.${MINOR}.${PATCH}"
            ;;
        esac
      else
        case "$TARGET_ENV" in
          dev)
            NEW_PATCH=$((PATCH + 1))
            CALCULATED_VERSION="v${MAJOR}.${MINOR}.${NEW_PATCH}-dev"
            ;;
          stg)
            CALCULATED_VERSION="v${MAJOR}.${MINOR}.${PATCH}-stg"
            ;;
          prd)
            NEW_MINOR=$((MINOR + 1))
            CALCULATED_VERSION="v${MAJOR}.${NEW_MINOR}.0"
            ;;
        esac
      fi

      echo "Calculated version: $CALCULATED_VERSION"
      echo "CALCULATED_VERSION=$CALCULATED_VERSION" > .env.version

      if [ "$RELEASE_TYPE" = "hotfix" ]; then
        echo "HOTFIX_BASE_VERSION=$HOTFIX_BASE_VERSION" >> .env.version
      fi
  artifacts:
    reports:
      dotenv: .env.version
```

> **주의**: hotfix/stg, hotfix/prd는 `CURRENT_VERSION_HOTFIX`가 반드시 설정되어 있어야 합니다.

**버전 업데이트 로직 (수정본):**

```yaml
# .gitlab-ci-template.yml

.update_version_template:
  stage: finalize
  image: alpine/curl
  before_script:
    - apk add --no-cache jq
  script:
    - |
      set -eu

      CALCULATED_VERSION=$(grep -m1 '^CALCULATED_VERSION=' .env.version | cut -d'=' -f2)
      HOTFIX_BASE_VERSION=$(grep -m1 '^HOTFIX_BASE_VERSION=' .env.version | cut -d'=' -f2 || true)

      if [ "$RELEASE_TYPE" = "hotfix" ]; then
        if [ "$TARGET_ENV" = "prd" ]; then
          VAR_NAME="CURRENT_VERSION_PRD"
          VAR_VALUE="$CALCULATED_VERSION"
        else
          VAR_NAME="CURRENT_VERSION_HOTFIX"
          VAR_VALUE="${HOTFIX_BASE_VERSION:-$CALCULATED_VERSION}"
        fi
      else
        case "$TARGET_ENV" in
          dev) VAR_NAME="CURRENT_VERSION_DEV" ;;
          stg) VAR_NAME="CURRENT_VERSION_STG" ;;
          prd) VAR_NAME="CURRENT_VERSION_PRD" ;;
          *) echo "Invalid TARGET_ENV: $TARGET_ENV"; exit 1 ;;
        esac
        VAR_VALUE="$CALCULATED_VERSION"
      fi

      curl --request PUT \
        --header "PRIVATE-TOKEN: $GITLAB_API_TOKEN" \
        --header "Content-Type: application/json" \
        --data "{\"value\": \"$VAR_VALUE\"}" \
        "$CI_API_V4_URL/projects/$CI_PROJECT_ID/variables/$VAR_NAME"

      echo "Version updated: $VAR_NAME = $VAR_VALUE"
  rules:
    - when: on_success
```

#### 3.2.3 Resource Group 설정

**동시성 제어를 위한 Resource Group:**
- `.determine_version_template`에 `resource_group: version_lock` 설정
- 동시에 여러 파이프라인이 버전을 읽고 쓰는 것을 방지
- **hotfix/dev가 진행 중일 때는 다른 hotfix 흐름을 시작하지 않는 정책 권장**

---

### 3.3 브랜치별 파이프라인 규칙 구현

#### 3.3.1 Release 브랜치

**역할**: 코드 검증 및 관문 역할, 빌드 없음  
**주의**: `release` 브랜치에서도 테스트/정적 분석은 수행되도록 별도 rules 사용

```yaml
# build/trigger 계열 job에만 적용
.release_branch_build_rules_template:
  rules:
    - if: '$CI_COMMIT_BRANCH == "release"'
      when: never
```

#### 3.3.2 Dev 브랜치

**역할**: Patch 버전 증가, Internal Harbor 빌드, **모든 패키지 빌드**

```yaml
.dev_branch_rules_template:
  rules:
    - if: '$CI_COMMIT_BRANCH == "dev" && $CI_PIPELINE_SOURCE == "merge_request_event"'
      variables:
        TARGET_ENV: "dev"
        RELEASE_TYPE: "normal"
        TARGET_PACKAGE: "all"

determine_version_dev:
  extends: .determine_version_template
  variables:
    TARGET_ENV: "dev"
    RELEASE_TYPE: "normal"
  rules:
    - if: '$CI_COMMIT_BRANCH == "dev" && $CI_PIPELINE_SOURCE == "merge_request_event"'

docker_build_dev:
  extends: .docker_build_template
  stage: build
  needs:
    - determine_version_dev
  variables:
    DOCKER_IMAGE_TAG: ${CALCULATED_VERSION}
  environment: dev
  rules:
    - if: '$CI_COMMIT_BRANCH == "dev" && $CI_PIPELINE_SOURCE == "merge_request_event"'

update_version_dev:
  stage: finalize
  extends: .update_version_template
  variables:
    TARGET_ENV: "dev"
    RELEASE_TYPE: "normal"
  rules:
    - if: '$CI_COMMIT_BRANCH == "dev" && $CI_PIPELINE_SOURCE == "merge_request_event"'
      when: on_success
```

#### 3.3.3 Stg 브랜치

**역할**: dev 버전 재사용, External Harbor 빌드, **모든 패키지 빌드**

```yaml
.stg_branch_rules_template:
  rules:
    - if: '$CI_COMMIT_BRANCH == "stg" && $CI_PIPELINE_SOURCE == "merge_request_event"'
      variables:
        TARGET_ENV: "stg"
        RELEASE_TYPE: "normal"
        TARGET_PACKAGE: "all"

determine_version_stg:
  extends: .determine_version_template
  variables:
    TARGET_ENV: "stg"
    RELEASE_TYPE: "normal"
  rules:
    - if: '$CI_COMMIT_BRANCH == "stg" && $CI_PIPELINE_SOURCE == "merge_request_event"'

docker_build_stg:
  extends: .docker_build_template
  stage: build
  needs:
    - determine_version_stg
  variables:
    DOCKER_IMAGE_TAG: ${CALCULATED_VERSION}
  environment: stg
  rules:
    - if: '$CI_COMMIT_BRANCH == "stg" && $CI_PIPELINE_SOURCE == "merge_request_event"'
```

#### 3.3.4 Prd 브랜치

**역할**: Minor 증가, External Harbor, Git Tag 생성, **모든 패키지 빌드**

```yaml
.prd_branch_rules_template:
  rules:
    - if: '$CI_COMMIT_BRANCH == "prd" && $CI_PIPELINE_SOURCE == "merge_request_event"'
      variables:
        TARGET_ENV: "prd"
        RELEASE_TYPE: "normal"
        TARGET_PACKAGE: "all"

determine_version_prd:
  extends: .determine_version_template
  variables:
    TARGET_ENV: "prd"
    RELEASE_TYPE: "normal"
  rules:
    - if: '$CI_COMMIT_BRANCH == "prd" && $CI_PIPELINE_SOURCE == "merge_request_event"'

docker_build_prd:
  extends: .docker_build_template
  stage: build
  needs:
    - determine_version_prd
  variables:
    DOCKER_IMAGE_TAG: ${CALCULATED_VERSION}
  environment: prd
  rules:
    - if: '$CI_COMMIT_BRANCH == "prd" && $CI_PIPELINE_SOURCE == "merge_request_event"'

create_git_tag:
  stage: finalize
  image: alpine/git
  variables:
    GIT_DEPTH: "0"
  script:
    - apk add --no-cache curl
    - |
      VERSION=$(grep -m1 '^CALCULATED_VERSION=' .env.version | cut -d'=' -f2)
      git config user.name "CI Bot"
      git config user.email "ci-bot@example.com"
      git tag -a "$VERSION" -m "Release $VERSION"
      git push origin "$VERSION"
  rules:
    - if: '$CI_COMMIT_BRANCH == "prd" && $CI_PIPELINE_SOURCE == "merge_request_event"'
      when: on_success
```

---

### 3.4 핫픽스 프로세스 구현

**핫픽스와 일반 릴리즈의 차이:**

| 구분 | 일반 릴리즈 (dev/stg/prd MR) | 핫픽스 |
|------|---------------------------|--------|
| **빌드 범위** | **모든 패키지 빌드** | **변경된 패키지만 빌드** |
| **TARGET_PACKAGE** | `all` (자동 설정) | 변경된 패키지 목록 (동적 파이프라인) |
| **버전 증가** | Patch/Minor 증가 | Patch 증가 (hotfix 흐름에서만) |
| **QA 범위** | 전체 시스템 | 변경된 패키지만 |

#### 3.4.1 핫픽스 브랜치 생성

**수동 작업** (자동화 예정):
```bash
git checkout -b hotfix v1.5.0
git push origin hotfix
```

#### 3.4.2 변경된 패키지 감지 및 자동 설정

**문제점**: 파이프라인 생성 시점에 rules가 확정되므로, **동일 파이프라인 내부에서 변수로 rules를 제어할 수 없음**

**✅ 해결 방법: Dynamic Child Pipeline**

**스크립트**: `scripts/generate_hotfix_ci.py` (수정본 예시)

```python
import subprocess
import sys
import yaml
from pathlib import Path

PACKAGES_FILE = Path("ci/packages.yml")

def load_all_packages() -> list[str]:
    if PACKAGES_FILE.exists():
        data = yaml.safe_load(PACKAGES_FILE.read_text())
        return data.get("packages", [])
    # fallback: 예시 (실제 구조에 맞게 수정 필요)
    return [
        "agent/agents_backend",
        "common/auth",
        "serving",
    ]

def detect_changed_packages(base_sha: str, head_sha: str) -> list[str]:
    result = subprocess.run(
        ["git", "diff", "--name-only", base_sha, head_sha],
        capture_output=True,
        text=True,
        check=False,
    )

    changed_files = [p for p in result.stdout.splitlines() if p]
    changed_packages = set()

    for file_path in changed_files:
        parts = file_path.split("/")
        if not parts:
            continue
        if parts[0] == "shared":
            return ["all"]
        if len(parts) >= 2:
            changed_packages.add("/".join(parts[:2]))

    return sorted(changed_packages)

def generate_trigger_jobs(changed_packages: list[str], all_packages: list[str]) -> dict:
    jobs = {}
    if "all" in changed_packages:
        target_list = all_packages
    else:
        target_list = [p for p in changed_packages if p in all_packages]

    for package in target_list:
        job_name = package.replace("/", "-")
        jobs[f"trigger_{job_name}"] = {
            "extends": ".trigger_template",
            "variables": {
                "PACKAGE_HOME": package,
                "TRIGGER_YAML": ".gitlab-ci.yml",
            },
        }

    return jobs

def main() -> None:
    base_sha = sys.argv[1]
    head_sha = sys.argv[2]

    all_packages = load_all_packages()
    changed_packages = detect_changed_packages(base_sha, head_sha)
    if not changed_packages:
        # 변경 파일이 없으면 파이프라인 생성 중단(실수 방지)
        print("workflow:\n  rules:\n    - when: never")
        return

    jobs = generate_trigger_jobs(changed_packages, all_packages)
    pipeline_config = {
        "include": [{"local": ".gitlab-ci-template.yml"}],
        **jobs,
    }

    print(yaml.dump(pipeline_config, default_flow_style=False, sort_keys=False))

if __name__ == "__main__":
    main()
```

**GitLab CI/CD Job 구현 (수정본):**

```yaml
# .gitlab-ci-template.yml

generate_hotfix_pipeline:
  stage: .pre
  image: python:3.9-slim
  before_script:
    - pip install pyyaml
  script:
    - |
      BASE_SHA=${CI_MERGE_REQUEST_DIFF_BASE_SHA:-$CI_COMMIT_BEFORE_SHA}
      HEAD_SHA=${CI_COMMIT_SHA}
      python3 scripts/generate_hotfix_ci.py "$BASE_SHA" "$HEAD_SHA" > hotfix-child-ci.yml
      echo "Generated hotfix pipeline configuration:"
      cat hotfix-child-ci.yml
  artifacts:
    paths:
      - hotfix-child-ci.yml
    expire_in: 1 hour
  rules:
    - if: '$CI_COMMIT_BRANCH =~ /^hotfix/ && $CI_PIPELINE_SOURCE == "merge_request_event"'

trigger_hotfix_child:
  stage: trigger
  trigger:
    include:
      - artifact: hotfix-child-ci.yml
        job: generate_hotfix_pipeline
    strategy: depend
    forward:
      pipeline_variables: true
  needs:
    - job: generate_hotfix_pipeline
      artifacts: true
  rules:
    - if: '$CI_COMMIT_BRANCH =~ /^hotfix/ && $CI_PIPELINE_SOURCE == "merge_request_event"'
```

#### 3.4.3 핫픽스 버전 관리

```yaml
determine_version_hotfix_dev:
  extends: .determine_version_template
  variables:
    TARGET_ENV: "dev"
    RELEASE_TYPE: "hotfix"
  rules:
    - if: '$CI_COMMIT_BRANCH =~ /^hotfix\/dev/ && $CI_PIPELINE_SOURCE == "merge_request_event"'

determine_version_hotfix_stg:
  extends: .determine_version_template
  variables:
    TARGET_ENV: "stg"
    RELEASE_TYPE: "hotfix"
  rules:
    - if: '$CI_COMMIT_BRANCH =~ /^hotfix\/stg/ && $CI_PIPELINE_SOURCE == "merge_request_event"'

determine_version_hotfix_prd:
  extends: .determine_version_template
  variables:
    TARGET_ENV: "prd"
    RELEASE_TYPE: "hotfix"
  rules:
    - if: '$CI_COMMIT_BRANCH =~ /^hotfix\/prd/ && $CI_PIPELINE_SOURCE == "merge_request_event"'
```

**핫픽스 버전 증가 규칙:**
- **hotfix/dev**: Patch +1 → `vX.Y.(Z+1)-hotfix-dev`
- **hotfix/stg**: 동일 Patch → `vX.Y.Z-hotfix-stg`
- **hotfix/prd**: Suffix 제거 → `vX.Y.Z`

#### 3.4.4 핫픽스 Backporting
**이 부분은 아직 상의되지 않았으니 아직 수행하지 않는다.**

---

### 3.5 Harbor 설정

#### 3.5.1 환경별 Harbor URL 설정

```
HARBOR_USER: (공통)
HARBOR_PASSWORD: (공통)
HARBOR_URL: aip-harbor.sktai.io (dev 환경용)
HARBOR_URL: aip-stg-harbor.sktai.io (stg/prd 환경용)
```

**설명:**
- `HARBOR_URL`은 GitLab의 `environment` 스코프를 이용해 자동 선택됨
  - `environment: dev` → dev용 HARBOR_URL
  - `environment: stg` → stg용 HARBOR_URL
  - `environment: prd` → prd용 HARBOR_URL

---

### 3.6 수동 테스트 빌드 지원 (수정본)

**이미지 태그 정책:**
- 수동 빌드 태그: `YYYY-MM-DD-{CI_COMMIT_SHORT_SHA}`
- 태그 생성은 **job script에서 수행** (YAML 변수에서 쉘 치환 금지)

```yaml
.manual_build_rules_template:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "web"'
      variables:
        SKIP_VERSION_UPDATE: "true"
        SKIP_GIT_TAG: "true"
        RUN_STAGE: "build"

manual_docker_build:
  extends: .docker_build_template
  stage: build
  before_script:
    - |
      export DOCKER_IMAGE_TAG="$(date +%Y-%m-%d)-${CI_COMMIT_SHORT_SHA}"
      echo "DOCKER_IMAGE_TAG=$DOCKER_IMAGE_TAG" > .env.manual
      if [ -z "$USE_OBFUSCATION" ]; then
        if [ "$DEPLOY_ENVIRONMENT" = "dev" ]; then
          export USE_OBFUSCATION="false"
        else
          export USE_OBFUSCATION="true"
        fi
      fi
  artifacts:
    reports:
      dotenv: .env.manual
  rules:
    - if: '$CI_PIPELINE_SOURCE == "web"'
```

---

### 3.7 쿠버네티스 배포 Job 구현

#### 3.7.1 배포 Job 구조 (수정본)

```yaml
.deploy_template:
  stage: deploy
  image:
    name: aip-harbor.sktai.io/sktai-public/kubectl:latest
    pull_policy: if-not-present
    entrypoint: [""]
  before_script:
    - mkdir -p `dirname "$KUBECONFIG"`
    - echo "$KUBECONFIG_ENCODED" | base64 -d > "$KUBECONFIG"
  script:
    - |
      if [ -f .env.version ]; then
        IMAGE_TAG=$(grep -m1 '^CALCULATED_VERSION=' .env.version | cut -d'=' -f2)
      else
        IMAGE_TAG="${MANUAL_DOCKER_IMAGE_TAG:-${DOCKER_IMAGE_TAG}}"
      fi
      if [ -z "$IMAGE_TAG" ]; then
        echo "IMAGE_TAG is empty"; exit 1
      fi

      FULL_IMAGE_NAME="${HARBOR_URL}/${DOCKER_IMAGE_NAME}:${IMAGE_TAG}"
      echo "Deploying ${FULL_IMAGE_NAME} to ${OVERWRITED_DEPLOYMENT}"
      kubectl set image deployment/$K8S_DEPLOYMENT *=${FULL_IMAGE_NAME} -n $K8S_NAMESPACE
      kubectl rollout status deployment/$K8S_DEPLOYMENT -n $K8S_NAMESPACE --timeout=300s
  environment: $OVERWRITED_DEPLOYMENT
  rules:
    - when: never
```

---

## 4. 구현 단계별 계획

### Phase 1: 기반 구축 (1주)

1. **버전 관리 로직 구현**
   - [ ] `.determine_version_template` 구현 (수정본 적용)
   - [ ] `.update_version_template` 구현
   - [ ] Resource Group 설정

2. **GitLab Variables 초기화**
   - [ ] `CURRENT_VERSION_DEV`, `CURRENT_VERSION_STG`, `CURRENT_VERSION_PRD`, `CURRENT_VERSION_HOTFIX`
   - [ ] `GITLAB_API_TOKEN` 설정

3. **기본 브랜치 규칙 추가**
   - [ ] `.release_branch_build_rules_template`
   - [ ] `.dev_branch_rules_template`
   - [ ] `.stg_branch_rules_template`
   - [ ] `.prd_branch_rules_template`

---

## 5. 이미지 태그 정책 요약

| 빌드 유형 | 태그 형식 | 예시 | Harbor | 버전 업데이트 |
|----------|----------|------|--------|-------------|
| **Dev MR 빌드** | `v{Major}.{Minor}.{Patch}-dev` | `v1.6.3-dev` | Internal | ✅ Patch +1 |
| **Stg MR 빌드** | `v{Major}.{Minor}.{Patch}-stg` | `v1.6.3-stg` | External | ✅ dev 재사용 |
| **Prd MR 빌드** | `v{Major}.{Minor}.{Patch}` | `v1.7.0` | External | ✅ Minor +1 |
| **핫픽스 Dev** | `v{Major}.{Minor}.{Patch}-hotfix-dev` | `v1.5.1-hotfix-dev` | Internal | ✅ Patch +1 |
| **핫픽스 Stg** | `v{Major}.{Minor}.{Patch}-hotfix-stg` | `v1.5.1-hotfix-stg` | External | ❌ 동일 Patch |
| **핫픽스 Prd** | `v{Major}.{Minor}.{Patch}` | `v1.5.1` | External | ✅ CURRENT_VERSION_PRD 갱신 |
| **수동 빌드** | `YYYY-MM-DD-{SHA}` | `2025-01-15-a1b2c3d4` | 선택 | ❌ 스킵 |

---

## 6. 리스크 및 대응 방안 (수정본)

### 6.1 동시성 문제
- Resource Group으로 동시성 제어
- **hotfix 흐름은 한 번에 하나만 진행하도록 운영 정책 권장**

### 6.2 QA 실패 시나리오
- QA 실패 시 버전 변수 업데이트 안 함
- 동일 base에서 재빌드 가능

### 6.3 GitLab API Rate Limit
- API 호출 최소화
- 실패 시 재시도 로직 도입 고려

---

## 7. 참고 자료

- [GitLab CI/CD Documentation](https://docs.gitlab.com/ee/ci/)
- [GitLab API Documentation](https://docs.gitlab.com/ee/api/)
- [GitLab Resource Groups](https://docs.gitlab.com/ee/ci/resource_groups/)
- [Semantic Versioning](https://semver.org/)

---

**문서 버전**: 1.1  
**최종 수정일**: 2025-01-XX  
**작성자**: AI Assistant  
**검토자**: (대기)

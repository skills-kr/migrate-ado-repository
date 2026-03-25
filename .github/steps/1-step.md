## 1단계: Azure DevOps 환경 설정하기

Azure DevOps 저장소 마이그레이션 실습에 오신 것을 환영합니다! 이 실습 워크샵에서는 GitHub의 공식 마이그레이션 도구를 사용하여 Azure DevOps에서 GitHub으로 저장소를 마이그레이션하는 방법을 배웁니다.

```mermaid
flowchart LR
    A[1단계: Azure DevOps 환경 설정] --> B[2단계: GitHub 마이그레이션 도구 설정]
    B --> C[3단계: 저장소 마이그레이션]
    C --> D[검토 및 다음 단계]

    style A fill:#0969da,color:#ffffff
    style B fill:#8250df,color:#ffffff
    style C fill:#1a7f37,color:#ffffff
    style D fill:#bc4c00,color:#ffffff
```

Azure DevOps에서 GitHub으로의 마이그레이션을 연습하려면 실제 환경과 유사한 소스 환경이 필요합니다. 이 실습에서는 Git 히스토리와 메타데이터를 보존하면서 높은 충실도의 마이그레이션을 제공하는 GitHub의 공식 마이그레이션 도구인 [GitHub Enterprise Importer](https://docs.github.com/migrations/using-github-enterprise-importer/understanding-github-enterprise-importer/about-github-enterprise-importer)를 사용하는 방법을 배웁니다. Azure DevOps 인증을 위한 Personal Access Token과 완전한 프로젝트 환경을 자동으로 구축하는 제공된 스크립트를 사용하게 됩니다.

이 접근 방식은 다음을 포함하는 기존 Azure DevOps 프로젝트가 있는 실제 마이그레이션 시나리오를 시뮬레이션합니다:

- 코드, 커밋, 브랜치가 있는 샘플 저장소
- 작업 항목 (사용자 스토리, 작업, 버그)
- 프로젝트 설정 및 구성

### ⌨️ 활동: Codespace에 로그인하기

프로젝트 환경을 시작합시다. 이 실습은 **반드시** GitHub Codespace 내에서 실행해야 합니다.

1. 아래 버튼을 사용하여 새 탭에서 **Create Codespace** 페이지를 엽니다. 기본 구성을 사용하세요.

   [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/{{full_repo_name}}?quickstart=1)

1. Visual Studio Code가 브라우저에 완전히 로드될 때까지 잠시 기다리세요. 1~2분 정도 걸릴 수 있습니다.

### ⌨️ 활동: Azure DevOps Personal Access Token 생성하기

이제 이 실습을 위한 모의 프로젝트를 생성할 수 있도록 [Azure DevOps](https://dev.azure.com/) 자격 증명을 구성합시다.

> [!NOTE]
> Azure DevOps 계정이 없는 경우 이 [가이드](https://learn.microsoft.com/azure/devops/user-guide/sign-up-invite-teammates?view=azure-devops&tabs=microsoft-account)를 따라 무료로 가입할 수 있습니다. 계정이 있으면 이 [지침](https://learn.microsoft.com/azure/devops/organizations/accounts/create-organization?view=azure-devops)을 사용하여 새 조직을 만들 수 있습니다.

1. 새 브라우저 탭에서 [Azure DevOps](https://dev.azure.com/) 조직으로 이동합니다.
   > 🪧 **참고:** 이 링크가 조직으로 리디렉션되지 않으면 [ADO 조직 선택 포털](https://aex.dev.azure.com/)에서 조직을 선택할 수 있습니다.
1. 오른쪽 상단의 프로필 사진 옆에 있는 `User Settings`를 클릭합니다.
1. 드롭다운 메뉴에서 `Personal access tokens`를 선택합니다. `New Token`을 클릭하여 새 Personal Access Token을 생성합니다.
1. 토큰에 설명적인 이름을 지정하고 (예: `GitHub Skills Migration Exercise`) 만료 기간을 짧게 설정합니다 (예: 1일).
1. `Scopes`에서 `Custom defined`를 선택하고 다음 범위를 선택합니다:

   - **Project and Team**: Read, write & manage (프로젝트 생성용)
   - **Code**: Read, write & manage (저장소, 브랜치, 파일 생성용)
   - **Work Items**: Read & write (작업 항목 생성용)
   - **Build**: Read & execute (파이프라인 생성 및 관리용)
   - **Identity**: Read (마이그레이션 도구에 필요)

    <details>
    <summary>일부 범위가 보이지 않나요? 👀 </summary><br/>

    이 뷰 하단의 **Show all scopes**를 클릭하세요

    <img width="600" alt="토큰 범위 뷰 하단의 Show all scopes 링크" src="https://raw.githubusercontent.com/skills-kr/migrate-ado-repository/main/.github/images/show-all-scopes-link.png" />

    </details>

1. `Create`를 클릭하고 토큰을 안전하게 저장하세요. 다시 볼 수 없습니다.

### ⌨️ 활동: 모의 Azure 프로젝트 생성하기

이제 해당 토큰을 사용하여 다음 단계에서 GitHub으로 마이그레이션할 모의 ADO 프로젝트를 생성할 차례입니다!

1. 먼저 Codespace에서 `ado/config.yml` 설정 파일을 열어 Azure DevOps 조직 URL을 구성합니다.

1. `ado_url` 값을 Azure DevOps 조직 URL로 업데이트합니다 (예: `https://dev.azure.com/your-org`):

1. 부트스트랩 스크립트를 실행합니다. 이 스크립트는 설정 파일의 정보를 소싱하고 [Terraform](https://developer.hashicorp.com/terraform) 스크립트를 실행하여 프로젝트를 생성합니다.

   ```bash
   ./ado/bootstrap.sh --ado-token "YOUR_TOKEN_HERE"
   ```

1. 스크립트가 Terraform 구성을 초기화하고 적용하는 출력을 확인합니다.
1. 스크립트가 성공적으로 완료되면 Mona가 다음 단계를 댓글로 안내합니다.

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- 조직 URL이 올바른지 다시 확인하세요
- 권한 오류가 발생하면 토큰에 올바른 범위가 있는지 확인하고 명령을 다시 실행하세요

</details>

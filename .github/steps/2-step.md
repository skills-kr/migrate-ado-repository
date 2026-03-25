## 2단계: GitHub 마이그레이션 도구 설정

🎉 **축하합니다!** 새 Azure DevOps 환경을 성공적으로 생성했습니다!

Azure DevOps 저장소를 잠시 살펴보세요:

| 구성 요소           | 세부 사항               | 링크                                                                                                           |
| ------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| 📁 **저장소**       | {{ repository_name }}   | [저장소 보기]({{ ado_repository_url }})                                                                        |
| 🌿 **브랜치**       | 모든 저장소 브랜치       | [브랜치 보기]({{ organization_url }}/{{ project_name }}/\_git/{{ repository_name }}/branches)                   |
| 📋 **작업 항목**    | 샘플 작업 항목           | [작업 항목 보기]({{ organization_url }}/{{ project_name }}/\_workitems/edit/{{ update_readme_work_item_id }}/)   |
| 🔄 **Pull Request** | 열린 Pull Request        | [Pull Request 보기]({{ organization_url }}/{{ project_name }}/\_git/{{ repository_name }}/pullrequests)         |

이 Azure DevOps 환경에는 GitHub으로 마이그레이션할 샘플 저장소, 작업 항목, Pull Request 및 기타 구성 요소가 포함되어 있습니다. 마이그레이션 프로세스를 시작하기 전에 자유롭게 둘러보고 구조에 익숙해지세요.

이제 이 Azure DevOps 프로젝트를 GitHub으로 마이그레이션하기 위한 GitHub 마이그레이션 도구를 설정합시다.

### ⌨️ 활동: GitHub Personal Access Token 설정

이 Codespace에서 제공되는 GitHub 토큰은 제한된 범위를 가지고 있습니다. 마이그레이션 작업 및 확장 설치를 위해 `admin:org` 접근을 포함한 더 넓은 권한의 토큰이 필요합니다. 필요한 정확한 범위는 [GitHub Docs](https://docs.github.com/migrations/using-github-enterprise-importer/migrating-from-azure-devops-to-github-enterprise-cloud/managing-access-for-a-migration-from-azure-devops#personal-access-tokens-for-github)에서 확인할 수 있습니다.

> [!IMPORTANT]
> 마이그레이션을 수행하려면 GitHub 조직의 **소유자**여야 합니다. 자체 조직이 없는 경우 [무료로 개인 조직을 만들 수 있습니다](https://docs.github.com/organizations/collaborating-with-groups-in-organizations/creating-a-new-organization-from-scratch).

1. 먼저 기존 토큰을 해제하고 마이그레이션 및 확장 설치에 필요한 범위로 GitHub CLI를 인증합니다:

   ```bash
   unset GITHUB_TOKEN
   gh auth login --scopes "repo,admin:org,workflow"
   ```

1. 대화형 프롬프트를 따라 인증합니다 (Git 작업에는 HTTPS를 선택하세요).
1. `gh auth status`를 실행하여 인증을 확인합니다.

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- GitHub 조직에서 관리자 권한이 있는지 확인하세요
- 조직이 SAML SSO를 사용하는 경우 생성 후 SSO를 위해 토큰을 승인하세요
- 토큰을 안전하게 보관하고 공개적으로 공유하지 마세요
- 마이그레이션에는 클래식 Personal Access Token만 사용할 수 있으며, 세분화된 토큰은 사용할 수 없습니다
- `gh auth login`이 실패하면 수동 토큰 생성 방법을 시도하세요

</details>

### ⌨️ 활동: ado2gh 확장 다운로드

1. 다음 명령을 실행하여 ado2gh 확장을 설치합니다:

   ```bash
   gh extension install github/gh-ado2gh
   ```

1. 확장이 작동하는지 다음 명령을 실행하여 테스트합니다:

   ```bash
   gh ado2gh --help
   ```

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- GitHub CLI 버전 2.4.0 이상이 설치되어 있는지 확인하세요
- 권한/SAML 오류가 발생하면 이전 활동에서 적절한 범위로 GitHub CLI에 로그인했는지 `gh auth status`로 확인하세요

</details>

### ⌨️ 활동: GitHub Migrator 역할 설정

1. `GH_PAT` 환경 변수를 설정합니다

   ```bash
   export GH_PAT=$(gh auth token)
   ```

1. 다음 명령을 실행하여 migrator 역할을 부여합니다:

   `YOUR_ORG_NAME`을 저장소를 마이그레이션할 GitHub 조직 이름으로 교체하세요.

   ```bash
   gh ado2gh grant-migrator-role --actor {{ login }} --actor-type USER --github-org YOUR_ORG_NAME
   ```



1. 명령 출력을 확인하여 역할이 성공적으로 부여되었는지 확인합니다. 다음과 같은 메시지가 표시되어야 합니다:

   ```bash
   [yyyy-MM-dd HH:mm:ss] [INFO] Migrator role successfully set for the USER "{{ login }}"
   ```

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- migrator 역할을 부여하려면 조직 소유자 권한이 필요합니다
- migrator 역할은 조직의 모든 저장소를 가져오기/내보내기할 수 있게 합니다
- 나중에 `revoke-migrator-role` 명령을 사용하여 migrator 역할을 취소할 수 있습니다

</details>

### ⌨️ Activity: Update Migration Configuration

Now let's prepare the migration configuration so we can generate a ready-to-use migration command for you in the next step.

1. Open the `ado/config.yml` file in this repository.

1. Add the following two lines to the configuration file:

   ```yaml
   github_org: "GITHUB_ORG_NAME_PLACEHOLDER"
   target_github_repo_name: "migrated-repo"
   ```

   1. Replace `GITHUB_ORG_NAME_PLACEHOLDER` with the name of your GitHub organization (the same one you used in the previous activity).

   1. You can customize `target_github_repo_name` to whatever you'd like to call the migrated repository.

1. Commit and push your changes to the configuration file. Mona will provide you with the next step!

> [!NOTE]
> We only use these configuration values to prepare the exact migration command you'll need in the next step.

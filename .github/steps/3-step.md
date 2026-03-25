## 3단계: 저장소 마이그레이션

마이그레이션 도구와 권한을 설정했으므로, 이제 Azure DevOps에서 GitHub으로 첫 번째 저장소를 마이그레이션할 차례입니다!

구성에 따라 다음을 마이그레이션하게 됩니다:

- **Azure DevOps**: `{{ ado_url }}/{{ ado_project_name }}/_git/{{ ado_repository_name }}`
- **GitHub으로**: `https://github.com/{{ github_org }}/{{ target_github_repo_name }}`

### 마이그레이션되는 데이터

GitHub Enterprise Importer는 Azure DevOps에서 GitHub Enterprise Cloud로 다음 저장소 데이터의 마이그레이션을 지원합니다 ([GitHub Docs](https://docs.github.com/migrations/using-github-enterprise-importer/migrating-from-azure-devops-to-github-enterprise-cloud/about-migrations-from-azure-devops-to-github-enterprise-cloud#data-that-is-migrated) 참조):

- **Git 소스** (커밋 히스토리 포함)
- **Pull Request**
- **Pull Request의 사용자 히스토리**
- **Pull Request의 작업 항목 링크**
- **Pull Request의 첨부 파일**
- **저장소의 브랜치 정책** (사용자 범위 브랜치 정책 및 교차 저장소 브랜치 정책은 포함되지 않음)

### ⌨️ 활동: Azure DevOps 저장소를 GitHub으로 마이그레이션하기

이제 실제 마이그레이션을 수행할 차례입니다! `ado2gh` 확장을 사용하여 모든 Git 히스토리, Pull Request 및 기타 메타데이터를 보존하면서 Azure DevOps 저장소를 마이그레이션합니다.

1. 이전 단계에서 인증한 토큰을 사용하여 GitHub Personal Access Token을 환경 변수로 설정합니다.

   ```bash
   export GH_PAT=$(gh auth token)
   ```

1. Azure DevOps Personal Access Token을 환경 변수로 설정합니다:

   ```bash
   export ADO_PAT="your_ado_token_here"
   ```

{% if "dev.azure.com" in ado_url %}

1. 구성된 값으로 `ado2gh` 확장을 사용하여 마이그레이션 명령을 실행합니다:

   ```bash
   gh ado2gh migrate-repo \
     --ado-org {{ ado_url | replace("https://dev.azure.com/", "") }} \
     --ado-team-project {{ ado_project_name }} \
     --ado-repo {{ ado_repository_name }} \
     --github-org {{ github_org }} \
     --github-repo {{ target_github_repo_name }}
   ```

{% else %}

1. 구성된 값으로 `ado2gh` 확장을 사용하여 마이그레이션 명령을 실행합니다:

   `ADO_ORG_NAME`과 `ADO_SERVER_URL`을 실제 값으로 교체하세요.

   ```bash
   gh ado2gh migrate-repo \
     --ado-server-url ADO_SERVER_URL \
     --ado-org ADO_ORG_NAME \
     --ado-team-project {{ ado_project_name }} \
     --ado-repo {{ ado_repository_name }} \
     --github-org {{ github_org }} \
     --github-repo {{ target_github_repo_name }}
   ```

{% endif %}

1. 터미널 출력에서 마이그레이션 진행 상황을 모니터링합니다. 몇 분 정도 걸릴 수 있습니다.

1. 마이그레이션이 완료되면 다음을 확인하여 마이그레이션된 저장소와 데이터를 검증합니다:

   | 구성 요소                   | 링크                                                                                |
   | --------------------------- | ----------------------------------------------------------------------------------- |
   | **저장소**                   | https://github.com/{{ github_org }}/{{ target_github_repo_name }}                   |
   | **브랜치**                   | https://github.com/{{ github_org }}/{{ target_github_repo_name }}/branches          |
   | **Pull Request**             | https://github.com/{{ github_org }}/{{ target_github_repo_name }}/pulls             |
   | **커밋 히스토리**            | https://github.com/{{ github_org }}/{{ target_github_repo_name }}/commits/main/     |
   | **브랜치 보호 규칙**        | https://github.com/{{ github_org }}/{{ target_github_repo_name }}/settings/branches |

   > 📝 **참고**: 브랜치 보호 규칙은 무료 GitHub 조직에서는 보이지 않을 수 있습니다.

1. 마이그레이션된 저장소에 자동으로 생성된 [마이그레이션 로그 이슈](https://github.com/{{ github_org }}/{{ target_github_repo_name }}/issues/2)에서 경고나 오류가 있는지 확인합니다.

1. 마이그레이션이 성공적으로 완료되면, 이 이슈에 댓글을 추가하여 실습을 완료하고 다음 단계를 학습합니다:

   ```md
   Hey @professortocat, I've successfully migrated my repository from Azure DevOps to GitHub!
   ```

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- ADO_PAT과 GH_PAT 환경 변수가 올바르게 설정되었는지 확인하세요
- GitHub 조직: `{{ github_org }}`에서 migrator 역할이 있는지 확인하세요
- 마이그레이션이 실패하면 오류 메시지와 마이그레이션 로그를 확인하세요
- `gh ado2gh abort-migration --migration-id MIGRATION-ID`를 사용하여 마이그레이션을 취소할 수 있습니다
- 저장소 이름은 대상 GitHub 조직: `{{ github_org }}`에서 고유해야 합니다

</details>

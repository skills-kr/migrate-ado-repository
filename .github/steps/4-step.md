## 4단계: GitHub과 Azure DevOps Boards 및 Pipelines 통합

🎉 **축하합니다!** Azure DevOps에서 GitHub으로 저장소를 성공적으로 마이그레이션했습니다!

이제 새로 마이그레이션된 GitHub 저장소를 Azure DevOps Boards 및 Pipelines와 통합하여 하이브리드 워크플로우를 만드는 방법을 알아봅시다. 이 접근 방식을 사용하면 두 플랫폼의 장점을 모두 활용할 수 있습니다 - GitHub의 고급 AI 기능과 Azure DevOps의 프로젝트 관리 및 CI/CD 기능을 함께 사용할 수 있습니다.

### 통합의 장점

GitHub과 Azure DevOps를 연결하면 다음과 같은 이점이 있습니다:

- **작업 항목 연결**: GitHub 커밋 및 Pull Request를 Azure DevOps 작업 항목에 연결
- **자동 빌드**: GitHub 저장소 변경으로 Azure Pipelines 트리거
- **크로스 플랫폼 가시성**: Azure DevOps Boards에서 GitHub 활동 직접 확인
- **통합 보고**: 두 플랫폼에서 개발 진행 상황 추적

### ⌨️ 활동: Azure Boards GitHub 앱 설치

먼저 Azure Boards GitHub 앱을 사용하여 GitHub 저장소와 Azure DevOps Boards 간의 통합을 설정합시다.

1. Azure Boards GitHub 앱을 설치합니다:
   - [Azure Boards GitHub 앱 페이지](https://github.com/marketplace/azure-boards)로 이동
   - Account에서 GitHub 조직 `{{ github_org }}`을 선택
   - **Install** 클릭
   - `All repositories` 또는 `Only select repositories`를 선택합니다. 후자를 선택하는 경우 `{{ github_org }}/{{ target_github_repo_name }}` GitHub 저장소를 지정해야 합니다.
   - **Install & Authorize** 클릭

> [!NOTE]
> Azure Boards 앱이 이미 설치되어 있는 경우 새로 마이그레이션된 저장소를 승인된 저장소 목록에 추가해야 합니다.
>
> `{{ github_org }}` GitHub 조직의 [GitHub Apps 조직 설정](https://github.com/organizations/{{ github_org }}/settings/installations)에서 설정하세요.

2. Azure DevOps로 리디렉션되어 연결을 완료합니다:
   - _(필요한 경우)_ 적절한 계정으로 인증
   - Azure DevOps 조직 선택
   - 프로젝트 선택: `{{ ado_project_name }}`
   - **Continue** 클릭

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- GitHub 저장소와 Azure DevOps 프로젝트 모두에서 관리자 권한이 있는지 확인하세요
- Azure Boards 앱이 표시되지 않으면 조직 설정에 올바르게 설치되었는지 확인하세요
- GitHub 저장소가 많은 경우 Azure Boards에 연결할 특정 저장소를 선택하라는 메시지가 표시될 수 있습니다.

</details>

### ⌨️ 활동: Azure Pipelines GitHub 통합 설정

이제 지속적 통합을 위해 GitHub 저장소와 Azure Pipelines를 통합합시다.

1. Azure Pipelines GitHub 앱을 설치합니다:
   - [Azure Pipelines GitHub 앱 페이지](https://github.com/marketplace/azure-pipelines)로 이동
   - Account에서 GitHub 조직 `{{ github_org }}`을 선택
   - **Install** 클릭
   - `All repositories` 또는 `Only select repositories`를 선택합니다. 후자를 선택하는 경우 `{{ github_org }}\{{ target_github_repo_name }}` GitHub 저장소를 지정해야 합니다.
   - **Install** 클릭

> [!NOTE]
> Azure Pipelines 앱이 이미 설치되어 있는 경우 새로 마이그레이션된 저장소를 승인된 저장소 목록에 추가해야 합니다.
>
> `{{ github_org }}` GitHub 조직의 [GitHub Apps 조직 설정](https://github.com/organizations/{{ github_org }}/settings/installations)에서 설정하세요.

2. Azure DevOps로 리디렉션되어 연결을 완료합니다:
   - _(필요한 경우)_ 적절한 계정으로 인증
   - Azure DevOps 조직 선택
   - 프로젝트 선택: `{{ ado_project_name }}`
   - **Continue** 클릭
   - 저장소 선택: `{{ github_org }}/{{ target_github_repo_name }}`
   - **Run** 클릭

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- GitHub 저장소와 Azure DevOps 프로젝트 모두에서 관리자 권한이 있는지 확인하세요
- Azure Pipelines 앱이 표시되지 않으면 조직 설정에 올바르게 설치되었는지 확인하세요
- 무료 Azure DevOps 조직을 사용하는 경우 빌드에 사용할 충분한 병렬 작업이 있는지 확인하세요. `No hosted parallelism`으로 빌드가 실패하면 나머지 실습은 계속 진행할 수 있습니다.

</details>

### ⌨️ 활동: 통합 기능 살펴보기

Azure DevOps Pipelines와 Azure Boards가 모두 GitHub과 통합되었으니, 전체 워크플로우를 시연하고 통합이 어떻게 작동하는지 살펴봅시다.

#### 🌿 작업 항목에서 브랜치 생성하기

1. Azure DevOps의 작업 항목으로 이동합니다: [{{ ado_url }}/{{ ado_project_name }}/_workitems]({{ ado_url }}/{{ ado_project_name }}/\_workitems)
1. 새 작업 항목을 생성하고 생성된 작업 항목 ID를 메모합니다
1. 페이지 오른쪽의 **Development** 섹션에서 **Create a branch** 링크를 클릭합니다.
   > ❕ **중요:** Azure Repos 링크가 아닌 GitHub 링크를 선택해야 합니다.
   1. 브랜치에 정보를 담은 이름을 지정합니다. 예: `feature/ado-<workitem-id>`
   1. 드롭다운에서 GitHub 저장소를 선택합니다: `{{ github_org }}/{{ target_github_repo_name }}`
   1. 기본 브랜치를 선택합니다: `main`
   1. **Create** 클릭
1. GitHub 저장소에 새 브랜치가 생성됩니다. 작업 항목의 링크에서 직접 이동할 수 있습니다.

   <details>
   <summary>📸 스크린샷 보기</summary><br/>

   <img width="300" alt="Azure DevOps 작업 항목에서 GitHub에 생성된 브랜치" src="https://raw.githubusercontent.com/skills-kr/migrate-ado-repository/main/.github/images/create-branch-workitem.png" />

   </details>

#### 📝 브랜치에 커밋하기

1. 생성한 브랜치에 간단한 변경을 합니다. 예를 들어 README 파일을 업데이트합니다. GitHub UI에서 연필 아이콘을 클릭하여 파일을 편집할 수 있습니다.
1. 커밋 메시지에 `AB#<workitem-id>`를 포함하여 커밋을 작업 항목에 자동으로 연결합니다.

   ```txt
   Update README with integration notes AB#<workitem-id>
   ```

   `fixes` 키워드를 포함하면 커밋이 `main` 브랜치에 머지될 때 작업 항목이 `Done`으로 표시됩니다.

   ```txt
   Update README with integration notes - fixes AB#<workitem-id>
   ```

1. Azure DevOps 작업 항목으로 돌아가면 Development 섹션에 커밋이 연결된 것을 볼 수 있습니다.

   <details>
   <summary>📸 스크린샷 보기</summary><br/>

   <img width="300" alt="Development 섹션에서 Azure DevOps 작업 항목에 연결된 커밋" src="https://raw.githubusercontent.com/skills-kr/migrate-ado-repository/main/.github/images/commit-linked-workitem.png" />

   </details>

> [!TIP]
> ADO 작업 항목 내에서 Development 섹션의 `Add Link`를 선택하고 GitHub 커밋을 선택하여 사후에 수동으로 커밋을 작업 항목에 연결할 수도 있습니다.

#### 🔄 Pull Request 생성하기

1. GitHub 저장소 내에서 **Pull requests** 탭을 클릭하고 **Compare & pull request** 버튼을 클릭합니다.

1. Pull Request 설명에 Azure DevOps 작업 항목 참조 `AB#<workitem-id>`를 포함하여 PR을 작업 항목에 자동으로 연결합니다. `Fixes` 키워드를 접두사로 사용하면 PR이 머지될 때 작업 항목이 `Done`으로 표시됩니다.

   ```txt
   This PR updates the README with integration notes

   Fixes AB#<workitem-id>
   ```

1. **Create pull request**를 클릭하고 설명의 `AB#<workitem-id>` 참조가 자동으로 하이퍼링크로 변환되는 것을 확인합니다.
1. Azure DevOps 작업 항목으로 돌아가면 Development 섹션에 Pull Request가 연결된 것을 볼 수 있습니다.

   <details>
   <summary>📸 스크린샷 보기</summary><br/>

   <img width="300" alt="Development 섹션에서 Azure DevOps 작업 항목에 연결된 Pull Request" src="https://raw.githubusercontent.com/skills-kr/migrate-ado-repository/main/.github/images/pull-request-linked-workitem.png" />

   </details>

1. PR에서 Azure Pipelines 빌드가 자동으로 트리거되는 것을 확인합니다. GitHub PR에서 직접 빌드 상태를 보거나 빌드를 클릭하여 Azure Pipelines 실행으로 이동할 수 있습니다.

   <details>
   <summary>📸 스크린샷 보기</summary><br/>

   <img width="680" height="302" alt="GitHub Pull Request에 표시된 Azure Pipelines 빌드 상태" src="https://raw.githubusercontent.com/skills-kr/migrate-ado-repository/main/.github/images/azure-pipelines-build-status.png" />

   </details>

1. 빌드가 완료되면 Pull Request를 머지합니다.

   > 🪧 **참고:** PR은 최소 한 명의 리뷰어의 승인이 필요하지만 저장소 관리자로서 이 기능을 우회할 수 있습니다.

1. PR이 머지된 후 Azure DevOps 작업 항목으로 돌아가서 작업 항목이 `Done`으로 표시된 것을 확인합니다.


<details>
<summary>문제가 있나요? 🤷</summary><br/>

- 작업 항목이 `Done`으로 표시되려면 다음 중 하나에서 `fixes AB#<work-item>` 구문을 사용해야 합니다 ([문서](https://learn.microsoft.com/azure/devops/boards/github/link-to-from-github?view=azure-devops#use-ab-to-link-from-github-to-azure-boards-work-items) 참조)
  - `main` 브랜치에 푸시된 커밋 메시지
  - `main` 브랜치에 머지된 PR 설명

</details>


#### ✅ 실습 완료

통합이 성공적으로 테스트되었으면, 이 이슈에 댓글을 추가하여 실습을 완료하고 검토를 받으세요!

   ```md
   Hey @professortocat, I've successfully integrated GitHub and Azure DevOps!
   ```

### ⌨️ (_선택 사항_) 활동: 리소스 정리

실습을 완료한 후 이 실습 중에 생성된 리소스를 정리하고 싶을 수 있습니다. 이 단계는 선택 사항이지만 환경을 깔끔하게 유지하기 위해 권장됩니다.

<details>
<summary>🧹 정리 단계 보기</summary>

1. **Azure DevOps 프로젝트 정리**:

   ```bash
   cd ado/project
   terraform apply -destroy -var="ado_token=$ADO_PAT"
   ```

   `yes`를 입력하여 확인해야 합니다.

1. **마이그레이션된 GitHub 저장소 삭제**:

   - GitHub에서 마이그레이션된 저장소로 이동: https://github.com/{{ github_org }}/{{ target_github_repo_name }}
   - 저장소 `Settings` 탭으로 이동
   - `Danger Zone`까지 스크롤하여 `Delete this repository` 클릭
   - 프롬프트를 따라 삭제 확인

1. **GitHub migrator 역할 취소**:

   ```bash
   gh ado2gh revoke-migrator-role --actor {{ login }} --actor-type USER --github-org {{ github_org }}
   ```

1. **Azure DevOps Personal Access Token 삭제**:

   - Azure DevOps 조직으로 이동
   - 이 실습을 위해 생성한 토큰을 찾아 삭제

</details>

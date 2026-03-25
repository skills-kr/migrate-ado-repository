# Azure DevOps 저장소 마이그레이션

ado2gh CLI 도구를 사용하여 Azure DevOps에서 GitHub으로 저장소를 마이그레이션하는 방법을 학습합니다.

## 환영합니다

- **대상**: Azure DevOps에서 GitHub으로 마이그레이션하려는 DevOps 엔지니어, 개발자, IT 팀
- **학습 내용**: 마이그레이션 도구 설정, 권한 구성, GitHub의 공식 마이그레이션 도구를 사용한 저장소 마이그레이션 방법
- **만들게 될 것**: 모의 저장소 설정과 ado2gh CLI 확장을 사용한 완전한 Azure DevOps 저장소 마이그레이션 워크플로우
- **사전 요구 사항**:

  - Git과 버전 관리에 대한 기본 지식
  - Azure DevOps 구독 (무료 티어 충분)
  - GitHub 조직 소유자 접근 권한 (무료 티어 충분)
  - 커맨드라인 도구에 대한 친숙함

- **소요 시간**: 이 실습은 완료까지 60분 미만 소요됩니다.

이 실습에서 다음을 수행합니다:

1. 모의 Azure DevOps 프로젝트 설정.
1. GitHub 마이그레이션 도구 및 권한 구성
1. Azure DevOps 저장소를 GitHub으로 마이그레이션
1. GitHub 저장소와 Azure DevOps Boards 및 Pipelines 통합

### 이 실습을 시작하는 방법

실습을 계정에 복사한 후, 좋아하는 Octocat(Mona)에게 **약 20초**를 주고 첫 번째 레슨을 준비시킨 다음, **페이지를 새로고침**하세요.

<!--  Exercise template for Azure DevOps repository migration -->

[![](https://img.shields.io/badge/실습%20복사-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/new?template_owner=skills-kr&template_name=migrate-ado-repository&owner=%40me&name=skills-migrate-ado-repository&description=Exercise:+Migrate+Azure+DevOps+Repository+to+GitHub&visibility=public)

<details>
<summary>문제가 있나요? 🤷</summary><br/>

실습을 복사할 때 다음 설정을 권장합니다:

- 소유자는 개인 계정 또는 저장소를 호스팅할 조직을 선택하세요.

- 공개 저장소를 만드는 것을 권장합니다. 비공개 저장소는 Actions 사용 시간을 소모합니다.

20초 후에도 실습이 준비되지 않으면 [Actions](../../actions) 탭을 확인하세요.

- 작업이 실행 중인지 확인하세요. 때로는 좀 더 시간이 걸릴 수 있습니다.

- 실패한 작업이 표시되면 이슈를 제출해 주세요. 버그를 발견하셨네요! 🐛

</details>

> **참고**: 이 실습은 [skills/migrate-ado-repository](https://github.com/skills/migrate-ado-repository)를 기반으로 한글화하고, [🏆 GitHub Skills Workshop Dashboard](https://github-skills.studydev.com)와 연계되어 있습니다.

---

&copy; 2025 GitHub &bull; [행동 강령](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT 라이선스](https://gh.io/mit)

### Setting
- 프로젝트 **fork** 후 작업
- fork한 프로젝트에서 작업 후 remote에 PR

---

### Branch
- main 브랜치는 배포 전용
- develop에서 버전 브랜치를 딴 후 작업 (ex. v.1.0.0)
- 신규 피쳐/스펙은 버전 브랜치에서 feature 브랜치 딴 후 작업 (ex. v.1.0.0 -> feature/스펙 이름)
- 해당 버전 피쳐/스펙 개발이 완료 되면 버전 브랜치는 develop 브랜치로 merge (버전 브랜치 삭제하지 않음)
- develop 브랜치를 기준으로 qa 브랜치 딴 후 qa 진행 (ex. qa.1.0.0)
- qa가 완료 되면 qa 브랜치는 develop 브랜치로 merge
- develop에서 버전 태그 딴 후 main으로 merge
<img width="440" alt="image" src="https://user-images.githubusercontent.com/30456206/133918465-1a2e33da-8598-4e27-aa2b-1ef30d4f2d33.png">
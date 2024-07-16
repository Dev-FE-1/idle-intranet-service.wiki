# git

## **커밋 컨벤션**

[[angular/CONTRIBUTING.md at main · angular/angular](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format)](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format)

- **build**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
- **ci**: Changes to our CI configuration files and scripts (examples: CircleCi, SauceLabs)
- **docs**: Documentation only changes
- **feat**: A new feature
- **fix**: A bug fix
- **perf**: A code change that improves performance
- **refactor**: A code change that neither fixes a bug nor adds a feature
- **test**: Adding missing tests or correcting existing tests
- 설명은 한글로
    - 마침표(.) 붙이지 않기

![스크린샷 2024-06-17 오후 6.33.32.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/84c6b9a5-e81d-48f1-9d7d-546a1a748b8a/d96d0da9-d654-44b8-b366-4ad35448c3a2/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-06-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_6.33.32.png)

## **브랜치 생성방법**

- 이슈를 생성한 후, '크리에이티브 브랜치' 버튼을 사용하여 각자의 브랜치를 만듭니다.
    - https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-a-branch-for-an-issue)
- 각자의 브랜치에서 작업을 완료한 후 pr요청을 합니다.
- dev 브랜치로 푸시합니다.

## **깃 플로우**

main - dev -  feature

## **pr규칙**

1. 한 명이 Pull Request (PR)를 올리면 세 명이 모두 승인해야 합병(merge)이 가능합니다.
2. `dev` 브랜치로의 합병은 필수입니다. (이 부분은 확인해 보세요.)
3. PR 템플릿을 사용합니다. 이미지를 포함하고 싶은 경우에만 올릴 수 있습니다.
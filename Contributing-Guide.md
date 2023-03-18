# Danverse Culture

## 존중, 배려, 협력을 기반으로 한 소통

Danverse의 프론트엔드 팀은 `존중, 배려, 협력`을 토대로 소통하려고 노력합니다. 

- 누군가의 의견을 흘려보내지 않고 경청 및 공감 하며 서로를 존중하려 합니다.
- 일을 할 땐 서로의 개인 사정을 이해하며 부득이한 일이 발생 할 경우 일의 우선 순위를 미루거나, 일정을 조정 함으로써 일이 우선이 아닌 사람을 우선시 합니다.
- 누군가 할 수 없는 일에 대해 적극적으로 나설 줄 알며, 도움이 필요할 경우 피드백을 제공하거나 직접 할 줄 아는 팀원으로써 움직입니다.

## 애자일을 기반으로 하는 프로젝트 방식

# Convention

## Code Convention

### 변수명

- 변수명은 기본적으로 `camelCase`를 사용한다.
- boolean 형을 갖는 변수는 앞에 `is`를 붙인다.
- css는 기본적으로 `kebab-case`를 사용한다.
- 인터페이스 이름은 props type은 `~props`로 그 이외엔 `~Interface`로 통일한다.

### 함수명

- 함수명은 기본적으로 `camelCase`를 사용한다.
- 가능한 동사를 사용한다.
- 함수명을 축약하지 않는다.

### 스타일

- `Storybook`을 통해 컴포넌트 문서화를 진행한다.

### 이벤트 핸들러 네이밍
- 함수이름은 `handle~`로 통일한다.

## Git Convention

### Issue Conventions

- Issue 내용은 Todo-List 형식으로 작성한다.
- Issue 단위는 기능 단위로 작성한다.
- Issue 명
    - feat/Issue 명
    - fix/Issue 명

### Commit Message Conventions

- 커밋 시 아래 규칙을 참고해 메세지를 작성하자, 영어로 작성할 필요는 없다.
- issue-number는 Github의 issue를 발급하고, 생성된 번호를 사용한다.

prefix | 설명
-- | --
✨ feat | 새로운 기능을 추가할  경우
🐛 fix | 버그를 고친 경우
💄 design | CSS 등 사용자 UI 디자인 변경
🚑 hotfix | 급하게 치명적인 버그를 고쳐야 하는 경우
🎨 style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
♻️ refactor | 프로덕션 코드 리팩터링
💡 comment | 필요한 주석 추가 및 변경
📝 docs | 문서를 수정한 경우
✅ test | 테스트 추가, 테스트 리팩터링 (프로덕션 코드 변경 X)
🔧 env | 프로젝트 환경 설정
🤡 mock | msw 관련
🎉 init | 프로젝트 첫 설정
🚚 rename | 파일 혹은 폴더 명을 수정했거나 옮기는 작업만인 경우
🔥 remove | 파일을 삭제하는 작업만 수행한 경우
📦 chore | 빌드 태스트 업데이트, 패키지 매니저 설정 (프로덕션 코드 변경 X)

- 전체적으로 느낌표가 들어간 부분은 느낌표를 제외하고, 모두 대문자로 통일한다.
- husky를 사용 한다.

### Github branching

- `develop` : 배포 (버전)
- `feature/{issue-number}` : 기능 구현 branch
- `fix/{issue-number}` : 버그 수정 branch
- feature -> (배포) main

### PR Title Conventions
- `prefix : PR 내용 #issue-number`

### PR Conventions
- PR 후 리뷰어에게 PR 검토를 요청한다.
- approve 후 develop에는 `squash and merge`, main에는 `rebase and merge`를 진행한다.

## Prettier & ESLint

### prettier.json
```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "useTabs": false,
  "printWidth": 80,
  "bracketSpacing": true,
  "endOfLine": "lf"
}
```

### eslint.json
```json
{
  "env": {
    "browser": true,
    "commonjs": true
  },
  "extends": [
    "react-app",
    // "react-app/jest",
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:prettier/recommended",
    "plugin:react/jsx-runtime",
    "prettier"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true
    },
    "ecmaVersion": 2018,
    "sourceType": "module"
  },
  "plugins": ["react", "@typescript-eslint"],
  "rules": {
		"curly": "error",
		"no-shadow": [
      "warn",
      {
        "ignoreOnInitialization": true
      }
    ],
    "react/jsx-uses-react": "off",
    "react/react-in-jsx-scope": "off",
    "react/prop-types": "off",
    "prettier/prettier": [
      "error",
      {
        "endOfLine": "auto"
      }
    ]
  },
  "overrides": [
    {
      "files": [
        "**/*.stories.*"
      ],
      "rules": {
        "import/no-anonymous-default-export": "off"
      }
    }
  ]
}
```

# Template

## PR Template

```markdown
# 요약

# 사진 (구현 캡처))

# 작업 내용

- []
- []

# 기타 (논의하고 싶은 부분)

# 타 직군 전달 사항

## 백엔드 전달 사항

## 디자이너 전달 사항

close #이슈번호
```

## Issue Template

```markdown
# 개요

# 작업 내용

- []
- []

# 기타
```
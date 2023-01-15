## 컨벤션 규칙

## 🤗 Naming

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

## 🙄 Issue Conventions

- Issue 내용은 Todo-List 형식으로 작성한다.
- Issue 단위는 기능 단위로 작성한다.
- Issue 명
    - feat/Issue 명
    - fix/Issue 명

## 👊 Commit Message Conventions

- 커밋 시 아래 규칙을 참고해 메세지를 작성하자, 영어로 작성할 필요는 없다.
- issue-number는 Github의 issue를 발급하고, 생성된 번호를 사용한다.

<div align="center">
 <img width="500" alt="image" src="https://user-images.githubusercontent.com/87177577/212558474-1449922e-efce-4a62-ae74-678d9ac946cd.png">
</div>

- env : 프로젝트 초기 설정
- 전체적으로 느낌표가 들어간 부분은 느낌표를 제외하고, 모두 대문자로 통일한다.
- husky를 사용 한다.

## 😾 Github branching

- `develop` : 배포 (버전)
- `feature/{issue-number}` : 기능 구현 branch
- `fix/{issue-number}` : 버그 수정 branch
- feature -> (배포) main

## 👊 PR Title Conventions
- `feature/{issue-number} {desc}`

## 👶 Code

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
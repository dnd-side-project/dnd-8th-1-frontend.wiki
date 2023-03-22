# 🛠️ ENV

## .env.development
```
NEXT_PUBLIC_API_END_POINT=https://danverse.o-r.kr/
NEXT_PUBLIC_GOOGLE_CLIENT_ID=660329626176-s20348mpdpcu5gojab3g4jl92lphm7n3.apps.googleusercontent.com
NEXT_PUBLIC_GOOGLE_REDIRECT_URI=https://localhost:3001/oauth/callback
NEXT_PUBLIC_GOOGLE_CLIENT_SECREET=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
```


# 💻 localhost.pem, localhost-key.pem Download

## Mac

1. 터미널에서 `mkcert` or `nss` 설치
```bash
brew install mkcert
brew install nss // Firefox 사용할 경우
```

2. 터미널에서 다음 명령 실행
```bash
mkcert -install
```

3. mkcert에서 서명한 사이트에 대한 인증서를 생성
```bash
mkcert localhost
```

## Window

1. chocolatey 설치 후 다음 명령어 입력
[설치 링크](https://chocolatey.org/install)
```bash
choco install mkcert
```

2. mkcert 설치 명령어 입력
```bash
mkcert -install
```

3. localhost에 대한 key, cert를 현재 경로에 생성
```bash
mkcert localhost
```

# 🙆‍♀️ Getting Started

- node version - `16.18.1`
- platform - mac, window 등

<br/>

1. 레포지토리 클론
```
git clone https://github.com/dnd-side-project/dnd-8th-1-frontend.git
```
<br/>

2. yarn 버전 확인 후 yarn `1.x` 버전일 경우 적용

```
yarn set version berry
```

<br/>

3. vs code extension ZipFS 설치

<img width="460" alt="image" src="https://user-images.githubusercontent.com/87177577/224735266-6ebae878-2d3b-4a6c-b3b7-f035093966a2.png"/>
<br/>
<br/>

4. vs code allow 설정
<img width="460" alt="image" src="https://user-images.githubusercontent.com/87177577/224741823-ec3ca481-8e2a-46f2-8756-a61057c21d4e.png">

- 다음과 같은 박스가 로드 된다면 allow 클릭

<br/>

5. yarn berry unplug file 설치

```
yarn unplug
```

<br/>

6. local 실행
```
yarn dev
```

<br/>

7. storybook 실행

```
yarn storybook
```

# 🚀 Deploy URL

[Danverse URL](https://danverse.vercel.app/)

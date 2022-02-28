# storybook-deployer 설정

https://github.com/storybookjs/storybook-deployer

`storybook-deployer`라이브러리를 설치해준다.

```bash
yarn add @storybook/storybook-deployer
```

package.json에 명령어를 추가해준다.

```json
  "scripts": {
    ...
    "deploy-storybook": " storybook-to-ghpages",
    ...
  },
```

# github action 설정

nodejs기반 github action을 생성해준다.

![스크린샷 2022-02-28 오후 10 45 46](https://user-images.githubusercontent.com/34911173/155993813-ddf06ee9-7744-421f-869e-7f67362d9978.png)

생성 후 다음과 같이 설정한다.

```yaml
name: Storybook Deploy

on:
  push:
    branches: develop
    # develop branch에 코드가 변경될 때 마다 실행한다.
jobs:
  build:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [16.13.0]

    steps:
      - uses: actions/checkout@v2
      - name: Checkout 🛎️
        uses: actions/setup-node@v2
        with:
          node-version: ${{ matrix.node-version }}
          cache: "npm"
      - name: Install and Build 🔧
        run: |
          npm install
          npm run deploy-storybook -- --ci
        env:
          GH_TOKEN: ${{ secrets.GH_TOKEN }}
          # github repository에 PAT를 secret에 등록해준다.
```

# github설정

## 보안 설정

먼저 github action에서 사용할 Personal access tokens(PAT)를 발급받는다.

github > settings > Personal access tokens > Generate new token

![스크린샷 2022-02-28 오후 10 51 12](https://user-images.githubusercontent.com/34911173/155994581-0ed97cad-f339-4615-9a8f-20a79b29ac66.png)

발급받은 토큰을 잘 저장해 둔다.

이후 repository에 가서 해당 토큰을 secret에 등록해준다.

repository > Settings > Security > Secrets > Actions > New repository secret

![스크린샷 2022-02-28 오후 11 10 46](https://user-images.githubusercontent.com/34911173/155997583-1940d7fa-c667-4d25-a24f-31b46428eab7.png)

name은 github action yaml에서 만들어준 `GH_TOKEN`으로 만든다.

value는 위에서 발급받아둔 PAT를 입력한다.

![스크린샷 2022-02-28 오후 11 12 40](https://user-images.githubusercontent.com/34911173/155997874-80a1a15d-a477-4aa3-8353-82c8db4c06e2.png)

## github page설정

setting에서 github page를 활성화 시켜준다.

repository > Settings > Code and automation > Pages

github action이 돌고나면 gh-pages라는 branch가 생기고, build된 storybook 파일들이 들어있다. 라이브러리에서 자동으로 Source부분을 해당 branch로 설정해주는것 같다.

최종적으로 source부분이 설정된 모습이다.

![스크린샷 2022-02-28 오후 11 18 06](https://user-images.githubusercontent.com/34911173/155998425-a18b8b85-fcbe-4772-a415-6bab4ee57c37.png)


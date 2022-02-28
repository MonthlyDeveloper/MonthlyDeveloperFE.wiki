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
          npm run deploy-storybook -- --branch=gh-pages --ci
        env:
          GH_TOKEN: ${{ secrets.GH_TOKEN }}
          # github repository에 PAT를 secret에 등록해준다.
```

# github설정

먼저 github action에서 사용할 Personal access tokens(PAT)를 발급받는다.

github > settings > Personal access tokens > Generate new token

![스크린샷 2022-02-28 오후 10 51 12](https://user-images.githubusercontent.com/34911173/155994581-0ed97cad-f339-4615-9a8f-20a79b29ac66.png)

발급받은 토큰을 잘 저장해 둔다.

이후 repository에 가서 해당 토큰을 secret에 등록해준다.
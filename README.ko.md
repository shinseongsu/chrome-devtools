# chrome-devtools

[English](./README.md) | 한국어 | [中文](./README.zh-CN.md) | [日本語](./README.ja.md)

웹페이지에 JS 하나 심어두면 Chrome DevTools로 원격 디버깅할 수 있게 만든 도구.

[devtools-frontend](https://github.com/ChromeDevTools/devtools-frontend)를 띄워두고, [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)을 JS로 구현해서 붙였다.
디버깅할 페이지와 DevTools가 각각 Node 서버에 WebSocket으로 붙고, 서버는 둘 사이 메시지를 그대로 넘겨준다.

![](./images/cdp.png)

## 되는 것

- Elements: 태그 보기, 속성 수정, 스타일 보기, 노드 하이라이트
- Console: JS 실행, 에러 스택
- Sources: 소스 보기
- Network: XHR/Fetch, JS/CSS/HTML, 이미지 요청
- Application: Local Storage, Session Storage, Cookies
- 화면 미리보기

## npm으로 SDK 설치

디버깅할 페이지에 넣는 SDK는 npm으로도 받을 수 있다. [@evan-lab/devtools-sdk](https://www.npmjs.com/package/@evan-lab/devtools-sdk)

```sh
npm install @evan-lab/devtools-sdk
```

```js
import { Devtools } from '@evan-lab/devtools-sdk';

new Devtools({
  host: 'http://localhost:8080', // 디버그 서버 주소
});
```

직접 빌드해서 쓰려면 아래 배포 항목의 `sdk.js`를 쓰면 된다.

## 로컬 실행

```sh
npm install

# 터미널 1
npm run serve

# 터미널 2
npm run client
```

- 테스트 페이지: http://localhost:8080/remote/debug/example/index.html
- 디버깅 화면: http://localhost:8899/page/index.html

## 배포

`.env`에 포트랑 도메인 넣고

```sh
DEBUG_PORT=8080
DEBUG_HOST='http://localhost:8080'
```

빌드 후 서버 실행.

```sh
npm run build
npm run start
```

`dist` 구조

```
├── page    # 디버깅 화면
│   ├── index.css
│   ├── index.html
│   ├── index.js
├── sdk.js  # 디버깅할 페이지에 넣는 스크립트
```

디버깅할 페이지에 `sdk.js`(또는 npm SDK)를 넣고 `{DEBUG_HOST}/remote/debug/index.html`로 들어가면 연결된 페이지 목록이 보인다.

## 참고

- 다른 도메인의 CSS는 브라우저가 CSSRules를 못 읽게 막는다. `<link>`에 `crossorigin="anonymous"` 붙여야 스타일이 보인다.
- JS 에러 상세도 마찬가지로 `<script>`에 `crossorigin="anonymous"` 필요.

## License

[MIT](./LICENSE)

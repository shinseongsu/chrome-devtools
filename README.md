# chrome-devtools

English | [한국어](./README.ko.md) | [中文](./README.zh-CN.md) | [日本語](./README.ja.md)

Remote-debug any web page with Chrome DevTools by adding a single script to it.

It serves [devtools-frontend](https://github.com/ChromeDevTools/devtools-frontend) and implements the [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) in JavaScript.
The page being debugged and DevTools each connect to a Node server over WebSocket, and the server just relays messages between them.

![](./images/cdp.png)

## Features

- Elements: view tags, edit attributes, view styles, highlight nodes
- Console: run JS, error stacks
- Sources: view source
- Network: XHR/Fetch, JS/CSS/HTML, image requests
- Application: Local Storage, Session Storage, Cookies
- Screen preview

## Install the SDK from npm

The SDK that goes into the debugged page is also on npm: [@evan-lab/devtools-sdk](https://www.npmjs.com/package/@evan-lab/devtools-sdk)

```sh
npm install @evan-lab/devtools-sdk
```

```js
import { Devtools } from '@evan-lab/devtools-sdk';

new Devtools({
  host: 'http://localhost:8080', // debug server
});
```

If you'd rather build it yourself, use `sdk.js` from the Deploy section below.

## Run locally

```sh
npm install

# terminal 1
npm run serve

# terminal 2
npm run client
```

- Test page: http://localhost:8080/remote/debug/example/index.html
- Debug panel: http://localhost:8899/page/index.html

## Deploy

Set the port and domain in `.env`

```sh
DEBUG_PORT=8080
DEBUG_HOST='http://localhost:8080'
```

Build and start the server.

```sh
npm run build
npm run start
```

`dist` layout

```
├── page    # debug panel
│   ├── index.css
│   ├── index.html
│   ├── index.js
├── sdk.js  # script to load in the page being debugged
```

Load `sdk.js` (or the npm SDK) in the page you want to debug, then open `{DEBUG_HOST}/remote/debug/index.html` to see connected pages.

## Notes

- Browsers block reading CSSRules from other origins. Add `crossorigin="anonymous"` to `<link>` tags so their styles show up.
- Same for detailed JS errors: add `crossorigin="anonymous"` to `<script>` tags.

## License

[MIT](./LICENSE)

# chrome-devtools

[English](./README.md) | [한국어](./README.ko.md) | 中文 | [日本語](./README.ja.md)

在网页里加一段 JS，就能用 Chrome DevTools 远程调试这个页面。

基于 [devtools-frontend](https://github.com/ChromeDevTools/devtools-frontend)，用 JavaScript 实现了 [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)。
被调试的页面和 DevTools 分别通过 WebSocket 连到 Node 服务，服务只负责在两者之间转发消息。

![](./images/cdp.png)

## 功能

- Elements：查看标签、修改属性、查看样式、高亮节点
- Console：执行 JS、错误堆栈
- Sources：查看源码
- Network：XHR/Fetch、JS/CSS/HTML、图片请求
- Application：Local Storage、Session Storage、Cookies
- 页面实时预览

## 通过 npm 安装 SDK

放进被调试页面的 SDK 也发布在 npm 上：[@evan-lab/devtools-sdk](https://www.npmjs.com/package/@evan-lab/devtools-sdk)

```sh
npm install @evan-lab/devtools-sdk
```

```js
import { Devtools } from '@evan-lab/devtools-sdk';

new Devtools({
  host: 'http://localhost:8080', // 调试服务地址
});
```

想自己构建的话，用下面部署部分生成的 `sdk.js` 即可。

## 本地运行

```sh
npm install

# 终端 1
npm run serve

# 终端 2
npm run client
```

- 测试页面：http://localhost:8080/remote/debug/example/index.html
- 调试面板：http://localhost:8899/page/index.html

## 部署

在 `.env` 里配置端口和域名

```sh
DEBUG_PORT=8080
DEBUG_HOST='http://localhost:8080'
```

构建后启动服务。

```sh
npm run build
npm run start
```

`dist` 目录结构

```
├── page    # 调试面板
│   ├── index.css
│   ├── index.html
│   ├── index.js
├── sdk.js  # 放进被调试页面的脚本
```

在要调试的页面里加载 `sdk.js`（或 npm SDK），然后打开 `{DEBUG_HOST}/remote/debug/index.html`，就能看到已连接的页面。

## 注意

- 浏览器不允许读取其他域名下的 CSSRules。`<link>` 需要加上 `crossorigin="anonymous"` 才能看到样式。
- 想拿到完整的 JS 错误信息，`<script>` 也要加 `crossorigin="anonymous"`。

## License

[MIT](./LICENSE)

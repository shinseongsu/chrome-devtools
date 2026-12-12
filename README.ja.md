# chrome-devtools

[English](./README.md) | [한국어](./README.ko.md) | [中文](./README.zh-CN.md) | 日本語

Web ページにスクリプトを 1 つ入れるだけで、Chrome DevTools からリモートデバッグできるツールです。

[devtools-frontend](https://github.com/ChromeDevTools/devtools-frontend) を使い、[Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) を JavaScript で実装しています。
デバッグ対象のページと DevTools がそれぞれ WebSocket で Node サーバーに接続し、サーバーは両者の間でメッセージを中継するだけです。

![](./images/cdp.png)

## できること

- Elements：タグの表示、属性の編集、スタイルの表示、ノードのハイライト
- Console：JS の実行、エラースタック
- Sources：ソースの表示
- Network：XHR/Fetch、JS/CSS/HTML、画像リクエスト
- Application：Local Storage、Session Storage、Cookies
- 画面プレビュー

## npm で SDK をインストール

デバッグ対象のページに入れる SDK は npm でも配布しています：[@evan-lab/devtools-sdk](https://www.npmjs.com/package/@evan-lab/devtools-sdk)

```sh
npm install @evan-lab/devtools-sdk
```

```js
import { Devtools } from '@evan-lab/devtools-sdk';

new Devtools({
  host: 'http://localhost:8080', // デバッグサーバー
});
```

自分でビルドする場合は、下のデプロイで出力される `sdk.js` を使ってください。

## ローカルで動かす

```sh
npm install

# ターミナル 1
npm run serve

# ターミナル 2
npm run client
```

- テストページ：http://localhost:8080/remote/debug/example/index.html
- デバッグ画面：http://localhost:8899/page/index.html

## デプロイ

`.env` にポートとドメインを設定

```sh
DEBUG_PORT=8080
DEBUG_HOST='http://localhost:8080'
```

ビルドしてサーバーを起動します。

```sh
npm run build
npm run start
```

`dist` の構成

```
├── page    # デバッグ画面
│   ├── index.css
│   ├── index.html
│   ├── index.js
├── sdk.js  # デバッグ対象のページに入れるスクリプト
```

デバッグしたいページに `sdk.js`（または npm の SDK）を読み込み、`{DEBUG_HOST}/remote/debug/index.html` を開くと接続中のページ一覧が表示されます。

## 補足

- ブラウザは別オリジンの CSSRules を読めないようにしています。`<link>` に `crossorigin="anonymous"` を付けるとスタイルが表示されます。
- JS エラーの詳細も同様に、`<script>` に `crossorigin="anonymous"` が必要です。

## License

[MIT](./LICENSE)

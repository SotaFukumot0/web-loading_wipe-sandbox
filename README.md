# web-loading_wipe-sandbox

Vite、React、TypeScript、GSAP を使うアニメーションのサンドボックスです。

## セットアップ

```sh
mise install
mise exec -- npm ci
mise exec -- npm run dev
```

## 開発コマンド

| コマンド                          | 用途                   |
| --------------------------------- | ---------------------- |
| `mise exec -- npm run build`      | 型チェックと本番ビルド |
| `mise exec -- npm run lint`       | Oxlint による静的解析  |
| `mise exec -- npm run fmt`        | Oxfmt による整形       |
| `mise exec -- npm run fmt:check`  | フォーマットの確認     |
| `mise exec -- npm test`           | Vitest を一度実行      |
| `mise exec -- npm run test:watch` | Vitest の監視モード    |

初期状態にはテストファイルがありません。テストを追加すると `mise exec -- npm test` で実行できます。

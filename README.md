<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brainy-software-white.png">
    <img src="./assets/brainy-software.png" alt="Brainy Software" width="180">
  </picture>
</p>

<h1 align="center">fluxsocket-examples</h1>

<p align="center">
  締め切りのあった現場で動かし続けてきたコード。<br>
  FluxSocket のリファレンス実装集。
</p>

<p align="center">
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-blue.svg"></a>
  <a href="https://fluxsocket.com"><img alt="FluxSocket" src="https://img.shields.io/badge/Powered%20by-FluxSocket-f5576c.svg"></a>
</p>

---

## このリポジトリについて

[Brainy Software](https://brainy-software.co.jp) は20年間、SIer・受託開発の現場に向き合ってきたエンジニア一人の会社です。このリポジトリは、自社サービス [FluxSocket](https://fluxsocket.com)（Pusher 互換のリアルタイム通信基盤）を実際のプロジェクトへ導入する際に整備した実装例をまとめたものです。

AI を活用して整備スピードは上げていますが、コードの判断はすべて現場経験から来ています。

## 収録予定のサンプル

順次追加していきます。

| ディレクトリ | 内容 | 言語 / フレームワーク |
|-------------|------|---------------------|
| `auction-react-static/` | オークション（手動リロード版） | React + Express |
| `auction-react-polling/` | オークション（ポーリング版） | React + Express |
| `auction-react/` | オークション（FluxSocket WebSocket 版） | React + Express |
| `chat-laravel/` | リアルタイムチャット | Laravel |
| `livefeed-vue/` | ライブフィード | Vue |
| `notifications-nodejs/` | リアルタイム通知 | Node.js + Express |
| `taskboard-ruby/` | タスクボード（Presence + Client Events） | Ruby (Sinatra) |
| `voting-php/` | ライブ投票 | PHP |
| `dashboard-python/` | ダッシュボード | Python |
| `live-cursors-javascript/` | カーソル共有 | Vanilla JavaScript |

## 動作デモ

サンプルはすべて、ブラウザですぐに動作確認できるデモを公開しています。

- **デモトップ**: [https://demo.fluxsocket.com](https://demo.fluxsocket.com)
- オークション（FluxSocket WebSocket 版）: [auction-demo.fluxsocket.com](https://auction-demo.fluxsocket.com)
- オークション（ポーリング版）: [auction-polling-demo.fluxsocket.com](https://auction-polling-demo.fluxsocket.com)
- オークション（手動リロード版）: [auction-static-demo.fluxsocket.com](https://auction-static-demo.fluxsocket.com)

各サンプルディレクトリの README にも個別のデモURLを記載しています。

## サポート方針

これらのサンプルは実務で培ったノウハウを整理したものですが、個別の Issue 対応・バグ修正・機能追加は保証していません。FluxSocket 本体の破壊的変更が生じた場合はできる範囲で追従します。Issue を投げてもらうことは歓迎します。ただし返答の優先度を約束できないため、あらかじめご承知おきください。

本番導入を検討されている方は [FluxSocket 公式](https://fluxsocket.com) のサポートプランをご利用ください。

## ライセンス

[MIT](./LICENSE) — 自由にコピー・改変・商用利用していただけます。

## FluxSocket について

このサンプルが役に立ったなら、FluxSocket 本体は無料プランから始められます。本番環境への導入は [fluxsocket.com](https://fluxsocket.com) へ。

---

<p align="center">
  <a href="https://brainy-software.co.jp">Brainy Software</a> ・
  <a href="https://fluxsocket.com">FluxSocket</a>
</p>

# コントリビューター

## FloatSoda に関わる人へ

FloatSoda を一緒に育ててもらうための案内です。コントリビューター向けの docs は、関わり始めてから提案するまでの順に、6つのグループに分かれています。コードを書かなくても、ドキュメント、動作検証、提案、エージェント向けの skill という入口があります。どのグループから読んでもかまいません。迷ったら「1. はじめに」から読んでください。

## 1. はじめに

関わってよいのか、何ができるのかを知るグループです。FloatSoda が大事にしていることを読むと、方針に共感できるかを確かめられます。どんな貢献が助かるかを読むと、自分の得意なことの入口が見つかります。自分のツールで不具合を踏んだ人は、切り分けて報告するページへ進みます。

- [FloatSoda が大事にしていること](contributor-1-get-involved-values)
- [どんな貢献が助かるか](contributor-1-get-involved-ways-to-help)
- [不具合を切り分けて報告する](contributor-1-get-involved-report-bugs)

## 2. 理解する

全体の仕組みと、そう作った理由を知るグループです。手を動かして学ぶ入口と、読んで学ぶ入口があります。

- [描画が届くまで(4段、手を動かして学ぶ)](contributor-2-understand-tutorial-render-path)
- [1フレームが SteamVR に届くまで(読んで学ぶ)](contributor-2-understand-frame-to-steamvr)
- [決定の記録(ADR)の一覧](contributor-2-understand-adr-index)

層ごとの解説は [フレームワーク層](contributor-2-understand-framework-layer)(入力は [入力が届くまでを追う](contributor-2-understand-framework-input))、[描画層](contributor-2-understand-rendering-layer)、[エンジン層](contributor-2-understand-engine-layer)、[OVR 層](contributor-2-understand-ovr-layer)、[UI 層](contributor-2-understand-ui-layer) にあります。層ごとの実験は [フレームワーク層](contributor-2-understand-experiment-framework)、[描画層](contributor-2-understand-experiment-rendering)、[OVR 層](contributor-2-understand-experiment-ovr) にあります。

## 3. 準備する

手元でビルドとテストを動かし、規約の場所を知るグループです。足りない準備のページだけ開けば足ります。

- [開発環境を用意する](contributor-3-prepare-dev-environment)
- [テストの分け方](contributor-3-prepare-test-strategy)
- [エージェントと一緒に作業する](contributor-3-prepare-work-with-agents)
- [Issue・PR・マイルストーンの読み方](contributor-3-prepare-read-github)
- [コントリビューターの規約](contributor-3-prepare-conventions)

## 4. 書く

やりたい貢献が決まっている人が、規約に沿って形にするグループです。規約の正本は [CONTRIBUTING.md](https://github.com/sumx21t-3310/FloatSoda/blob/main/CONTRIBUTING.md) にあります。

- [Flutter から移植する](contributor-4-write-port-from-flutter)
- [skill を足す・直す](contributor-4-write-skills)

## 5. 出す

変更ができて、PR を出してレビューを通すグループです。

- [レビューの指摘を受けて直す](contributor-5-submit-address-review)
- [CI が落ちたとき](contributor-5-submit-ci-failures)

設計の変更を提案したい人は、次の「6. 提案する」へ進みます。

## 6. 提案する

新しい機能や設計の変更を提案し、決まったことを記録するグループです。提案が通る前なら「提案を書く」、通った後なら「ADR を書く」を開きます。

- [提案を書く](contributor-6-propose-write-proposal)
- [決定を ADR に書く](contributor-6-propose-write-adr)

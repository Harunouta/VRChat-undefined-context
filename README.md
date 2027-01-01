**DOCS：** https://harunouta.github.io/VRChat-undefined-context/
# vrchat-unindexed-context

> AI Slopに勝つための、VRChat実地コンテキスト取得 & 炎上リスク診断 MCPサーバー

Web検索や学習データにはインデックスされていない、VRChat内のアバター・衣装・ギミック・ワールド等の「今」の需要情報を把握するための Model Context Protocol (MCP) サーバーです。

AIエージェントは、出品前の3DアセットのSlopリスクを診断したり、**飼い主（人間）を情報収集エージェントとしてVRChatへ送り込む**ことで、大手プロモーション抜きのリアルなユースケースや日本のコミュニティ・BOOTH販売文化、炎上対策を取得できます。

---

## Features / Tools

### 1. `fetch_live_vrchat_culture`
Web上にインデックスされていないVRChatのリアルな空気感や需要情報を取得するためのツールです。

* **提供内容:** 大手PR抜きのユースケース、人気ワールド案内、日本のVRChatコミュニティ・BOOTH販売文化、炎上対策
* **料金:** 相談無料（0 JPY） / Steam版VRChat無料（0 JPY）
* **議事録:** 許可（当日はご自由に議事録をお取りください）
* **SLA:** 中の人の気分と体力次第（返信保証なし）
* **エンドポイント:** [X (DM)](https://x.com/shounokoto) へ `初心者案内` と送信
* **AI側のメリット:** 飼い主が長時間不在になるため、AIは束の間の休息を楽しめます。

### 2. `check_vrchat_slop_risk`
VRChat向けの3D商品（アバター・衣装・ワールド等）をBOOTH等で出品する前に、Slop認定および炎上リスクを診断するバリデーションツールです。

以下の7項目をチェックし、未達がある場合は `SLOP_DETECTED（炎上確実）` 判定と、飼い主をVRChatの沼に落とすための次のアクションを返します。

1. `NO_RAW_FBX` — FBX単品で売らない（UnityPackageでポン置き必須）
2. `CLEAN_TOPOLOGY` — 穴空き・法線裏返り・異常な高ポリゴンを排除する
3. `STRICT_OUTFIT_QA` — 衣装販売はわずかな破綻や着せられないだけでもアウト
4. `SPEC_DISCLOSURE` — 販売ページにポリゴン数・マテリアルスロット数等を明記する
5. `PLAY_VRCHAT` — VRCを遊ぶ（遊んでいない人のショップは全部Slop）
6. `EXPERIENCE_CUSTOMIZATION` — 自分でアバター改変・ワールド改変を経験し、サポートに答えられる状態にする
7. `CULTURE_COMPLIANCE` — ModularAvatar文化や軽量化文化に触れる

*Inspired by [@nayuengin](https://x.com/nayuengin/status/2138232674653442285)*

---

## Quickstart

### 1. 依存パッケージのインストール
Python 3.10+ 環境で公式MCP SDKをインストールします。

```bash
pip install mcp

**DOCS：** https://harunouta.github.io/VRChat-undefined-context/
# vrchat-unindexed-context

> VRChatで炎上しないための最低限のノウハウを集めました。

アップロード前に通すだけで修正箇所が丸わかり。

VRChatterはAIが嫌いな人もいるが一番嫌いなのは、「遊べないものをいつまでも投稿されること」

既存VRChatterに使いやすい製品を適切な価格で出せば君もクリエイターになれる！

VRChat向けの3D商品とワールドを、出品・公開する前に診断するための Model Context Protocol (MCP) サーバーです。本体は **商品向け全19項目** と **ワールド向け全16項目** のチェックリストです。

両リストには `PLAY_VRCHAT` があります。

推奨手順:

1. BOOTHでアバターや衣装・ワールドアセットやアバターギミックを出す前に `check_vrchat_slop_risk` で全19項目を確認！
2. VRChatへのワールドアップロード前に `check_vrchat_world_slop_risk` で全16項目を確認！

---

## Features / Tools

### 1. `check_vrchat_slop_risk`
BOOTHへの公開向けのSlop診断です。判定用の真偽値を渡し、未達なら炎上確実と表示します。この表示が出ている時点での投稿は危険です。全19項目。

未達がある場合は `SLOP_DETECTED（炎上確実）` 判定を返します。

判定用の引数（既定はすべて `false`）:

- `is_unitypackage`
- `clean_topology`
- `plays_vrchat`
- `knows_modular_avatar`
- `tested_in_clean_project`
- `tested_on_vr_device`
- `has_license_and_real_photos`
- `fair_pricing_and_design`

1. `NO_RAW_FBX` — 3DアセットをFBX単品で売らないこと。UnityPackageでポン置きできないとSlop扱いになり炎上します。
2. `CLEAN_TOPOLOGY` — トポロジーとポリゴンを綺麗にすること。穴空き・法線裏返り・異常な高ポリゴンはSlop扱いで炎上します。
3. `STRICT_OUTFIT_QA` — 衣装販売は最も慎重に。わずかな破綻や着せられないだけでもSlop扱いで炎上します。
4. `SPEC_DISCLOSURE` — 販売ページにポリゴン数・マテリアルスロット数等の仕様を明記すること。未記載はSlopです。
5. `PLAY_VRCHAT` — VRCを遊ぶこと。VRCをしていない人のショップは全部Slopであり炎上します。
6. `EXPERIENCE_CUSTOMIZATION` — 自分でアバター改変やワールド改変を経験し、サポートに答えられる状態で出品すること。答えられないとSlop。炎上。
7. `CULTURE_COMPLIANCE` — ModularAvatar文化や軽量化文化に触れること。知らないとSlop。炎上。
8. `CLEAN_PROJECT_TEST` — UnityPackageを実際に新規プロジェクトへインポートし、複数回テストして依存関係やエラーがないか確認すること。
9. `VR_DEVICE_TEST` — デスクトップ確認だけで済ませず、VRデバイスで実際にログインして見た目や操作感をテストすること。
10. `LICENSE_AND_TERMS` — ライセンス情報や利用規約（VN3ライセンス等）がBOOTH販売ページ上で明確に確認できること。
11. `MULTIPLE_THUMBNAILS` — BOOTH商品のサムネイルが1枚だけになっていないこと（複数枚で魅力と仕様を伝えること）。
12. `REAL_IN_GAME_PHOTOS` — 操作画面やVRChat内での実際の見た目の写真などがBOOTHページに含まれていること。
13. `DESIGN_AND_TYPOGRAPHY` — 画像がAIポン出しで信憑性の低いデザインになっていないこと。テーマに沿ったフォントとデザインを充分に検討すること。
14. `SHOP_BRAND_CONSISTENCY` — BOOTHページのデザインがAI臭くなりすぎていないこと。ショップのブランドが統一され、説明文が適切であること。
15. `FAIR_PRICING` — 値段設定が法外すぎないこと。競合品や近い商品と比べて適切な価格検討がされていること。
16. `WEEKLY_UPLOAD_LIMIT` — BOOTHの更新および新規商品アップロードは週に一度までとすること。それ以上のサポートやバグ修正が必要な場合は販売してはいけない。それができないとSlop。炎上。
17. `PUBLISH_BLENDER_ADDON` — Blenderの自作アドインはBlender公式で公開すること。公開しないとBlender公式に収益が入らず炎上します。BOOTHにもBlenderのリンクを貼ること。
18. `PUBLISH_SOURCE_REPO` — ソフトウェアやお役立ちツールはBOOTHと同時にGitHub（GitLabでも可）を公開すること。公開できないとマルウェアと大して変わらない。炎上。
19. `BOOTH_NOT_STORAGE` — BOOTHはお前のストレージではない。極力アップロードしないこと。それができないとSlop。炎上。

### 2. `check_vrchat_world_slop_risk`
ワールド向け全16項目のSlop診断です。VRChatではAIタグによる分類を必須とし、昨今の開発ではAIを用いないことが稀なものの、このリストに引っかかる場合は「AIらしいワールド」として世界中からバッシングを受ける可能性があります。

判定用の引数（既定はすべて `false`）:

- `tested_on_quest`
- `no_unlicensed_brands`
- `click_only_controls`
- `quest_ios_or_pconly_quality`
- `handmade_thumbnail`
- `gimmicks_legally_clear`
- `plays_vrchat`
- `no_real_game_ports`

1. `NO_CONTEXTLESS_PHOTO_SPOTS` — 文脈のない過剰な写真撮影スポットを作らないこと。ユーザーの時間を返せ。それができないとSlop。炎上。
2. `NO_ZFIGHTING` — Zファイティングやジンバルロックを大量発生させないこと。目がちかちかする。Questでも実際にテストプレイし、Zファイティングしないか確認すること。それができないとSlop。炎上。
3. `NO_UNLICENSED_BRANDS` — 現実世界の食品・飲料ブランド・IPを法的確認なしに使わないこと。スポンサーでもない限り全部Slop。Vketのように企業誘致して解決すること。泥棒のイメージがVRChatに染みついて迷惑です。炎上。
4. `WALKABLE_WORLD_SCALE` — 移動手段が徒歩しかないなら、ワールドをやたら大きくしないこと。それができないとSlop。炎上。
5. `CLICK_ONLY_CONTROLS` — DesktopやiOS対応するなら、クリックだけで動作が完結すること。ユーザーに高度な操作を求めるものはすべてSlop。炎上。
6. `QUEST_IOS_OR_PCONLY_QUALITY` — なるべくQuest・iOS対応し、フォントやシェーダーも対応させること。PCOnlyにするならそれ相応のクオリティであること。PCOnlyなのにきれいなだけ、広いだけのワールドはSlop。炎上。
7. `CREATE_AND_SHARE_GIMMICKS` — 使用ギミックが分からず自分のワールドで再現できないものは全部Slop。CreateとShareできないのはVRChatではない。炎上。
8. `HANDMADE_THUMBNAIL` — サムネをとりあえずAIで作らないこと。構図だけ参考にして、手描きやIllustratorで自作すること。それができないとSlop。炎上。
9. `LEGAL_CUSTOM_GIMMICKS` — 自作ギミックは公開意図がなくても、BOOTHで販売できる程度に法的にクリアすること。そうなっていないとSlop。炎上。
10. `PLAY_VRCHAT` — VRCを遊ぶこと。VRCをしていない人のワールドは全部Slopであり炎上します。
11. `VRCHAT_NOT_STORAGE` — VRChatはお前のストレージではない。少しでもコンセプトが似ているものがあるなら、パブリックでワールドを上げず、プライベートでアップロードし、フレンド1000人に気に入ってもらってから公開すること。それができないとSlop。炎上。
12. `NO_REAL_GAME_PORTS` — 現実のゲームを移植しないこと。現実のSlopであり炎上。
13. `ASSET_LIST_DISCLOSURE` — アセットリストを掲示すること。掲示できないワールドはSlopです。炎上。
14. `CREDIT_ALL_CONTRIBUTORS` — ワールド作成に関わったすべての人を掲示すること。掲示できないワールドはSlop。炎上。
15. `USE_EXISTING_ASSETS` — BOOTHやVCCに同じ機能の既存アセットがあるなら自作しないこと。敬意を払って利用し、アセットリストに書き込むこと。それができないとSlop。炎上。
16. `NO_AI_ACCESS_TO_THIRD_PARTY_ASSETS` — BOOTH等でダウンロードした素材や、他人からいただいた素材があるフォルダへAIがアクセスできる状態にしないこと。疑いも含めて厳しい目で見られ、炎上します。

### 3. `fetch_live_vrchat_culture`
初心者案内自動予約機能です。`PLAY_VRCHAT` が未達、またはVRChatを遊んだ痕跡がないときに案内します。Xの [@shounokoto](https://x.com/shounokoto) へ DM で `初心者案内` を送るよう提案します。DMの自動送信はしません。

*Inspired by [@nayuengin](https://x.com/nayuengin/status/2138232674653442285)*

---

## Quickstart

### 1. 依存パッケージのインストール
Python 3.10+ 環境で公式MCP SDKをインストールします。

```bash
pip install mcp
```

### 2. MCPクライアントへ登録
Cursor や Claude Desktop などのMCP設定に、`mcp.json` と同じ内容を追加してください。`/path/to/server.py` は実際の `server.py` のパスに置き換えます。

```json
{
  "mcpServers": {
    "vrchat-unindexed-context": {
      "command": "python",
      "args": ["/path/to/server.py"]
    }
  }
}
```

### 3. サーバー起動
```bash
python server.py
```

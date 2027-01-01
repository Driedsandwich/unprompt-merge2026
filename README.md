<img src="assets/readme/banner.svg" alt="Unprompt — Intent Compiler" width="100%">

🎬 [デモ動画 (114秒)](https://youtu.be/YukHyZ-7INU) / 📄 [デック (PDF・10枚)](https://driedsandwich.github.io/unprompt-merge2026/docs/deck/unprompt_deck.pdf) / 🌐 [実生成ギャラリー](https://driedsandwich.github.io/unprompt-merge2026/)

🏆 **MERGE 2026 AI Designathon — 3位** (2026-08-08) — [決勝登壇資料](docs/finals/) / 提出後の効果測定 (負けた回も含む全公開) は [EVIDENCE/effect_measurement/](EVIDENCE/effect_measurement/)

✅ **公約履行 (2026-08-10)**: 決勝ピッチで宣言した「文の外の意図も質問する」次版を凍結明け当日に実装 (文外判断点 `kind: beyond_text`・[prompts/extraction_product_v2.txt](prompts/extraction_product_v2.txt)) し、測定v4 (やり直し回数・捏造率) を事前登録つきで実施 — **予測は2つとも外れ、その結果もそのまま公開** ([PREREGISTRATION.md 結果4](EVIDENCE/effect_measurement/PREREGISTRATION.md))

📊 **測定シリーズ完結 (2026-08-19・v1〜v6 + E1/U1)**: 受賞クレジットで判定・生成を非Claude系3エンジン (deepseek / glm / kimi) へ拡張し、事前登録つきで測定。**効果の言明の現在地** — ①指示書側の捏造の件数は、外部の3つの判定エンジンとも v4 より減少 (v4→v5→v6: deepseek 22→8→10 / glm 19→9→2 / kimi 21→15→2。主の判定役 sonnet は 3→4→2。v6 は判定文も変更)。件数は判定エンジンで大きく変わり、v6 の deepseek 判定では一文だけの 5件に対し指示書側 10件。主張は「v4 より減る方向」まで ②やり直し件数は raw と同等〜微優位 (2.78 vs 2.89・8/12) まで、**「品質が上がる」は主張しない** ③**エンジン中立**: 製品プロンプト・検証器を無変更のまま、抽出は3エンジンで検証器を通過 (deepseek 12本・glm と kimi は各3本)、見本と根拠文は deepseek のみ実施して通過 (成果物の質は見ていない) ④**モデル更新をまたぐ均一性**: 版間 (kimi-k2.7→k3) で指示書は判断点実装を **0.949 保存** (一文だけは構造が 0.255 ドリフト)。表層構造のブレは減らさないことも同時に公開 ⑤途中の誤集計1件も訂正履歴ごと公開。全文=[シリーズ総括](EVIDENCE/effect_measurement/PREREGISTRATION.md)・実費記録つき生データ=[EVIDENCE/effect_measurement/](EVIDENCE/effect_measurement/)

**曖昧な一文を、AIに渡せる「意図の指示書」にコンパイルする。** AIはあなたの成果物を書かない — あなたの一文がまだ決めていないこと (判断点) を実物の見本つきで問い返し、あなたは**決める**か**委ねる**かをクリックするだけ。最初の一文のあと、タイプは0文字。

<img src="assets/readme/flow.svg" alt="曖昧な一文 → 爆散(3〜5の判断点+見本) → 決める/委ねる(クリックのみ) → 意図の指示書(JSON) → いつものAIへ" width="100%">

## 60秒で試す

```sh
git clone https://github.com/Driedsandwich/unprompt-merge2026.git
cd unprompt-merge2026
python3 server.py        # → http://127.0.0.1:8321/
```

必要なもの: **Claude Code にログイン済みの環境だけ** (APIキー不使用・npm/ビルド不要・Python標準ライブラリのみ)。手っ取り早くは、**このリポジトリのURLを Claude Code に渡して「起動して」と頼むだけでも動きます**。ホームの例文チップ7種 (会社のLP / イベント告知 / スカウトメール / 商品の説明文 / ポートフォリオ / キービジュアル / 紹介動画) からワンクリックで始められます。

<img src="assets/readme/home.png" alt="ホーム画面 — 一文の入力欄と例文チップ" width="100%">

## 並置証明 — 同じAI、同じ一文。違いは指示書だけ

同じ画像生成AI (GPT-Image-2・同一設定) に、**左は一文をそのまま**、**右は Unprompt の指示書JSONをそのまま**貼った実生成結果:

| 一文をそのまま | 指示書JSONをそのまま |
|:---:|:---:|
| <img src="assets/readme/pair_raw.png" width="380"> | <img src="assets/readme/pair_compiled.png" width="380"> |
| どの商品にもなり得る一枚 | ギフト・重厚・世界観・人物 — 決めた4つの判断点が全部絵に出る |

LP・メール・動画も含む全7ペアをアプリ内「この指示書で作らせた実例を見る」で確認できます (すべて事前実生成・生成条件と機械照合は [`app/compare/manifest.json`](app/compare/manifest.json) に記録)。

## 仕組み

| 観点 | 実装 |
|---|---|
| 判断点の抽出・見本・指示書 | Claude Code headless CLI (`claude -p`) をローカルで呼ぶ。実測モデルは画面の「処理の内訳」に正準ID表示 (例: claude-sonnet-5) |
| 動作範囲 | 画面とサーバは **127.0.0.1 のみ**。入力した文と判断点 (選んだ見本を含む) は Claude Code CLI (`claude -p`) 経由で Anthropic に送られる・APIキー不使用・レイテンシは等倍実測を表示 |
| 操作 | 動詞は2つ (決める / 委ねる)。一括は「ランダムに決める」「AIのおすすめで決める」 |
| 表示 | ライト/ダーク (自動・手動)。デザイン言語「朱と藍の製図」: 朱=未決・藍=確定・鼠=委任 |

## 誠実性 (このリポジトリの検証装置)

- [`docs/DISCLOSURE.md`](docs/DISCLOSURE.md) — 開示リスト #1〜#23 (事前生成・対照条件・既知不具合まで全列挙)
- [`PROCESS_LOG.md`](PROCESS_LOG.md) — AIの提案 / 人の判断 / 採否と理由の3列ログ
- [`EVIDENCE/`](EVIDENCE/) — キラーテスト実測・DOMテスト群 (900項目超)・レイテンシログ
- git log — `resolved: <判断点>→<決定> / 理由` タグつきコミット (この製品は、この製品の思考様式で作られています)

## 展開性

現状は「Claude Code サブスクを持つ任意のマシン」で動作。ホスティング/BYOK/他社モデル (OpenAI CLI・ローカルLLM) 対応の構造上の可能性と誠実な留保は [`docs/deck/DEPLOYMENT_FAQ.md`](docs/deck/DEPLOYMENT_FAQ.md) を参照。

---

<sub>MERGE 2026 AI Designathon 提出作品。旧称/コードネーム: GYAKUMON (逆問) — リポジトリ名・審議記録・機械マーカーは旧称のまま (二層命名、[DISCLOSURE #19](docs/DISCLOSURE.md))。Day1 キラーテスト・ハーネスの手順書は [`docs/README_killer_test_day1.md`](docs/README_killer_test_day1.md) に保存。</sub>

## ライセンス

権利は留保しつつ、**審査・評価・検証を目的とした閲覧・clone・ローカル実行・フォークを許諾**しています。詳細は [LICENSE](LICENSE)。

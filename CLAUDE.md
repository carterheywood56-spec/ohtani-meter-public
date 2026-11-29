# ohtani-meter-public ルール

## このディレクトリの役割

大谷翔平打撃状態メーターの **公開静的サイト**（手動更新前提）。
GitHub Pages 等で公開される 4 ページ構成：

| ファイル | 役割 |
|---|---|
| `index.html` | トップ・スコア概要・2×2 マトリクス |
| `method.html` | 指標の設計思想・計算フローの解説 |
| `case-study.html` | 過去事例（時系列ストーリー）|
| `faq.html` | よくある質問 |

全ファイル **完全静的**（fetch なし、数値ハードコード）。

## 編集方針

- **中身の差し替え**（数値・指標数・期間・文章）：このディレクトリで直接編集
- **デザインの刷新**（レイアウト・配色・構成変更）：`../../ohtani-meter-design-lab/` で先に試作し確定後に反映
- スコア計算ロジック・基準値の正本は `../docs/decisions.md`。数値更新の前に本体スクリプト（`../scripts/compute_sprint4b_rolling.py`）を実行して最新値を確認すること
- `design/index-design.html` は比較用の原本なので編集しない。改善版・バリエーションは別のファイル名（例：`index-design-v5-xxx.html`）で保存し、指定がなければ着手前に保存するファイル名を確かめる

## フロントエンド規約

- daisyUI コンポーネントを優先
- badge にテキストを入れる場合は `whitespace-nowrap` を付ける
- テーブルは `overflow-x-auto` でラップする
- 新規 CSS は最小限にする
- 紫グラデーション多用・過剰装飾は避ける

## Git 運用

- このディレクトリは独立した Git リポジトリ（親 `hobby/ohtani-meter/` の `.gitignore` で除外）
- コミットは上位 CLAUDE.md のとおり。push は公開に直結するため、毎回ユーザーの確認を取る（下記例外を除く）
- **例外**: `../scripts/ohtani_daily.sh` による `daily.html` の自動 commit と push は確認不要（2026-08-11 決定。親 `hobby/ohtani-meter/CLAUDE.md` と同じ）。daily.html 以外の push は確認が要る
- 最終更新日は `index.html` の `<div class="hero-meta">` 内に手動記載

# KLAB8
日常の小さな不便を、シンプルな技術で。KLAB8の公式サイト兼ポートフォリオ。

## 公開
ZIPを展開し、中のファイルを klab8.github.io の公開ルートに上書き。GitHub Desktop で変更内容を確認し、Commit、Push origin の順に進める。ビルド不要。個別アプリのリポジトリは変更しない。

## タグを設定する
各アプリのGitHubリポジトリの About の歯車から Topics に次の英語を入力して保存。総合サイト下部の「一覧を更新」で再取得する。通常のキャッシュは10分。

|表示|Topic|
|---|---|
|仕事|klab-work|
|ドライブ|klab-drive|
|学習|klab-study|
|生活|klab-life|
|ゲーム|klab-game|
|実験|klab-labs|
|その他|klab-other|

複数指定できる。たとえば Drive Cost に klab-drive と klab-life を付けると、両方の絞り込みで表示。「すべて」では上表で先にある分類に1回だけ表示。タグ内はリポジトリの更新順。専用タグがない場合は一般のTopics、名前、説明の順で自動判定。未判定はその他。カードの説明はGitHubのDescriptionを優先する。

klab8 所有で Pages 有効の公開リポジトリを対象とする。従来どおりサイト本体、フォーク、アーカイブ済み、無効なもの、portfolio / documentation / no-portfolio / non-app タグ付きなどを除外。試作を非掲載にするには no-portfolio を使う。

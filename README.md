# KLAB8 2.2
日常の小さな不便を、シンプルな技術で。

## 更新方法
v2.1からの更新では index.html と README.md を klab8.github.io の公開ルートに上書き。GitHub Desktop で変更を確認し、Commit → Push origin。ビルド不要。アイコンと manifest は従来どおり。プレビューは公開用ファイルに含まれない。

## アプリ名を指定する
アプリのリポジトリの Code → About の歯車 → Description で、先頭に全角の【】で囲んだ名前を入力する。

例　【紀州の陽】和歌山の朝日・夕日100選から行き先をランダムに決定。

一覧の見出しは「紀州の陽」、説明は「和歌山の朝日・夕日100選から行き先をランダムに決定。」となる。名前だけを指定すると説明欄は非表示。先頭に有効な【名前】がない場合は従来の表示を維持する。説明の途中にある【】はそのまま残る。

Save changes を押して総合サイトの「一覧を更新」を押す。GitHub上では入力した全文が公開される。公開URL・ソースコードのリンクは変わらない。日本語の表示名でも元のリポジトリ名でも検索できる。

## カテゴリー
各アプリのGitHubリポジトリで Code → About の歯車 → Topics から設定する。保存後、総合サイトの「一覧を更新」で再取得。通常のキャッシュは10分。

|分類|Topic|
|---|---|
|ツール|klab-tools|
|クリエイティブ|klab-creative|
|学習|klab-education|
|ライフスタイル|klab-lifestyle|
|トラベル|klab-travel|
|ファイナンス|klab-finance|
|ゲーム|klab-games|
|ラボ|klab-labs|

専用Topicは最大2つを推奨。「すべて」ではメインの分類に1回だけ掲載。ボタンの件数と絞り込みにはサブも含む。該当作品がない分類は非表示。

## 既存アプリの初期設定
専用Topicがなければ以下の設定を使用。左からメイン、サブの順。

|アプリ|メイン|サブ|
|---|---|---|
|Menu Studio|クリエイティブ|ツール|
|Kisyu no Hi|トラベル| |
|Wander|トラベル|ゲーム|
|Drive Roulette|トラベル|ゲーム|
|DOPA TYPE|ゲーム|学習|
|PDF Studio|ツール| |
|Text Lens|学習|ツール|
|Mission Day|ライフスタイル|ゲーム|
|Drive Cost|トラベル|ファイナンス|
|Money is Time|ファイナンス|ライフスタイル|

新しい専用Topicを付けると、その指定だけで初期設定を置き換える。旧タグだけの場合は klab-work → ツール、klab-drive → トラベル、klab-life → ライフスタイル、klab-study → 学習、klab-game → ゲーム、klab-other → ラボと読み替える。新旧の併用時は新タグを優先。旧設定から移行する際は不要な旧タグを外す。

複数指定した場合、該当する初期設定の順、次に上表のカテゴリー順で最大2件を採用。メインを固定するには該当Topicを klab-main- で始める。例として klab-main-games と klab-travel ならゲームがメイン、トラベルがサブになる。メイン指定は1つにする。

新作は専用Topicがなければ一般のTopics、名前、説明の順で自動分類。判断できない場合はツールに表示する。試作を非掲載にする場合は no-portfolio を付ける。

公開対象は従来どおり klab8 所有の公開 Pages リポジトリ。総合サイト本体、フォーク、アーカイブ済み、無効なもの、portfolio / documentation / no-portfolio / non-app 付きなどは除外。

# セマンティックHTML 実践学習教材

> **「見た目は同じ。でも中身が全然違う。」**
> この教材では、2つのHTMLファイルを比較することで、正しいHTMLの書き方を体感的に学びます。

---

## 目次

1. [概要 - なぜセマンティックHTMLが重要なのか](#概要---なぜセマンティックhtmlが重要なのか)
2. [ファイル構成](#ファイル構成)
3. [使い方](#使い方)
4. [比較解説 - 悪い例 vs 良い例](#比較解説---悪い例-vs-良い例)
5. [各セマンティックタグの役割](#各セマンティックタグの役割)
6. [確認してみよう（演習）](#確認してみよう演習)
7. [参考文献](#参考文献)

---

## 概要 - なぜセマンティックHTMLが重要なのか

「セマンティック（Semantic）」とは **「意味のある」** という意味です。
HTMLの各タグには本来それぞれ役割（意味）が定められており、適切なタグを選ぶことを **セマンティックHTML** と呼びます。

### なぜ大事なの？ 3つの理由

#### 1. アクセシビリティ（誰でも使えるWebに）

視覚障害のあるユーザーは **スクリーンリーダー**（画面読み上げソフト）を使ってWebを閲覧しています。

- `<nav>` タグがあれば → 「ナビゲーション」と読み上げ、メニューに直接ジャンプできる
- `<main>` タグがあれば → 本文に直接ジャンプできる
- `<h1>`〜`<h6>` があれば → 見出し一覧から目的の場所を探せる

`<div>` ばかりのページでは、スクリーンリーダーは **どこがメニューで、どこが本文で、どこがサイドバーなのかわかりません**。
すべてが「グループ」としか認識されず、ユーザーはページ全体を最初から最後まで聞くしかなくなります。

#### 2. SEO（検索エンジンに正しく評価してもらう）

Googleなどの検索エンジンは、HTMLの構造を解析してページの内容を理解しています。

- `<article>` → 「ここがメインの記事だ」と認識
- `<h1>` → 「このページの主題はこれだ」と認識
- `<time datetime="2024-12-15">` → 「この記事は2024年12月15日のものだ」と正確に認識

`<div>` と `<span>` だけのページでは、検索エンジンはコンテンツの **重要度や構造を推測するしかなく**、正確な評価が難しくなります。

#### 3. コードの保守性（チーム開発で困らない）

```html
<!-- どちらが読みやすいですか？ -->

<!-- パターンA: div だらけ -->
<div class="header">
  <div class="nav">
    <div class="nav-item">...</div>
  </div>
</div>

<!-- パターンB: セマンティック -->
<header>
  <nav>
    <ul>
      <li>...</li>
    </ul>
  </nav>
</header>
```

パターンBは **タグ名だけで構造がわかります**。
クラス名を覚えなくても `<header>` `<nav>` `<main>` `<footer>` を探せば、ページの骨格がすぐに把握できます。

---

## ファイル構成

```
.
├── index_bad.html   ... 悪い例（div / span だけで構成）
├── index_good.html  ... 良い例（セマンティックタグを適切に使用）
├── style.css        ... 共通スタイルシート（両方で同じ見た目）
└── README.md        ... この解説ドキュメント
```

| ファイル | 役割 |
|---------|------|
| `index_bad.html` | `<div>` と `<span>` だけで書かれた「悪い例」。見た目は良い例と同じですが、HTMLに意味がありません。 |
| `index_good.html` | `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>` 等を使った「良い例」。 |
| `style.css` | 両方のHTMLで共通して読み込むCSS。**見た目は完全に同じ**になるように設計しています。 |

---

## 使い方

### Step 1: ブラウザで開く

`index_bad.html` と `index_good.html` をそれぞれブラウザで開いてください。

**見た目がまったく同じ** であることを確認してください。

### Step 2: ソースコードを見比べる

テキストエディタ（VS Code 等）で両方のファイルを並べて開き、以下のポイントに注目してください。

- `<div>` が何のタグに置き換わっているか
- `<span>` が何のタグに置き換わっているか
- どんな属性（`aria-label`, `datetime` など）が追加されているか

### Step 3: 開発者ツールで確認する

ブラウザの開発者ツール（F12キー）を開いて、以下を確認してみてください。

1. **Elements タブ**: HTMLの構造を確認。良い例では `<header>`, `<nav>`, `<main>` 等がツリーに表示されます
2. **Accessibility タブ**: アクセシビリティツリーを確認。良い例では「navigation」「main」「article」等のロールが表示されます
3. **Lighthouse** (Chrome): アクセシビリティスコアを計測。良い例の方がスコアが高くなるはずです

---

## 比較解説 - 悪い例 vs 良い例

### ヘッダー領域

```html
<!-- 悪い例 (index_bad.html) -->
<div class="site-header">
  <div class="logo"></div>
  <div>
    <div class="site-title">TechBlog Japan</div>
    <div class="site-description">エンジニアのための技術情報メディア</div>
  </div>
</div>

<!-- 良い例 (index_good.html) -->
<header class="site-header">
  <div class="logo" role="img" aria-label="TechBlog Japan ロゴ"></div>
  <div>
    <h1 class="site-title">TechBlog Japan</h1>
    <p class="site-description">エンジニアのための技術情報メディア</p>
  </div>
</header>
```

| 変更点 | 悪い例 | 良い例 | 理由 |
|--------|--------|--------|------|
| 外枠 | `<div>` | `<header>` | 「ここはヘッダー」とブラウザに伝える |
| サイト名 | `<div>` | `<h1>` | ページで最も重要な見出しであることを示す |
| 説明文 | `<div>` | `<p>` | テキストの段落であることを示す |
| ロゴ | `<div>` | `<div>` + `role="img"` + `aria-label` | 画像であることとその内容をスクリーンリーダーに伝える |

### ナビゲーション

```html
<!-- 悪い例 -->
<div class="site-nav">
  <div class="nav-list">
    <div class="nav-item"><span>ホーム</span></div>
    <div class="nav-item"><span>フロントエンド</span></div>
  </div>
</div>

<!-- 良い例 -->
<nav class="site-nav" aria-label="メインナビゲーション">
  <ul class="nav-list">
    <li class="nav-item"><a href="#">ホーム</a></li>
    <li class="nav-item"><a href="#">フロントエンド</a></li>
  </ul>
</nav>
```

| 変更点 | 悪い例 | 良い例 | 理由 |
|--------|--------|--------|------|
| 外枠 | `<div>` | `<nav>` | ナビゲーションであることを伝える |
| リスト | `<div>` | `<ul>` | メニュー項目がリストであることを示す |
| 各項目 | `<div>` | `<li>` | リストの各アイテムであることを示す |
| リンク | `<span>` | `<a href="#">` | クリック可能なリンクであることを示す。キーボード操作にも対応 |
| 補足 | なし | `aria-label` | 複数のナビゲーションがある場合に区別できる |

### メインコンテンツ & 記事

```html
<!-- 悪い例 -->
<div class="main-content">
  <div class="article-card">
    <div class="article-thumbnail"><span>画像</span></div>
    <div class="article-body">
      <div class="article-title">タイトル</div>
      <div class="article-meta"><span>2024年12月15日</span></div>
      <div class="article-text">本文...</div>
    </div>
  </div>
</div>

<!-- 良い例 -->
<main class="main-content">
  <article class="article-card">
    <figure class="article-thumbnail"><figcaption>画像</figcaption></figure>
    <div class="article-body">
      <h2 class="article-title">タイトル</h2>
      <p class="article-meta"><time datetime="2024-12-15">2024年12月15日</time></p>
      <p class="article-text">本文...</p>
    </div>
  </article>
</main>
```

| 変更点 | 悪い例 | 良い例 | 理由 |
|--------|--------|--------|------|
| コンテンツ領域 | `<div>` | `<main>` | ページの主要コンテンツであることを示す |
| 記事 | `<div>` | `<article>` | 独立した記事コンテンツであることを示す |
| 画像領域 | `<div>` | `<figure>` + `<figcaption>` | 図版とそのキャプションを意味的に紐づける |
| 記事タイトル | `<div>` | `<h2>` | h1 の下位の見出しであることを示す |
| 日付 | `<span>` | `<time datetime="...">` | 機械が日付を正確に読み取れる |
| 本文 | `<div>` | `<p>` | テキストの段落であることを示す |

### サイドバー

```html
<!-- 悪い例 -->
<div class="sidebar">
  <div class="sidebar-widget">
    <div class="widget-title">関連リンク</div>
    <div class="link-list">
      <div class="link-item"><span>MDN Web Docs</span></div>
    </div>
  </div>
</div>

<!-- 良い例 -->
<aside class="sidebar">
  <nav class="sidebar-widget" aria-label="関連リンク">
    <h3 class="widget-title">関連リンク</h3>
    <ul class="link-list">
      <li class="link-item"><a href="https://developer.mozilla.org/">MDN Web Docs</a></li>
    </ul>
  </nav>
</aside>
```

| 変更点 | 悪い例 | 良い例 | 理由 |
|--------|--------|--------|------|
| 外枠 | `<div>` | `<aside>` | 補足情報であることを示す |
| リンク集 | `<div>` | `<nav>` | リンク集もナビゲーションの一種 |
| 見出し | `<div>` | `<h3>` | 見出し階層を正しく維持する |
| リスト | `<div>` | `<ul>` + `<li>` | リスト構造であることを示す |
| リンク | `<span>` | `<a href="...">` | 実際にクリックしてページ遷移できる |

### フッター

```html
<!-- 悪い例 -->
<div class="site-footer">
  <div class="copyright">
    <span>&copy; 2024 TechBlog Japan.</span>
  </div>
</div>

<!-- 良い例 -->
<footer class="site-footer">
  <p class="copyright">
    <small>&copy; 2024 TechBlog Japan.</small>
  </p>
</footer>
```

| 変更点 | 悪い例 | 良い例 | 理由 |
|--------|--------|--------|------|
| 外枠 | `<div>` | `<footer>` | フッター領域であることを示す |
| コピーライト | `<span>` | `<small>` | 法的注記・細則であることを示す |

---

## 各セマンティックタグの役割

| タグ | 意味 | 使いどころ |
|------|------|-----------|
| `<header>` | ページやセクションのヘッダー | ロゴ、サイト名、検索フォームなど |
| `<nav>` | ナビゲーションリンクのグループ | グローバルメニュー、サイドバーのリンク集 |
| `<main>` | ページの主要コンテンツ（1ページに1つ） | ページ固有の本文コンテンツ |
| `<article>` | 独立した完結するコンテンツ | ブログ記事、ニュース、フォーラム投稿 |
| `<section>` | テーマごとのグループ | 章、タブパネル、話題ごとのブロック |
| `<aside>` | メインコンテンツの補足情報 | サイドバー、関連記事、広告 |
| `<footer>` | ページやセクションのフッター | コピーライト、連絡先、関連リンク |
| `<h1>`〜`<h6>` | 見出し（h1が最重要、h6が最小） | ページタイトル、セクション見出し |
| `<p>` | 段落（パラグラフ） | テキストのまとまり |
| `<ul>` / `<ol>` | リスト（順不同 / 番号付き） | メニュー、手順、箇条書き |
| `<li>` | リストのアイテム | `<ul>` や `<ol>` の子要素 |
| `<a>` | ハイパーリンク | ページ遷移するリンク |
| `<time>` | 日付・時刻 | 投稿日、イベント日時 |
| `<figure>` | 図版のグループ | 画像、図表、コード例 |
| `<figcaption>` | 図版のキャプション | `<figure>` 内の説明文 |
| `<strong>` | 重要なテキスト | 強調したいキーワード |
| `<small>` | 細則・注記 | コピーライト、免責事項 |

---

## 確認してみよう（演習）

以下の演習を試して、セマンティックHTMLの効果を体感してください。

### 演習 1: スクリーンリーダー体験

1. OS のスクリーンリーダー機能をオンにする
   - **Mac**: `Cmd + F5` で VoiceOver を起動
   - **Windows**: `Win + Ctrl + Enter` でナレーターを起動
2. `index_bad.html` を開き、Tab キーで操作してみる
3. `index_good.html` を開き、同じように操作してみる
4. **違い**: 良い例では「ナビゲーション」「メイン」「記事」といった構造が読み上げられ、各ランドマークにジャンプできます

### 演習 2: Lighthouse でスコア比較

1. Chrome で `index_bad.html` を開く
2. 開発者ツール（F12）→ Lighthouse → 「Accessibility」にチェック → 「Analyze page load」
3. スコアを記録する
4. `index_good.html` でも同じ手順を実行し、スコアを比較する

### 演習 3: HTML アウトラインの確認

1. ブラウザの開発者ツールで「Elements」タブを開く
2. `index_bad.html` の DOM ツリーを確認 → ほぼすべてが `<div>` で見出しの階層構造がない
3. `index_good.html` の DOM ツリーを確認 → `<header>`, `<nav>`, `<main>`, `<article>` 等で構造が明確

### 演習 4: 自分で書き換えてみよう

`index_bad.html` を自分の手で正しいセマンティックHTMLに書き換えてみましょう。
書き換えたら `index_good.html` と比較して、同じ構造になっているか確認してください。

---

## 参考文献

- **参考動画**: [正しいHTMLを書けるエンジニアは意外と少ない話](https://youtu.be/zpR487JQ8bE?si=RPwdQ0bW9y2xZd_p)
- [MDN Web Docs - HTML要素リファレンス](https://developer.mozilla.org/ja/docs/Web/HTML/Element)
- [WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/)
- [W3C Web Accessibility Initiative (WAI)](https://www.w3.org/WAI/)
- [Google 検索セントラル - SEO スターターガイド](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)

---

## ライセンス

この教材は学習目的で自由にご利用いただけます。

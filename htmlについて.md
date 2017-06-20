# htmlの構成について
## 設計方法
5ページから30ページほどのサイトでコーディングを行うことを想定しています。
bootstrapのグリッドシステムを元にhtmlを記述します。
bootstrapのコーディング方法は公式ページを参考にしてください。
bootstrapのバージョンは3を使用します。
それに合わせてECSS(Enduring CSS)を簡易的に取り入れたCSSの設計を行います。

独自でCSS設計を行っている場合はそちらを使用しても構いません。  
その場合は簡単な仕様をお願いします。
## コーディングの例

下記の記述がindex.htmlであり、TOPページのメインの画像であった場合
```
<div class="container">
    <div class="row">
        <div class="col-md-12">
            <h1>タイトル</h1>
            <p>サブテキスト</p>
            <img src="http://placehold.jp/600x400.png?text=メインの画像}" alt="メインの画像の説明">
        </div>
    </div>
</div>
```
下記のような形式でコーディングを行います。
```
<section class="index-main">
    <div class="container">
        <div class="row">
            <div class="col-md-12">
                <h1 class="index-main-title">タイトル</h1>
                <div class="index-main-text">
                    <p>サブテキスト</p>
                </div>
                <div class="index-main-text">
                    <img src="http://placehold.jp/600x400.png?text=メインの画像}" alt="メインの画像の説明">
                </div>
            </div>
        </div>
    </div>
</section>
```
`.container`や`.row`などbootstrapで使用しているclassにはclassを追記しません。    
`<div class="row">`を`<div class="row my-box">`などは基本的に行いません。  
ただしpaddingの調整を行うなど必要な場合はこのように記述しても構いません。
## 要素の包括について
`<h1>`を`<h1 class="index-main-title">`このように記述しても良いです。  
また`<div class="index-main-title"><h1>タイトル</h1></div>`このように包括しても構いません。
## classを追加する基準について
必要であれば記述します。特にCSSで変更する必要の無い場合はclassを追加しなくてもよいです。
## classの命名規則について
`namespace-block-element`の形でclass名を決定していきます。  
`-`を使用してケバブケースで記述します。  
全て小文字で表記します。  
`namespace`はファイル名やディレクトリ名を基準に決定します。  
TOPページあれば`namespace`は`index`になります。  
`contact`のディレクトリのindex.htmlなら`contact`になります。  
`contact`のディレクトリのthanks.htmlなら`thanks`になります。  
なのでファイル名に関してはindex.html以外では重複をしないようお願いします。

`block`はそのブロックを表す名前を記入してください。
スライドなら`slider`  
地図なら`map`  
などです。厳格にしていないので自由に決めてください。

`element`はそのブロック内のどの部分か表すために使用をします。  
タイトルであれば`title`テキストであれば`text`などです。  
こちらも厳格にしていないので、自由に決めてください。

index.htmlのメイン画像のブロックであれば、
`.index-mainimg`のようになり  
`.index-mainimg`の中のタイトルの要素は`.index-mainimg-title`
のようになります。
## ブロックの開始
基本的にブロックごとにコーディングを行います。  
ブロックの開始は`section`で記述してください。
## 共通部分
### ヘッダー要素などの共通で使用するブロックについて
ヘッダーなど共通で使用するブロックの場合は
```
<header class="header-area">
    <div class="container">
        <div class="row">
            <div class="col-md-12">
                <div class="header-area-text">
                    <p>サブテキスト</p>
                </div>
            </div>
        </div>
    </div>
</header>
```
のように命名します。
`<header class="hd-area">`のように短縮しても問題ありません。
ヘッダーのように全てのページ使用されているわけではないが、部分的に共通のブロックは
```
<section class="mf-bunner">
    <div class="container">
        <div class="row">
            <div class="col-md-12">
                <div class="mf-bunner-img">
                    <img src="http://placehold.jp/600x400.png?text={メールフォームへ}" alt="">
                </div>
            </div>
        </div>
    </div>
</section>
```
上記のよう命名します。
`mailform-bunner`を`mf-bunner`のように短縮します。  
こちらのように命名して、共通部分を判断できるようにします。
### モジュールについて
基本的にブロック単位でコーディングを行いますが、  
ボタンなど小さいけど同じパターンで使用するものはモジュール化をする方が管理しやすいです。  
ボタンであれば  
`<button class="btn btn-default">Default</button>`  
こちらのような形で記述します。  
モジュールに関しては特に取り決めはありません。  
scssのファイルを分ける形で管理をしてください。  
### ヘッダーとフッターとナビゲーションについて
ヘッダーは`header`  
フッターは`footer`  
ナビゲーションは`nav`  
を使用します。
### 共通部分
共通部分は`aside`を使用します
### 画像について
`figure`は組織図などその画像自体で説明を行える場合に使用をします。  
写真や画像のみであれば使用しません。
## レイアウトについて
レイアウトはbootstrapのグリッドシステムを使用して作成します。  
## PCとスマートフォンの表示について
`.pc-only`と`.sp-only`にそれぞれ`display: none;`と`display: block;`を記述しています。
メディアクエリでそれぞれの表示を切り替えるようにしています。
```
@media screen and (max-width: 768px)  {
...
}
```
PCのみ表示をする場合は`.pc-only`を記述して、  
スマートフォンのみ表示をする場合は`.sp-only`を記述します。  
画像などリソースの大きいものはphpでPCとスマートフォンの表示、表示時の切り替えを行います。
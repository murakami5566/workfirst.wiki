# htmlの構成について
## 設計方法
5ページから30ページほどのサイトでコーディングを行うことを想定しています。
bootstrapのグリッドシステムを元にhtmlを記述します。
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

## classの命名規則について
`namespace-block-element`の形でclass名を決定していきます。  
`namespace`はファイル名やディレクトリ名を基準に決定します。  
TOPページあれば`namespace`は`index`になります。  
`contact`のディレクトリのindex.htmlなら`contact`になります。  
`contact`のディレクトリのthanks.htmlなら`thanks`になります。  
なのでファイル名に関してはindex.html以外では重複をしないようお願いします。

`<h1>`を`<h1 class="index-main-title">`このように記述しても良いです。  
また`<div class="index-main-title"><h1>タイトル</h1></div>`このように包括しても構いません。
## ブロックの開始
基本的にブロックごとにコーディングを行います。  
ブロックの開始は`section`で記述してください。


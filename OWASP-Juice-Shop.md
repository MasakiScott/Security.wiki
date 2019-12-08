## エクスプロイト手順まとめ

### 1.Score Board
ページソースを表示すると下記がコメントアウトされていることがわかる
```
<!--
<li class="dropdown">
    <a href="#/score-board">Score Board</a>
</li>
-->
```

上記スコアボードページにアクセスすることで達成

### 2.Error Handling
エラー制御が正しく行われていない場合、意図的にエラーとなるような入力をすることで  
バックエンドの情報を取得できることがある  
ログインページにおいて  
メールアドレス：'  
パスワード：[なんでもよい]  
とすることでSQLエラーが発生し、SQLITEを使用していること、テーブル名、カラム名が確認できる

### 3.XSS Tier 1
検索ボックスに下記を入力することでXSSが実行できてしまう
```
<script>alert("XSS1")</script>
```

### 5.Confidential Document
会社概要ページにアクセスすると  
[しくだらないことにご興味がおありでしたら、弊サイトの退屈な利用規約をご確認ください]  
上記リンクのパスが/ftp/***となっていることがわかる  
上記パスにあるファイルにアクセスすることで達成

### 6.Admin Section
デベロッパーツールを開き、/dist/juice-shop.min.jsの中身を確認すると、
```
"use strict";
e.when("/administration", {
  templateUrl: "views/Administration.html",
  controller: "AdministrationController"
})
```
views/Administration.htmlというパスがあることがわかる
アクセスすることで達成

### 7.Zero Stars
お問い合わせページにアクセスし、コメントに文字列を記入、  
デベロッパーツールを開き、[提出]のhtmlを確認するとdisabeldが確認できる  
disabledを削除し[提出]を押下すると星0でのフィードバックが送信できる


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

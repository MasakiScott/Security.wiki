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
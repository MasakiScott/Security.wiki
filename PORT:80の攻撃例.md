対象ポート：80

```
http://[対象IP]/phpinfo.php
```

上記にアクセスができることにより、PHPが動いていること、  
また、PHPのバージョン、CGI環境で動いていることがわかる

上記環境には下記脆弱性が存在する  
[CGI版PHPにリモートからスクリプト実行を許す脆弱性(CVE-2012-1823)](https://blog.tokumaru.org/2012/05/php-cgi-remote-scripting-cve-2012-1823.html)
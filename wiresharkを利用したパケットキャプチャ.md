
対象ポート：23

[http://whitelily6u6.hateblo.jp/entry/2018/10/14/171717](http://whitelily6u6.hateblo.jp/entry/2018/10/14/171717)  
上記参考

## Kali Linux

```
// 事前にKali Linuxでwiresharkを起動
root@kali:~# wireshark
```

wiresharkのウィンドウが立ち上がったらeth0を選択し、パケットキャプチャ開始
```
// Kali Linuxでターミナルの別ウィンドウを立ち上げ、telnet接続
root@kali:~# telnet [対象IP]

// ID・PASSWORDを入力
metasploitable login: msfadmin
Password: 
```
接続ができたらパケットキャプチャを停止
wiresharkのパケット履歴より、ProtocoがTELNETとなっているものに対し、  
[右クリック] -> [追跡] -> [TCPストリーム]

別ウィンドウが立ち上がり、追跡結果が表示される
画面内にID・PASSWORDが表示されており、対象が使用している
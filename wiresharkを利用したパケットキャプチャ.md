
対象ポート：23

[http://whitelily6u6.hateblo.jp/entry/2018/10/14/171717](http://whitelily6u6.hateblo.jp/entry/2018/10/14/171717)  
上記参考

[Wiresharkを使った通信監視（前編）――基本的な使い方とパケット解析](https://knowledge.sakura.ad.jp/6286/)  
wiresharkの基本的な利用方法については上記参考に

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
対象サーバのパケットが確認でき、接続に用いたID・PASSWORDを確認することも可能
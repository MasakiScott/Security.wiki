対象ポート：23

参考サイト：
[http://whitelily6u6.hateblo.jp/entry/2018/10/14/171717](http://whitelily6u6.hateblo.jp/entry/2018/10/14/171717)

## Kali Linux

```
// Metasploit Framework起動
root@kali:~# msfconsole

[-] ***rting the Metasploit Framework console...-
[-] * WARNING: No database support: No database YAML file
[-] ***
                                                  
IIIIII    dTb.dTb        _.---._
  II     4'  v  'B   .'"".'/|\`.""'.
  II     6.     .P  :  .' / | \ `.  :
  II     'T;. .;P'  '.'  /  |  \  `.'
  II      'T; ;P'    `. /   |   \ .'
IIIIII     'YvP'       `-.__|__.-'

I love shells --egypt


       =[ metasploit v5.0.41-dev                          ]
+ -- --=[ 1914 exploits - 1074 auxiliary - 330 post       ]
+ -- --=[ 556 payloads - 45 encoders - 10 nops            ]
+ -- --=[ 4 evasion                                       ]

msf5 > 

// searchコマンドで今回の攻撃対象、ポート23（telnet）に使用できるexploitを検索
msf5 > search telnetd

Matching Modules
================

   #  Name                                                Disclosure Date  Rank       Check  Description
   -  ----                                                ---------------  ----       -----  -----------
   0  auxiliary/admin/http/dlink_dir_300_600_exec_noauth  2013-02-04       normal     No     D-Link DIR-600 / DIR-300 Unauthenticated Remote Command Execution
   1  auxiliary/scanner/telnet/telnet_encrypt_overflow                     normal     Yes    Telnet Service Encryption Key ID Overflow Detection
   2  exploit/linux/http/asuswrt_lan_rce                  2018-01-22       excellent  No     AsusWRT LAN Unauthenticated Remote Code Execution
   3  exploit/linux/http/dlink_diagnostic_exec_noauth     2013-03-05       excellent  No     D-Link DIR-645 / DIR-815 diagnostic.php Command Execution
   4  exploit/linux/misc/hp_jetdirect_path_traversal      2017-04-05       normal     No     HP Jetdirect Path Traversal Arbitrary Code Execution
   5  exploit/linux/telnet/netgear_telnetenable           2009-10-30       excellent  Yes    NETGEAR TelnetEnable
   6  exploit/linux/telnet/telnet_encrypt_keyid           2011-12-23       great      No     Linux BSD-derived Telnet Service Encryption Key ID Buffer Overflow
   7  exploit/solaris/telnet/fuser                        2007-02-12       excellent  No     Sun Solaris Telnet Remote Authentication Bypass Vulnerability
   8  exploit/solaris/telnet/ttyprompt                    2002-01-18       excellent  No     Solaris in.telnetd TTYPROMPT Buffer Overflow
   9  payload/cmd/unix/bind_busybox_telnetd                                normal     No     Unix Command Shell, Bind TCP (via BusyBox telnetd)


```
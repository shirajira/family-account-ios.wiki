# **CocoaPods バージョン確認とアップデート**

インストール編はこちら  
-> [[CocoaPods インストール方法|CocoaPods インストール方法]]

## **操作方法**

### **バージョン確認**

みんなで同じバージョンを使おう。

```zsh
$ pod --version
```

### **アップデート**

以下コマンドで最新化。

```zsh
$ sudo gem update cocoapods
```

バージョンを明示的に指定したい場合，`-v` オプションを使う。

```zsh
$ sudo gem update -v 1.10.0 cocoapods
```

プロキシが邪魔してアップデートできない場合，`-p` オプションをつけて回避すること。

---
参考:  
[Cocoapodsの任意のバージョンをインストールする - Qiita](https://qiita.com/susieyy/items/fe5f14406a4391747cba)
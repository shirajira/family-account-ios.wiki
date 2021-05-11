# **MacBook 隠しフォルダを常に表示する**

## **やりたいこと**

隠しファイルを Finder で表示したい。

## **操作手順**

### **ショートカットキーで切り替える**

`shift` + `command` + `.`

### **常に表示するように設定変更する**

```zsh
$ defaults write com.apple.finder AppleShowAllFiles TRUE
$ killall Finder
```

非表示にする場合は `FALSE` を指定する。

---
参考:  
[【Mac】隠しファイルを常に表示させる - Qiita](https://qiita.com/y_otake/items/cc9e2461c62eb6f9c53a)
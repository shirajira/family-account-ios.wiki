# **CocoaPods 各ライブラリの警告を消す**

しばらくメンテされていない Pod を使おうとすると Deprecated な記述が発掘される場合があり，  
それが警告となって表示されるのがイヤ！ な人向け。

## **消し方**

Xcode は終了しておいてください。

### **すべて無視**

`Podfile` に `inhibit_all_warnings!` を追加する。

```ruby
target 'your_project' do
  use_frameworks!

  inhibit_all_warnings!

  pod 'Lib'

end
```

### **特定の Pod だけ無視**

`Podfile` の当該行に `:inhibit_warnings => true` を追加する。

```ruby
target 'your_project' do
  use_frameworks!

  pod 'Lib', :inhibit_warnings => true

end
```

いずれかの処置が終わったら `Podfile` を保存し，

```zsh
$ pod install
```

すればOK。

表示上消えるというだけで警告であることには変わりないので要注意。

---
参考:  
[Xcode上でCocoaPodsのライブラリの警告を非表示にする方法 - Qiita](https://qiita.com/fr0g_fr0g/items/43fabbcc21c87dfc31c6)
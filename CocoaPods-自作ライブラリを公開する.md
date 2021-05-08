# **CocoaPods 自作ライブラリを公開する**

CocoaPods の概要やツールのインストール方法はこちらを参照。  
[[CocoaPods インストール方法]]

## **やりたいこと**

自作のライブラリを CocoaPods に公開したい。

## **操作手順**

### **0. 事前準備**

### **1. パッケージを作成**

Xcode を起動し，**メニューバー -> File -> New -> Swift Package...** を選択。  

- Save as: 公開するライブラリの名称
- Tags: 任意
- Where: 保存先ディレクトリ

Source Control では **Create Git Repository on my Mac** にチェックを入れるか，手動で `git init` するかはお好みで。  
筆者はすでに `git init` 済みのディレクトリに保存したので Source Control はグレーアウトしてました。

### **2. パッケージの初期設定**

#### **Package.swift**

メタデータを記載するファイル。

#### **Sources/**

ライブラリのコードを格納するディレクトリ。

#### **Tests/**

ライブラリのテストコードを格納するディレクトリ。

### **3. コードを書く**

書きましょう。

外部からアクセス可能なクラスや関数には `open` や `public` 修飾子を忘れずに。

### **4. コードを書く**

書きましょう。

基本は Xcode プロジェクトと同じ。  
-> [[Xcode テスト環境を設定する]]



---
参考:  
[CocoaPodsでiOSのライブラリーを作ってみる](https://qiita.com/trantan/items/f3c107a2eeae0f1dcd64)  
[Swiftで自作ライブラリを公開する手順 - Qiita](https://qiita.com/jjjkkkjjj/items/727517263292ae7a3a87)
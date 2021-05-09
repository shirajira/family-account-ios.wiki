# **Xcode フォントを追加する**

公式ドキュメント:  
[Adding a Custom Font to Your App | Apple Developer Documentation](https://developer.apple.com/documentation/uikit/text_display_and_fonts/adding_a_custom_font_to_your_app)

>Your app isn't limited to the custom fonts provided by iOS. If your company has its own branded font, for example, you can use it in your app. Add the font file that contains your font to your app bundle, then use your font the same way you use any of the iOS-provided custom fonts.

追加していいよと書いてある。

## **注意事項**

フォントファイルは容量が大きいため，不必要なフォントは追加しないほうがよいでしょう。  
特に日本語を含むフォントには気をつけてください。（文字数が多いため，ファイル容量が大きくなりやすい）

また，フォントのライセンスについては各自でしっかり確認してください。

### **サポートされている形式**

- otf
- ttf

## **追加方法**

### **0. フォントを入手する**

略。

### **1. フォントをプロジェクトに登録する**

Xcode を開き，追加したいフォントを Project Navigator に D&D する。

ダイアログ内 **Destination: Copy items if needed** にはチェックを入れてください。

Interface Builder で直接指定するだけならここまでの設定でOK。  
コードでフォントを指定する場合，以降の手順が追加で必要。

### **2. Info.plist**

`Info.plist` を開き，以下のような記述を追加する。

```xml
<key>UIAppFonts</key>
<array>
    <string>CustomFont-Light.otf</string>
    <string>CustomFont-Bold.otf</string>
</array>
```

Property List 形式では **Fonts provided by application** という名前で表示される。

### **3. コードで指定する**

第一引数にはフォント名，第二引数にはフォントのサイズを指定する。

```swift
let font: UIFont? = UIFont(name: "CustomFont-Light", size: 14.0)
```

例によって，取得できない場合は `nil` が返るので Typo に注意。  
フォント名に拡張子は不要。  
また，フォントサイズは `CGFloat` 型で指定すること。

## **ストア公開時**

カスタムフォントをバンドルしたアプリを App Store に公開する場合，以下の設定を忘れないようにしてください。

**Apple Developer -> Certificates, Identifiers & Profiles -> Identifiers -> 当該 App ID -> Capabilities** まで進み，**Fonts** にチェックを入れること。
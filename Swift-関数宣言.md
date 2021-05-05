# **Swift 関数宣言**

## **基本**

```swift
// 引数と戻り値がある場合
func double(x: Int) -> Int {
    return x * 2
}

// 引数も戻り値もない場合
func sayHello() {
    print("Hello")
}
```

コールするときには引数ラベルが必要。

```swift
let result = double(x: 12)  // 24 will be returned.
```

## **ラベルの応用**

### **ラベルを省略する**

省略しても問題ないラベルの前に `_` を付与する。

```swift
func swap(_ v1: MyType, _ v2: MyType) {
    // ...
}
```

```swift
var data1: MyType = ...
var data2: MyType = ...

// 入れ替える
swap(data1, data2)
```

実質的にラベルに意味がない場合などに有用。  
省略しすぎると可読性を損なう恐れがあるので，用法用量を守って正しくお使いください。

### **ラベルに別名をつける**

ラベルの前に別名を付与する。  
以下の例では `on` が `object` の別名になっている。

```swift
func put(_ item: Food, on object: Furniture) {
    // ...
}
```

コールするときは `object` ではなく `on` を使う。

```swift
put(apple, on: table)
```

コールしたときに英文になるようにデザインすると，可読性がマシマシになる。

>Put an apple on the table.

みたいな。動作がイメージしやすいですね。

## **複数の戻り値**

少し変わったところでは，こんな実装もできる。

```swift
func getScreenSize() -> (width: CGFloat, height: CGFloat) {
    let width = ...
    let height = ...
    return (width, height)
}
```

コールするときは適当な変数に受けて，宣言時に命名したラベルでアクセスすればよい。

```swift
// スクリーンサイズを求める
let screen = getScreenSize()

// 面積を求める
let area = screen.width * screen.height
```

可読性に留意して活用すること。
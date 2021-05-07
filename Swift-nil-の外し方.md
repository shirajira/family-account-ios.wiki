# **Swift nil の外し方**

## **実装方法いろいろ**

### **if let**

最もスタンダードなやり方（だと思う）。

```swift
let user: User? = ...

if let unwrappedUser = user {
    // `nil` でないときの処理

    let name = unwrappedUser.name
}
```

`if` の中で使用できる `unwrappedUser` は非オプショナルである `User` であることが確定している。  
また，`else` を追加すれば `nil` だったときの処理も記述できる。

```swift
let user: User? = ...

if let unwrappedUser = user {
    // `nil` でないときの処理
} else {
    // `nil` だったときの処理
}
```

ちなみに，同名でもいける。

```swift
if let user = user {
    let name = user.name
}
```

### **guard let**

対象の変数が `nil` だったら処理を中断したいという場合によく使う。

```swift
let user: User? = ...

guard let unwrappedUser = user else {
    // `nil` だったときの処理
    return
}
// `nil` でないときの処理
let name = unwrappedUser.name
```

ルールとして，`guard` 内には `return` や `throw` を含める必要がある。

>'guard' body must not fall through, consider using a 'return' or 'throw' to exit the scope

### **!**

強制的に脱がす。「強制アンラップ」という。

```swift
let user: User? = ...

let name = user!.name
```

`user` が `nil` だった場合，プロセスが死ぬ。

### **?**

とりあえずそのまま使う。

```swift
let user: User? = ...

let name = user?.name
```

型推論により，`name` もオプショナル型となる。  
`user` が `nil` だった場合，`name` も `nil` となるが，プロセスは死なない。

### **??**

```swift
let user: User? = ...

let initialName = "Unknown"
let name = user?.name ?? initialName
```

もし `user?.name` が `nil` だったら `initialName` を代入する構文。  
`nil` でない場合は `user.name` が代入される。

ちなみに，三項演算子で置き換え可能。

```swift
let name = (user?.name != nil) ? user!.name : initialName
```

C/C++ 出身の人にとってはこっちのほうが馴染みがあるかもしれないが，Swift ではあまり見かけない。

---
参考:  
[【Swift】 Optional Value が nil の場合の処理方法 - Qiita](https://qiita.com/takutoki/items/321ab4686486f74bd039)
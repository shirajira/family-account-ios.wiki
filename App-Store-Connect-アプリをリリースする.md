# **App Store Connect アプリをリリースする**

## **概要**

開発したアプリは App Store を通じて全世界に配信することができる。

アプリの配信管理は App Store Connect から行う。  
[App Store Connect](https://appstoreconnect.apple.com/)

App Store Connect のリソースにアクセスするには **Apple Developer Program** に加入する必要がある。  
[Apple Developer Program - Apple Developer](https://developer.apple.com/jp/programs/)

年会費は日本円で 11,800 円＋消費税。  
赤字にならないようなビジネスモデルを考えましょう。

### **審査**

提出したアプリは Apple による一定の審査のあとに公開される。

アプリの審査はガイドラインに従って行われる。  
[App Store Review ガイドライン - Apple Developer](https://developer.apple.com/jp/app-store/review/guidelines/)

みなさんご存知の通り，審査は少々厳しい。  
審査対象は「App Store に掲載する情報すべて」であるため，アプリがバグなく動けばいいという問題でもない。

ただし，リジェクトされたとしても

>ガイドラインの〜に抵触しています。これを修正するには…

という具合に次の手順までしっかり案内してくれるので，結構親切。  
安心してどんどん提出しよう。

なお，一連のやりとりはすべて英語で行われる。  
英語苦手マンは要注意。

## **操作手順**

本稿では手動で審査に提出する方法について述べる。

### **0. 準備するもの**

- Apple Developer Program に登録済みの Apple ID
- 配信したいアプリのプロジェクト一式
- Xcode
- キーチェーンアクセス

また，App Store に掲載するアセットとして以下が必要になる。  
事前に準備しておくとスムースでしょう。

**アプリのアイコン**

サイズは 1024x1024 ピクセル。  
アプリの `Assets.xcassets` に登録の上，**Build Settings -> Asset Catalog App Icon Set Name** で指定する。  
透過 PNG とかはダメっぽい。

**アプリの説明に使用するスクリーンショット**

配信するプラットフォームごとに指定のサイズの画像を用意する。  
アプリのスクリーンショットをそのまま載せてもよいし，サイズが合っていればアプリの使用感が伝わるような装飾を加えてもよい。  
ただし，このスクリーンショットも審査の対象となることに注意。

**プライバシーポリシー**

アプリを介して収集されたユーザデータをどのように扱うのかを明記した Web ページ。  
Web ページの URL を記載しなければならないので準備に少々時間がかかる。  
筆者は，プライバシーポリシーを記載した HTML ファイルを AWS の S3 バケットに格納し，CloudFront 経由で公開している。

たとえユーザデータを収集しないアプリであっても提出必須。  
App Store はダウンロード数やクラッシュ数などの情報を取得しているし，メールでの問い合わせなどでユーザから何らかの情報を受け取ることもあるからである。

内容について細かい指摘はされないが，信用問題に関わるため虚偽の記述がないように注意してください。

**利用規約**

無料アプリでは任意だが，有料アプリやアプリ内課金を実装した無料アプリを配信する場合は必須。  
「有料契約はユーザとサービス提供者の間に結ばれる」ということを明記し，Apple は契約に関与していないことを明らかにする必要がある。

内容について細かい指摘はされないが，対ユーザとの契約になるので弁護士や法務部とよく相談して作成すること。

### **1. 証明書（Certificate）を作成する**

すでに作成済みの場合はスキップしてOK。  

キーチェーンアクセスを起動し，**メニューバー -> 証明書アシスタント -> 認証局に証明書を要求...** まで進む。  
証明書に関する情報の入力を求められるので，以下のように入力していく。

- ユーザのメールアドレス: 自分のメールアドレス
- 通称: 自分の名前またはニックネーム
- CA のメールアドレス: 空欄
- 要求の処理: ディスクに保存

次に Apple Developer にサインインし，**Certificates, Identifiers & Profiles -> Certificates -> Create a New Certificate** まで進む。  
いろいろな選択肢があるが，配信を目的とするのであれば **Software** の **Apple Distribution** または **iOS Distribution (App Store and Ad Hoc)** を選択する。  
とりあえず前者を選んでおけば問題ないが，Xcode が 11 未満の人は後者を選択すること。

次のページでは，先ほどディスクに保存した証明書をアップロードする。

その次のページでは正式な証明書がダウンロード可能になるので，任意のディレクトリに保存する。  
保存したらそのファイルをダブルクリックし，キーチェーンに登録しておいてください。

Expiration Date に記載の通り，有効期限は一年間である。  
一年後にはまた同様の手順で証明書を再作成する必要がある。

筆者は Apple Distribution の他に **Apple Development** の証明書も作成していたようである。  
活用されているのかは知らない。

### **2. App ID を作成する**

**Certificates, Identifiers & Profiles -> Identifiers -> Register a new identifier** まで進み，**App IDs** を選択する。  
次ページの **Select a type** は該当するほうを選択する。

**Register an App ID** では，これから公開するアプリの情報を入力していく。

- Description: アプリの概要を入力（管理用なのでなんでもいい）
- Bundle ID: Explicit を選択し，アプリの Bundle ID を入力

**Capabilities** には，そのアプリがどんな機能を有するかを明示的に指定する必要がある。  
実装しているのにチェックが入っていないなどが発覚するとリジェクトされる（かも）。

すべて入力したら **Register** で App ID を登録する。

### **3. Provisioning Profile を作成する**

**Certificates, Identifiers & Profiles -> Profiles -> Register a New Provisioning Profile** まで進み，**Distribution: App Store** を選択する。

次ページでは 2 で作成した App ID をプルダウンから選択する。  
さらにその次のページでは 1 で作成した Certificate を選択する。

最終ページでは Provisioning Profile Name を入力し，**Provisioning Profile** をダウンロードする。  
ダウンロードしたファイルをダブルクリックすれば Xcode と紐づけることができる。
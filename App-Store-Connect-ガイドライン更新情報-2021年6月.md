# **App Store Connect ガイドライン更新情報 2021年6月**

審査ガイドライン:  
[App Store Review Guidelines - Apple Developer](https://developer.apple.com/app-store/review/guidelines/)

## **はじめに**

WWDC21 にて iOS 15 の情報が解禁された。  
新しい OS の登場に際しアプリの審査基準となるガイドラインが一部変更されたため，その情報についてまとめる。

短時間でなんとなく理解するためにまとめており，正確な情報ではない恐れがあります。  
より詳細な情報をお求めの方は，ご自身で公式のリリースノートを読んでください。

公式リリースノート:  
[App Store Review Guideline updates now available - News - Apple Developer](https://developer.apple.com/news/?id=dovxb62h)

## **変更点**

### **1.1.4**

>“Hookup” apps that may include pornography or be used to facilitate prostitution will be rejected.

ポン引きアプリはダメだよ。

### **1.2.1**

>Added new guideline for creator content.

ユーザー生成コンテンツに関するガイドラインを追加したよ。

### **1.4.3 and 5.1.1(ix)**

>Addressed in-app sales from licensed and legal cannabis dispensaries.

認可された合法的な大麻販売店からのアプリ内販売に対応したよ。

### **1.7**

>Apps for reporting alleged criminal activity must involve local law enforcement, and can only be offered in countries where such involvement is active.

犯罪行為をチクるアプリは自治体と一緒にやってね。  
もちろん自治体が積極的じゃないとダメだよ。

### **2.3.1**

>Clarified that misleading marketing, whether it takes place inside or outside of the App Store, is grounds for removal from the App Store and the Apple Developer Program.

誤解を招くようなマーケティングをするアプリやデベロッパは削除されるから気をつけてね。

### **2.3.10**

>Simplified the rule on irrelevant information in app metadata.

無関係なメタデータに関するルールを簡素化したよ。

### **3.1.1**

>Clarified that digital gift cards can only be sold using in-app purchase, and that physical gift cards that are sold within an app and then mailed to customers may use payment methods other than in-app purchase.

デジタルギフトカードはアプリ内課金でのみ販売できるよ。  
郵送される物理的なギフトカードを販売する場合はアプリ内課金以外の決済方法も使えるよ。

### **3.1.2(a)**

>Expanded the guideline that allows cellular carrier apps to include music and video subscriptions in pre-defined bundles attached to data plans to clarify that carrier apps can include other kinds of subscriptions, so long as in-app purchase is supported for new users and the carrier provides a mechanism for customers to revert to an in-app purchase subscription after the bundled service expires or terminates.

携帯会社が提供する音楽や動画配信サブスクの支払いのルールに関するアップデート。  
長ったらしいのでちゃんと読んでないが，おそらく緩和の方向で調整された様子。

### **3.1.3**

>Clarified the email communication policy for apps that are permitted to use purchase methods other than in-app purchase.

アプリ内課金以外の課金が許可されているアプリの，メールによるコミュニケーションポリシーを明確にしたよ。

### **4.2**

>Clarified that apps that do not provide adequate utility may not be accepted on the App Store.

ゴミアプリは受け入れないよ。

### **4.3**

>Added drinking game apps as a saturated category.

飽和カテゴリに飲酒ゲームを追加したよ。（今後は却下するね）

### **4.7**

>Reformatted by adding 4.7.1 and 4.7.2 for clarity.

4.7 をわかりやすくするために 4.7.1 と 4.7.2 を新設したよ。  
ちなみに 4.7 は HTML5 ゲームや Bot などに関するガイドライン。

### **5.1.1(v)**

>Apps supporting account creation must also offer account deletion.

アカウントが作成できるアプリはアカウントの削除もサポートしてね。

### **5.6 and 5.6.1 – 5.6.4**

>Expanded the Developer Code of Conduct to address additional developer trust and safety issues. New rules in this section require developer identity information to be accurate and up to date; make clear that manipulating any element of the App Store experience such as reviews and charts is not permitted; and that excessive customer reports about concerns with an app may be a factor in deciding whether the developer is complying with the Code of Conduct.

デベロッパ行動規範を拡張したよ。

## **所感**

完全新規のルールは 1.7 くらいで，あとはガイドラインが明確化されたというアップデートになっている。  
審査に苦労していない人にとっては特に影響のない変更かと思います。

みなさまのアプリが 4.2 でリジェクトされないことを願います。
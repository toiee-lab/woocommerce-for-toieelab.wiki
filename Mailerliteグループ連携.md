Mailerlite グループ連携機能を利用すると、商品購入やユーザー登録時に「Mailerlite」にユーザー情報を送信し、登録します。

# 前提

## Mailerlite 公式プラグイン

[Mailerlite](https://www.mailerlite.com) が、[公式プラグイン](https://ja.wordpress.org/plugins/woo-mailerlite/)をリリースしています。このプラグインと併用して利用することをお勧めします。

公式プラグインは、リリース後しばらくは、以下のような機能のみでした。

- 購入総金額のデータをMailerliteに保存
- もっとも最近の購入金額を保存
- もっとも最近の購入日時を保存

その後、バージョンアップが行われ、「購入商品」を記録できるようになりました。その結果、WooCommerce for toiee Lab で連携しなくても、購入した商品に合わせて「メールオートメーション」や「ニュースレター」を配信することができます。どのような機能が使えるか？などは、公式サイトでご覧ください。

- [Mailerlite公式サイト](https://www.mailerlite.com/search?q=woocommerce&hPP=5&idx=default&p=0)
- [ビデオチュートリアル](https://www.mailerlite.com/video-tutorials/woocommerce-updates) これを見れば使い方がわかります
- [大幅なアップデートのお知らせ 2019/2/5](https://www.mailerlite.com/blog/mailerlite-plugin-for-woocommerce)
- [カゴ落ちメール 2019/5/21](https://www.mailerlite.com/blog/abandoned-cart-emails-for-shopify-and-woocommerce-are-live)

## この機能を使うシーン

- 会員登録したユーザーを「全員、Mailerliteの特定のグループ」に登録したい場合
- バリエーション毎に違うグループを設定したい場合
- 定期購読による連携（無効になったらグループから削除）


# 利用方法

## 初期設定

「Mailerlite API Key」を設定します。Mailerliteの公式プラグインとは別に設定が必要です。

- WooCommerce > 設定 > 連携タブ > Mailerliteグループ・サブタブ を開く
<img width="1101" alt="スクリーンショット 2019-07-11 6 56 46" src="https://user-images.githubusercontent.com/7563975/61008044-6a50ee00-a3a9-11e9-98b2-7521fc91fd7a.png">

- APIキーを取得し、設定する
https://app.mailerlite.com/integrations/api/

## 既存顧客のデータを同期する

商品 > Mailerlite連携 を開きます。

### グループの更新

Mailerliteのグループを新規に作成した場合は、ここで更新ボタンを押して「グループリスト」を取得します。最終更新日などをチェックして、適宜、更新してください。自動では行われません。

### デフォルトグループ（新規ユーザーが登録される）の設定

WooCommerceの会員登録（WordPressのユーザー登録）時に、自動でMailerliteに登録します。その際、どのグループに登録するか？を選択することができます。

**Mailerlite公式プラグインは、購入者のみを指定したグループに登録します** 。"WooCommerce - Mailerlite" (Mailerlite公式プラグイン) では、「購入者のユーザー登録」が行われます。タイミングは「WooCommerceで何か買い物をする」か「WooCommerceでユーザー登録」した場合です。設定場所は "管理画面 > WooCommerce > 設定 > 連携タブ > Mailerliteサブタブ" です。

公式プラグインと WooCommerce for toiee Labで指定するものを「同じにしておく」ことをお勧めします。

![設定場所](https://user-images.githubusercontent.com/7563975/60475553-d6996680-9cb2-11e9-94dd-cfdf4aefe999.png)


### 既存ユーザーの同期

既存の購入者や、グループを同期できます。

- 顧客リスト同期 : 現在、WordPress内にあるユーザーを全てMailerliteに「新しいグループ（import ...日付...)」を作って登録します。メインのグループに追加したい時は、Mailerliteで作業してください
- 商品別同期 : 商品を選んで、その購入者を紐づけられたグループに登録します
- すべて同期 : 商品を一つ一つチェックし、グループ設定されている商品の購入者を、それぞれのグループに登録します

<img width="1385" alt="スクリーンショット 2019-07-11 10 04 22" src="https://user-images.githubusercontent.com/7563975/61014603-47333800-a3c3-11e9-80be-5b2d229bc007.png">


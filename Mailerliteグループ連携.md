Mailerlite グループ連携機能を利用すると、商品購入やユーザー登録時に「Mailerlite」にユーザー情報を送信し、登録します。

## 前提

### Mailerlite 公式プラグイン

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

### このプラグインの機能を使うシーン

- バリエーション毎に違うグループを設定したい場合
- 定期購読


### デフォルトグループ連携

"WooCommerce - Mailerlite" (Mailerlite公式プラグイン) では、「購入者のユーザー登録」が行われます。タイミングは「WooCommerceで何か買い物をする」か「WooCommerceでユーザー登録」した場合です。設定場所は "管理画面 > WooCommerce > 設定 > 連携タブ > Mailerliteサブタブ" です。

![設定場所](https://user-images.githubusercontent.com/7563975/60475553-d6996680-9cb2-11e9-94dd-cfdf4aefe999.png)

Mailerliteグループ連携でAPIキーを設定した場合、公式Mailerliteプラグインの設定を参照して、「WordPressにユーザー登録」した時点で、Mailerliteに登録します。

![ソースコード](https://user-images.githubusercontent.com/7563975/60475620-3263ef80-9cb3-11e9-982e-5327d97300f5.png)

![ソースコード](https://user-images.githubusercontent.com/7563975/60475658-6e975000-9cb3-11e9-942b-f6850ffa24ef.png)


## 利用方法

- 事前にグループを作成し、同期しておきます
- 商品の編集画面にて選択します
- 更新します





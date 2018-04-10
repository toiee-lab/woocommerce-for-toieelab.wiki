## 概要

WooCommerce の商品と連動して「ページの閲覧制限」を行うためのシンプルなプラグインです。

現在、連携できるものは以下の通りです。

- プロダクト（通常の商品）
- バリエーションプロダクト
- メンバーシップ（WooCommerce Membership）
- サブスクリプション (WooCommerce Subscription)

## 情報

- [[設定方法]]
- [[閲覧制限の仕方]]
- [[関連する記事の一覧表示]]



### 関連記事表示

購入している「記事一覧」を作成することができる(ulで出力)。

```
[wc-restrict-list cat="category slug"]
```

例えば、

```
## 購入している「といリブ」一覧

[wc-restrict-list cat="toieelib"]
```

のように使う。


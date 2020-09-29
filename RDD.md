# 要件定義 (Requirement Definition Document)

## 機能一覧

### ユーザー側
- ユーザー認証
  - サブスクプラン
- 商品
  - 登録/更新
    - タグ付け
    - 公開範囲(公開/非公開)
  - 詳細
    - いいね
    - コメント
  - 削除
  - 一覧/検索(TOP)
  - 処分する
    - 邪魔/使わないっていう動機 -> 手放す、あげる、譲る、寄付
    - もらえる、譲り受ける、おごられる、プレゼント(をもらう)、引き取る、
  - 購入
- フォロー/フォロワー
  - 承認
- アバウトページ
- メッセージ
- 通知
  - いいね/コメント/フォロー/メッセージ
- お問い合わせ(管理者への)

### 管理者側
- ジャンル登録
  - ジャンル
- ユーザー管理
- 商品管理
- タグ管理

---

## テーブル一覧
- users
- user_subscription_maps
- subscriptions
- relationships
- genres
  - 多階層考慮する
- items
- item_images
  - 動画どうする？（エンコードとかあるから余裕があったら
- tags
- item_tag_maps
- likes
- comments
- rooms
- room_users
- messages
- notifications
- admins
- inquiries
- orders(もみます)


---

EOF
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
    - 評価(タダなんだから、評価例のサンプルを書いておいた方が良い気がする。状態悪いのとかしょうがないだろうし)
- フォロー/フォロワー
  - 承認
- アバウトページ
- メッセージ
- 通知
  - いいね/コメント/フォロー/メッセージ
- お問い合わせ(管理者への)

### 管理者側
- ジャンル登録
  - 多階層
- ユーザー管理
- 商品管理
- タグ管理

---

## テーブル一覧
- users
- user_subscription_maps(優先度低い)
- subscriptions(優先度低い)
- relationships
- genres: 商品ジャンル
  - genre_trees: ジャンルツリー
- statuses: 商品状態
- items
- item_images: 商品画像
  - エンコードとかあるけど動画どうする？(優先度低い)
- tags: タグ
- item_tag_maps: 商品タグマッピング
- likes
- comments
- rooms: メッセージ用のルーム
- room_users
- messages
- notifications: 通知
- admins
- inquiries: お問い合わせ
- orders(もみます)


---

EOF

URL | 説明 | 画像 | 補足
-- | -- | -- | --
`/` | ローディング画面 | <img src="https://user-images.githubusercontent.com/38308823/110893527-83a5fc80-8339-11eb-9c05-da993a4cd12c.png" width="300px"/> | ログイン済みの場合は`/lending`にリダイレクト
`/lending` | かしかり記録画面 [*1](#1) | <img src="https://user-images.githubusercontent.com/38308823/110893450-5d805c80-8339-11eb-98bc-0430cc85ab07.png" width="300px"/> | デフォルトで表示する画面。フィルター可能
`/lending?mode=return` | 返却選択画面 [*1](#1) | <img src="https://user-images.githubusercontent.com/38308823/110893419-4ccfe680-8339-11eb-8465-432054e1ddb0.png" width="300px"/> |  
`/lending/create` | 貸し出し登録画面 | <img src="https://user-images.githubusercontent.com/38308823/110893020-8a803f80-8338-11eb-9767-0ca7516743fa.png" width="300px"/> |  
`/borrowing/link` | 貸し出し紐付け画面 | <img src="https://user-images.githubusercontent.com/38308823/110893684-cbc51f00-8339-11eb-888e-615411faf2c5.png" width="300px"/> | 紐付け完了後`/lending`にリダイレクト
`/want-to-borrow` | 借りたいものリスト一覧画面 | <img src="https://user-images.githubusercontent.com/38308823/110893210-e0ed7e00-8338-11eb-8875-afcb93403d30.png" width="300px"/> | 借りたいものリストへの追加もこの画面
`/timeline` | みんなの借りたいものリストを見る画面 | <img src="https://user-images.githubusercontent.com/38308823/110893237-ea76e600-8338-11eb-9d51-fbdcd007304e.png" width="300px"/> |  
`/404` | 404画面（エラー画面） | <img src="https://user-images.githubusercontent.com/38308823/110893586-9caead80-8339-11eb-9eee-acf63e3115f5.png" width="300px"/> | 存在しないURLへのアクセスはここにリダイレクト。他のエラー発生時もここにリダイレクトしてるものあり
`/how-to` | 使い方説明画面 | <img src="https://user-images.githubusercontent.com/38308823/110893852-23fc2100-833a-11eb-8ce1-85b355fb316a.png" width="300px"/> |  
`/privacy` | プライバシーポリシー | <img src="https://user-images.githubusercontent.com/38308823/110893793-016a0800-833a-11eb-93fb-5bddc03f8529.png" width="300px"/> | とりまページだけ用意した
`/termsOfUse` | 利用規約 | <img src="https://user-images.githubusercontent.com/38308823/110893754-eeefce80-8339-11eb-8758-195fd7909fb4.png" width="300px"/> | とりまページだけ用意した

<h3 id="1">/lending のパラメータについて</h3>

- `mode=return`をつけると、返却登録画面になります
- `filter={all / lending / borrowing}`をつけると、全表示（`all`）、貸しているもののみ表示（`lending`）、借りているもののみ表示（`borrowing`）のフィルターを適用できます
- `modal={lendingId}`をつけると、貸し出しに関するモーダルを表示できます。（貸しているものの場合は返却登録ダイアログ、借りているものの場合は詳細表示ダイアログが表示）

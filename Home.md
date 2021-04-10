# 機能
## must  
### ログイン/ログアウト （Google or email/password）  
Google OAuth
/login POST  
/logout POST  

### ユーザー情報取得
/user GET  
/user/:id GET  

~~### 店舗位置情報登録(g map api)~~  
~~Google Map API~~
~~/geoloaction/store/:id POST~~
### 店舗情報登録/取得  
Google Map APIの情報をAPIに送る  
APIでは存在チェックをして重複が発生しないようにする  
位置情報含む  
/store POST  
/store GET  
/store/:id GET  
### レビュー登録/取得
/review POST  
/review/store/:id GET  
~~/review/user/:id GET~~  
store_id  
user_id  
~~### 周辺飲食店店舗取得~~
~~- 自分の現在地の周辺店舗情報の取得~~

--- 

できたら

### 閲覧回数表示  
### ポイント登録/取得  
### 周辺飲食店店舗取得  
- ポイントを付加する時（すれ違い）の店舗情報取得
ポイント登録機能に依存するので
APIから周辺情報を返す（座標・住所などを送って）
### レビュー閲覧権限
ポイント登録機能に依存するので
~~### ユーザー情報登録~~



# 機能
## must  
### ログイン/ログアウト （Google or email/password）  
Google OAuth  
/auth/google GET  
/logout GET  

### ユーザー情報取得
/api/user GET  
/api/user/:id GET  

### ユーザー情報更新
/api/user POST
```typescript
type Request = {
  id: string
  name: string
  description: string
  tags: string[]
  picture: string
}
type Response = {
  id: string
  name: string
  email: string
  picture: string
  tags: string[]
  description: string
}
```

~~### 店舗位置情報登録(g map api)~~  
~~Google Map API~~
~~/geoloaction/store/:id POST~~
### 店舗情報登録/取得  
Google Map APIの情報をAPIに送る  
APIでは存在チェックをして重複が発生しないようにする  
位置情報含む  
/api/store POST  
```typescript
type StoreRequest = {
  latitude: number
  longitude: number
  name: string
}
```
/api/store GET  
/api/store/:id GET  
### レビュー登録/取得
/api/review?store_id=<店舗ID> GET
```typescript
type Response = {
  data: Review[]
}
type Review = {
  id: string
  content: string
  store: Store
  user: User
}
```
店舗IDはすでにフロントに返している想定です  
/api/review POST 
```typescript
type ReviewRequest = {
  user_id: string
  store_id: string
  content: string
}
``` 
/api/review/store/:id GET  
~~/review/user/:id GET~~  
store_id  
user_id  
### 周辺飲食店店舗取得
- 自分の現在地の周辺店舗情報の取得
/api/nearby?latitude=<緯度>&longitude=<経度> GET
```typescript
type Response = {
  data: Restaurant[]
}
type Restaurant = {
  latitude: number
  longitude: number
  phone_number: 050-5486-2829
  name: "ロマーノ 五反田"
  rating: 4
  address: "品川区西五反田１丁目５−１"
}
```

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



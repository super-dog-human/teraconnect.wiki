# API

## ユーザーアカウント
- GET /users/:id 🔐
  - ユーザー取得
- GET /users/me 🔐
  - ユーザー取得（自身）
- POST /users 🔐
  - ユーザー新規作成
- PATCH /users 🔐
  - ユーザー編集（自身）
- DELETE /users 🔐
  - ユーザー削除（自身）

## 授業作成
- GET /categories
  - カテゴリの取得
- GET /graphics 🔐
  - 画像GET用の署名URL取得
- POST /graphics 🔐
  - 画像PUT用の署名URL取得
- GET /avatars 🔐
  - アバターの取得
- POST /avatars 🔐
  - アバターの新規作成
- POST /lessons 🔐
  - 授業の新規作成

## 授業編集
- GET /lessons/:id?for_authoring=true 🔐
  - 授業の取得
- POST /lessons/ 🔐
  - 授業の作成
- PATCH /lessons/:id 🔐
  - 授業の更新
- DELETE /lessons/:id 🔐
  - 授業の削除
- GET /lessons/:id/materials 🔐
  - 授業素材の取得
- POST /lessons/:id/materials 🔐
  - 授業素材の作成
- PUT /lessons/:id/materials 🔐
  - 授業素材の更新
- GET /lessons/:id/raw_voice_texts 🔐
  - 文字起こしの取得
- PUT /lessons/:id/packs 🔐
  - 授業の公開

## 授業再生
- GET /lessons
  - 授業の検索
- GET /lessons/:id
  - 授業の取得

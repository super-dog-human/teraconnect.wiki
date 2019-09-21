# API

## ユーザーアカウント
- GET /users/:id 🔐
  - ユーザー取得
- GET /users/me 🔐
  - ユーザー取得（自身）
- POST /user 🔐
  - ユーザー新規作成
- PATCH /user 🔐
  - ユーザー編集
- DELETE /user 🔐
  - ユーザー削除（自身）

## 授業　（作成時）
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

## 授業（編集時）
- ?
  - 授業の取得
- GET /lessons/:id/raw_voice_texts 🔐
  - 文字起こしの取得
- ?
  - 授業の更新
- PUT /lessons/:id/packs 🔐
  - 授業の公開
- DELETE /lessons/:id 🔐
  - 授業の削除

## 授業の再生
- GET /lessons
  - 授業の検索
- GET /lessons/:id
  - 授業の取得

# [QuickDBD](https://app.quickdatabasediagrams.com/)用のコード
このコードを入力すれば、簡単に今回のプロジェクトのER図がかけます。  
タイムスタンプは省略しています。
``` QuickDBD
User
-----
id PK int
name string unique
email string unique
email_verified_at datetime nullable
password string
rememberToken string

Image
-
id PK int
UserId int FK >0- User.id
FilePath string
Title string INDEX
Description text nullable

ImageComment
-
id PK int
UserId int FK >0- User.id
ImageId int FK >0- Image.id
Comment string

Video
-
id PK int
UserId int FK >0- User.id
Url string
Title string INDEX
Description text nullable

VideoComment
-
id PK int
UserId int FK >0- User.id
VideoId int FK >0- Video.id
Comment string

Contents
-
id PK int
UserId int FK >0- User.id
ContentId int
CategoryId int
CreatedAt datetime

```
# Image Uploader

画像・動画の投稿が可能なサーバーを簡単に構築可能なシステムです。  
以下の機能が利用できます。
- 画像のアップロード
- URLを指定しての画像投稿
- Youtube動画の投稿

## 前提条件
Laravel Sailを用いる場合
- Docker 20.10.17
- Docker Compose 2.10.2

Laravel Sailを用いない場合
- PHP 8.1
- MySQL 8.0
- redis stable

## 環境構築方法
Laravel Sailを用いる場合は[こちら](https://zenn.dev/na9/articles/e5d70c156ea141)を参考にしてください。  
Laravel Sailを用いない場合、
``` bash
$ cp .env.default .env
$ # edit .env file
$ php artisan serve
```
でサーバーを動かすことができます。

## アプリケーション構築方法
以下のコマンドを全て実行してください。Laravel Sailを用いる場合は、`php`を`sail`と読み替えてください。
``` bash
$ php artisan migrate
```
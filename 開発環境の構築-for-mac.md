
> ⚠　 現在この問題は検証中です。
>
> 　　　手順通りに勧めてもうまく動作しない可能性があります。

## Docker Desktopのインストール
[https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

## Homebrewをインストール
https://brew.sh/index_ja

## Homebrewを利用してComposer、npm、nのインストール
```sh
brew install composer
sudo mv composer.phar /usr/local/bin/composer

brew install n
sudo n latest

これいるか検証中
npm install -g npm
```

## リポジトリをクローンする
任意のディレクトリで実行する
```sh
git clone https://github.com/SymbaX/symbax
```

## .envを作成する
`.env.example`ファイルをコピーし名前を`.env`に変更する

## Composer installする
```sh
composer install
```

## Laravel Sailをバックグラウンド起動する。
```sh
./vendor/bin/sail up -d
```

## Laravel Viteをインストール
```sh
npm install vite --save-dev
```

## Laravel Viteを起動する
```sh
sudo npm run build
```

## シンボリックリンクを設定する
```sh
./vendor/bin/sail php artisan storage:link
```

## DBをマイグレーションする
```sh
./vendor/bin/sail artisan migrate
```

## 初期データを反映する
```sh
./vendor/bin/sail artisan db:seed
```

## ダミーデータを追加する（任意）
[Google Drive](https://drive.google.com/file/d/17ADJI5-8VirJjow-H6qBD4VQ3V-kFK_y/view?usp=drive_link)のダミーデータを
解凍して`storage/app/public/events`に配置する。

```sh
./vendor/bin/sail php artisan db:seed --class UsersTableSeeder
./vendor/bin/sail php artisan db:seed --class SampleEventsTableSeeder
```

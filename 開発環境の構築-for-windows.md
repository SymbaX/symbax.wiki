
> ⚠　 現在この問題は検証中です。
>
> 　　　手順通りに勧めてもうまく動作しない可能性があります。

## Docker Desktopのインストール
[https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

## Ubuntuのインストール
Microsoft Storeで「Ubuntu」と検索しインストール。
![ubu](https://github.com/SymbaX/symbax/assets/33868170/1a1ae55a-9063-4ded-8aa9-7e169295fafd)

・<br/>
・<br/>
・<br/>
**Ubuntu terminalで以下のコマンドを実行**
## php-curl、php-xmlのインストール
```sh
sudo apt-get install php-curl
sudo apt-get install php-xml
```

## php.iniの編集
編集しなくても進めそう？

## Composer、npm、nのインストール
```sh
sudo apt install composer
sudo apt install npm

sudo npm install -g n
n latest
hash -r
```

## プロジェクトを格納するディレクトリを作成する
```sh
cd /
cd home/[USERNAME]/
mkdir project
cd project
```
エクスプローラー上だとここ
![project](https://github.com/SymbaX/symbax/assets/33868170/1082c5f4-0eb2-4a29-afab-f4abb75da34e)

## リポジトリをクローンする
```sh
git clone https://github.com/SymbaX/symbax
cd symbax
```

## VSCodeでディレクトリを開く
VSCodeの拡張機能「WSL」をインストール
`Ctrl` + `Shift` + `p`でコマンドを表示、`wsl`と入力
「WSLでフォルダを開く」を選択する

## .envを作成する
`.env.example`ファイルをコピーし名前を`.env`に変更する

## Composer installする
```sh
composer install
```

## 権限を与える
```sh
chmod -R 777 .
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
npm run build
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

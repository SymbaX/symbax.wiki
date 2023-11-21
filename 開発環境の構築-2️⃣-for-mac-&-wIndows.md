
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
※`database/seeders/DatabaseSeeder.php`に記載されているSeederが実行される

## 追加データを反映する
```sh
./vendor/bin/sail php artisan db:seed --class  EventCategoriesSeeder
```

## ダミーデータを追加する（任意）
> [!NOTE]  
> これは開発用のサンプルデータです。必要ない方は飛ばしてください。

[Google Drive](https://drive.google.com/file/d/17ADJI5-8VirJjow-H6qBD4VQ3V-kFK_y/view?usp=drive_link)のダミーデータを
解凍して`storage/app/public/events`に配置する。

```sh
./vendor/bin/sail php artisan db:seed --class UsersTableSeeder
./vendor/bin/sail php artisan db:seed --class SampleEventsTableSeeder
```

# Laravel9 Vue3 環境構築手順(docker)				

## 構成

![スクリーンショット 2022-07-04 17 06 04](https://user-images.githubusercontent.com/97079563/177110589-ebb89fd3-7b22-4a97-99e7-3808501802c5.jpg)


## 1. docker
		
### 1-1. docker-compose.ymlファイルの作成
```php
version: '3.9'

services:
  php:
    container_name: php
    build: docker/php
    volumes:
      - ./../../server:/var/www:cached

  node:
    container_name: node
    build: docker/node
    volumes:
      - ./../../server:/project:cached
    tty: true
#    command: bash -c "
#      npm install;
#      npm run watch;
#      "

  nginx:
    image: nginx
    container_name: nginx
    ports:
      - 80:80
    volumes:
      - ./../../server:/var/www:cached
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf:cached
    depends_on:
      - php
      - node

  mysql:
　　　　　　　　# M1macを使用している場合のみ追加
    # platform: linux/amd64 
    build: docker/mysql
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: sample
      TZ: 'Asia/Tokyo'
    command: mysqld --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
    restart: on-failure
    volumes:
      - mysql:/var/lib/mysql:cached
      - ./docker/mysql/sql:/docker-entrypoint-initdb.d:cached
    ports:
      - 3306:3306

    volumes:
      mysql:
```
PHP設定ファイルを作成する

```php
php.ini
zend.exception_ignore_args = off
expose_php = on
max_execution_time = 60
max_input_vars = 1000
upload_max_filesize = 64M
post_max_size = 128M
memory_limit = 256M
error_reporting = E_ALL
display_errors = on
display_startup_errors = on
log_errors = on
error_log = /dev/stderr
default_charset = UTF-8

[Date]
date.timezone = "Asia/Tokyo"
[mbstring]
mbstring.language = "Japanese"
```

### 1-2. PHP
phpコンテナ構築時に使われるDockerfileを作成する。

```php
FROM php:8.0-fpm
COPY php.ini /usr/local/etc/php/

RUN apt-get update \
    && apt-get install -y zlib1g-dev libzip-dev mariadb-client libpng-dev unzip
RUN docker-php-ext-install zip pdo_mysql gd

#Composer install
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer
ENV COMPOSER_ALLOW_SUPERUSER 1
ENV COMPOSER_HOME /composer
ENV PATH $PATH:/composer/vendor/bin

WORKDIR /var/www

RUN composer global require "laravel/installer"
```

### 1-3. nginx
設定ファイル作成
nginxの設定ファイルの作成。

```php
default.conf
server {
  listen 80;

  root  /var/www/public;
  index index.php;

  location / {
    try_files $uri $uri/ /index.php$is_args$args;
  }

  location ~ \.php$ {
    fastcgi_split_path_info ^(.+\.php)(/.+)$;
    fastcgi_pass   php:9000;
    fastcgi_index  index.php;

    include        fastcgi_params;
    fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_param  PATH_INFO $fastcgi_path_info;
  }
}
```

### 1-4. MySQL

```php
FROM mysql:8
COPY my.cnf /etc/mysql/conf.d/
RUN chmod 644 /etc/mysql/conf.d/my.cnf
```

#### 設定ファイル
`my.cnf`

```php
[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci
[client]
default-character-set=utf8mb4
```

#### SQL
create-database.sqlでデータベースを作成するSQLを用意する。

```sql
CREATE DATABASE IF NOT EXISTS sample
CREATE DATABASE IF NOT EXISTS sample_test
```

### 1-5. Node
```php
FROM node:16.0.0
WORKDIR /project

RUN npm install -g agentkeepalive --save
RUN npm install -g npm@8.4.0
RUN npm cache clean -f
```

### 1-6. Docker起動

`$ cd environment/development`

`$ docker-compose up -d`

## 2. Laravel			
### 2-1. プロジェクト作成
コンテナに入り、Laravelプロジェクトを作成する。

`$ cd environment/development`

`$ docker-compose exec php bash`

#### Laravelプロジェクト作成(9系を指定する)
`composer create-project "laravel/laravel=9.*"`

### 2-2. 動作確認
`localhost`にアクセスして下記の通りlaravelの画面が表示されていれば完了。
![スクリーンショット 2022-07-05 13 48 18](https://user-images.githubusercontent.com/97079563/177262689-adff3c43-42f4-4c42-ab5d-35f44b6a3ce9.jpg)



## 3. MySQL

### 3-1. .env設定
MySQLコンテナ及びデータベースへの接続情報を.envに記載する。

```php
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=sample
DB_USERNAME=root
DB_PASSWORD=root
```

### 3-2. マイグレーションの実行

`$ cd environment/development`

`$ docker-compose exec php bash`
`$ cd laravel`
#### マイグレーションの実行
`root@de1e51270b2b:/var/www/laravel# php artisan migrate`

## 参考サイト
[DockerでLaravel-Mix(Laravel8×Vue3)環境構築](https://qiita.com/A-Kira/items/6849c54ae6f6df884ade)

## 4. Vue
### 4-1. vueをインストール
`$ cd environment/development`

`$ docker-compose exec node bash`

`npm install vue@next vue-loader@next @vue/compiler-sfc`

### 4-2. package.jsonを書き換える

`package.json`
```php
{
    "private": true,
    "scripts": {
        "dev": "vite",
        "build": "vite build"
    },
    "devDependencies": {
        "@vitejs/plugin-vue": "^2.2.4",
        "axios": "^0.25",
        "lodash": "^4.17.19",
        "postcss": "^8.1.14",
        "vite": "^2.8.6",
        "vite-plugin-laravel": "^0.2.0-beta.9"
    }
}
```

テンプレートからViteのJavaScriptにアクセスできるようにする。

`resources/views/welcome.blade.php`
```php
    <div id="app"></div>
      @vite
    </body>
</html>
```
### 4-3. vite.config.jsを修正
※ laravel9以前はwebpack.min.jsがデフォルトでインストールされていたがlaravel9では`vite.config.js`がインストールされるようになった。

`vite.config.js`
```php
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import laravel from 'vite-plugin-laravel'

export default defineConfig({
    plugins: [
        vue(),
        laravel()
    ]
})
```

### 4-4. Vueコンポーネントをつくる

`resources/js/app.js`
```javascript
import './bootstrap'

import { createApp } from 'vue'

import App from './vue/App.vue'
createApp(App).mount('#app')
resources/js/vue/App.vue

<script setup>

  import { ref } from 'vue'

  const count = ref(0)
  const addCount = () => {

    count.value++

  }

</script>

<template>
  <button @click="addCount">{{ count }} 回クリックしました！</button>
</template>
```

## 5. テーブル作成クエリ
※ マイグレーションがうまくいかないため、直接sqlを流す

# Laravel9 Vue3 環境構築手順(docker)				

## 構成

![スクリーンショット 2022-07-04 17 06 04](https://user-images.githubusercontent.com/97079563/177110589-ebb89fd3-7b22-4a97-99e7-3808501802c5.jpg)


## docker周りの環境構築				
		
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

### 1-2. PHP
Dockerfile作成
phpコンテナ構築時に使われるDockerfileを作成する。

```php

Dockerfile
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
Dockerfile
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
Dockerfile
FROM node:16.0.0
WORKDIR /project

RUN npm install -g agentkeepalive --save
RUN npm install -g npm@8.4.0
RUN npm cache clean -f
```

### 1-6. Docker起動

$ cd environment/development
$ docker-compose up -d

## 2. Laravel			
### 2-1. プロジェクト作成
コンテナに入り、Laravelプロジェクトを作成する。

`$ cd environment/development`

`$ docker-compose exec php bash`

#### Laravelプロジェクト作成(9系を指定する)
composer create-project "laravel/laravel=9.*"

### 2-2. 動作確認
`localhost`にアクセスして下記のlaravelの画面が表示されていれば完了。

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
#### マイグレーションの実行
`root@de1e51270b2b:/var/www# php artisan migrate`


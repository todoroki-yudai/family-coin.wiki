# Init install

## init

```
# apt-get update
```

## swap

```
# mkdir /var/swap
# dd if=/dev/zero of=/var/swap/swap0 bs=1M count=2048
# chmod 600 /var/swap/swap0
# mkswap /var/swap/swap0
# swapon /var/swap/swap0
# echo '/var/swap/swap0 swap swap defaults 0 0' >> /etc/fstab
# mkdir /root/.ssh
# vi /root/.ssh/authorized_keys
-----
事前に作成したpublic keyを入れる
-----
# chmod -R 600 /root/.ssh
```

## time

```
# timedatectl set-timezone Asia/Tokyo
```

## node

```
# apt-get install -y nodejs npm
# npm cache clean
# npm install n -g
# n stable
# node -v
v9.4.0
```

## nginx

```
# apt-get install -y nginx
```

## mysql

```
# apt-get install -y mysql-server mysql-client
```

## git clone

```
# git clone https://github.com/todoroki-yudai/family-coin.git
# cd family-coin
# git submodule update -i
```

## api 

```
# cd /root/family-coin/coin-api && npm install
```

## application 

```
# cd /root/family-coin/coin-app/vue-element-admin
# npm install
# ln -s /var/www/html /root/family-coin/coin-app/vue-element-admin/dist
# npm run build:prod
```

## phpmyadmin

```
# apt-get install php php-fpm php7.0-mysql php-gettext php-common php-mbstring php7.0-mbstring
# mkdir /var/www/phpmyadmin-family.peace-coin.org
# chmod +x /var/www/phpmyadmin-family.peace-coin.org/test.php
# wget https://files.phpmyadmin.net/phpMyAdmin/4.7.7/phpMyAdmin-4.7.7-all-languages.zip
# apt install -y unzip
# unzip phpMyAdmin-4.7.7-all-languages.zip
# mv phpMyAdmin-4.7.7-all-languages /var/www/phpmyadmin-family.peace-coin.org
# chmod +x -R /var/www/phpmyadmin-family.peace-coin.org
```

## basic認証

```
# apt-get install apache2-utils
# htpasswd -c /etc/nginx/.htpasswd peace-coin
New password:
Re-type new password:
Adding password for user peace-coin
# vi /etc/nginx/sites-available/default
-----
server {
	listen 80;
	listen [::]:80;

	server_name phpmyadmin-family.peace-coin.org;

	root /var/www/phpmyadmin-family.peace-coin.org;
	index index.php;

	location ~ \.php$ {
		try_files $uri =404;
		fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
		fastcgi_index index.php;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
		include fastcgi_params;
	}
}
-----
# systemctl stop nginx.service
# systemctl start nginx.service
```

## hosts

```
# vi /etc/hosts
-----
 :
127.0.0.1 mysql  # add this line
-----
```

# Deply

## api

```
# cd /root/family-coin
# git pull origin master
# pm2 reload all
```

## application

```
# cd /root/family-coin/coin-app/vue-element-admin
# git pull origin master
# npm run build:prod
```


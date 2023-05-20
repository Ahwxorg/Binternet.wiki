# Ways to install

I currently "only" have a "normal" way of installing this, and do not use Docker for anything. I also do not plan on officially supporting Docker, but if a lot of people want a Docker image, I might consider creating one.

## Example for any Debian based GNU/Linux distribution:

### Installing dependencies and cloning the repository

```sh
apt install php php-fpm php-curl nginx nginx-common git
git clone https://github.com/Ahwxorg/pinternet /var/www/html/pinternet
systemctl enable --now nginx php-fpm
```

### Create a reverse proxy rule:

```sh
server {
        listen 80;
        server_name pinternet.ahwx.org;             # replace this for your domain/subdomain

        root /var/www/html/pinternet;
        index index.php;

        location ~ \.php$ {
          include snippets/fastcgi-php.conf;
          fastcgi_pass unix:/run/php/php-fpm.sock;
        }
}
```

## Example for Gentoo GNU/Linux.

```sh
echo "dev-lang/php curl fpm sockets threads" >> /etc/portage/package.use/php
echo "app-eselect/eselect-php fpm" >> /etc/portage/package.use/php
echo "app-misc/mime-types nginx" >> /etc/portage/package.use/nginx
emerge -v dev-lang/php www-servers/nginx
rc-update add nginx
rc-update add php-fpm
git clone https://github.com/Ahwxorg/pinternet /var/www/html/pinternet
```

### Create a reverse proxy rule:

```sh
server {

        server_name pinternet.ahwx.org;             # replace this for your domain/subdomain

        root /var/www/html/pinternet;
        index index.php;

        location ~ \.php$ {
          try_files $uri $uri/ =404;
          fastcgi_split_path_info ^(.+\.php)(/.+)$;
          fastcgi_pass 127.0.0.1:9000;
          include fastcgi.conf;
        }
}
```



Label:  
 * s -> Servidor
 * l -> Local

1. Create a user for deployer
   ```
   (s)$ sudo adduser deployer
   ```

1. Add deployer user as sudoers
   ```
   (s)$ sudo usermod -aG sudo deployer
   ```

1. Set up SSH Keys to deployer user access the server without password

   - If you don’t have one, create the RSA Key Pair
      ```
      (l)$ ssh-keygen -t rsa
      ```
   - Send the key to the server
      ```
      (l)$ ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@SERVER-IP
      (l)$ ssh deployer@SERVER-IP
      ```

1. Install docker and docker-compose on server
   - Docker
     ```
     (s)$ curl -fsSL https://get.docker.com -o get-docker.sh
     (s)$ sudo sh get-docker.sh
     (s)$ sudo usermod -aG docker deployer
     ```
   - Docker compose
     ```
     (s)$ sudo curl -L "https://github.com/docker/compose/releases/download/1.25.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
     (s)$ sudo chmod +x /usr/local/bin/docker-compose
     ```
1. Install nginx on server, we will not use a container for nginx
   ```
   (s)$ sudo apt-get update
   (s)$ sudo apt-get install nginx -y
   ```

1. Add deployer user to www-data group to allow access read and write in /var/www
   ```
   (s)$ sudo adduser $USER www-data
   (s)$ sudo chown $USER:www-data -R /var/www/
   (s)$ sudo chmod u=rwX,g=srX,o=rX -R /var/www/
   ```

1. Allow deployer run nginx with sudo and no password
   ```
   (s)$ sudo visudo
   ```
   - Add these lines in the file open:
     ```
     # Commands to run as sudo without password
     deployer ALL=(ALL) NOPASSWD:/usr/sbin/nginx
     ```

1. Create a branch for production
   ```
   (l)$ git checkout master
   (l)$ git checkout -b production
   ```

1. Install Deployer
   ```
   (l)$ docker-compose exec app composer require deployer/dist --dev
   ```

1. Create deploy.php
   ```
   (l)$ docker-compose exec app vendor/bin/dep init -t Laravel
   ```

1. Set up deploy.php

   [Example of deploy.php](https://gist.github.com/dmarczal/029475759c5481612441a3819fa1d504)


1. Allow deployer access server by ssh through container
   - Create .ssh folder and copy your private key
   ```
   (l)$ cp ~/.ssh/id_rsa .ssh/
   ```
   - Ignore .ssh folder in project
   ```
   (l)$ git update-index --assume-unchanged .ssh/
   ```
   - Added .ssh on gitignore

1. Allow server clone from github.com
   ```
   (s)$ ssh-keygen -t rsa
   ```
   - At github.com, find deploy keys links in project settings and add the public key
   ```
   (s)$ cat ~/.ssh/id_rsa.pub
   ```
   - Test the github access
   ```
   (s)$ ssh -T git@github.com
   ```

1. Prepare deploy
   ```
   (s)$ docker-compose exec app php vendor/bin/dep deploy:prepare production -vvv
   ```

1. Create .env file and set up it 
   ```
   (s)$ vim /var/www/APP_NAME/shared/.env
   ```
   - Basic content
      ```
      APP_NAME=SM-SEMEC
      APP_ENV=production
      APP_KEY=
      APP_DEBUG=false
      APP_URL=http://semec.tsi.pro.br

      ..... see more keys on example
      ```
      Leave APP_KEY empty

1. Deploy
   ```
   (s)$ docker-compose exec app php vendor/bin/dep deploy production -vvv
   ```

1. Generate APP_KEY
   ```
   (s)$ docker-compose exec app php vendor/bin/dep deploy:artisan:key:generate production -vvv
   ```


1. Setup containers
   - Create Dockerfile and docker-compose for production
      ```
      (l)$ mkdir -p deploy/production/
      (l)$ cp deploy/production/
      ```

      ```
      (l)$ wget https://gist.githubusercontent.com/dmarczal/a0800aae0111f152fd69024f2ab13d77/raw/6f3ab5ae3ae01729b30de029101686583212f67b/Dockerfile
      (l)$ wget https://gist.githubusercontent.com/dmarczal/585343b16c62f7f061e8d6964639ec4d/raw/063c941f8e7a0be1c9b75e482a15c112c007c2db/docker-compose.yml
      ```
     
   - Build and up containers
      ```
      (s)$ docker-compose exec app php vendor/bin/dep deploy:setup:docker production -vvv
      ```

1. Create APP_NAME (e.g. sm-semec) config file on `/etc/nginx/sites-available`
   - File
      ```
      (s)$ sudo vim /etc/nginx/sites-available/sm-emec
      ```
   - Content
      ```
      upstream app-semec {
          server 0.0.0.0:9001;
      }
      
      server {
          listen 80;
          server_name semec.tsi.pro.br;
          error_log  /var/www/sm-semec/shared/logs/nginx-error.log;
          access_log /var/www/sm-semec/shared/logs/nginx-access.log;
          root /var/www/sm-semec/current/public;

          add_header X-Frame-Options "SAMEORIGIN";
          add_header X-XSS-Protection "1; mode=block";
          add_header X-Content-Type-Options "nosniff";

          index index.html index.htm index.php;

          charset utf-8;
      
          location ~\.php$ {
              try_files $uri = 404;
              fastcgi_split_path_info ^(.+\.php)(/.+)$;
              fastcgi_pass app-semec;
              fastcgi_index index.php;
              include fastcgi_params;
              fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
              fastcgi_param PATH_INFO $fastcgi_path_info;
          }

          location / {
              try_files $uri $uri/ /index.php?$query_string;
          }

          location = /favicon.ico { access_log off; log_not_found off; }
          location = /robots.txt  { access_log off; log_not_found off; }

          error_page 404 /index.php;

          location ~ /\.(?!well-known).* {
              deny all;
          }

          client_max_body_size 5M;
          client_body_buffer_size 16k;
      }
      ```

1. Enable site
   ```
   (s)$ sudo ln -sf /etc/nginx/sites-available/sm-semec /etc/nginx/sites-enabled/sm-semec
   ```

1. Check configuration and reload nginx
   ```
   (s)$ sudo nginx -t
   (s)$ sudo nginx -s reload
   ```

1. Setup SSL (https)

   - Based on [How To Secure Nginx with Let's Encrypt](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04)
      ```
      (s)$ sudo add-apt-repository ppa:certbot/certbot
      (s)$ sudo apt-get update
      (s)$ sudo apt-get install python-certbot-nginx
      (s)$ sudo certbot --nginx -d semec.tsi.pro.br
      (s)$ sudo certbot renew --dry-run
      ```
   - Change APP_URL to https on shared/.env
   - Reload config
      ```
     (s)$ docker-compose exec app php vendor/bin/dep deploy:config:cache production -vvv
      ```  
1. Access your app [https://semec.tsi.pro.br](https://semec.tsi.pro.br)

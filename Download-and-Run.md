# Run locally

To run SM locally follow these instructions:

**Obs.**: Commands started with $ are runned on terminal.

**1**. Requirements
- Docker
- Docker Compose

**2**. Create a new folder and access it:
```
$ mkdir workspace
$ cd workspace
```

**3**. Clone the project

Clone the SM project:
```
$ git clone https://github.com/utfpr-gp-tsi/sm-semec.git
```

**4**. Access the project folder
```   
$ cd sm-semec
```

**5**. To assemble the directories needed for your Laravel project and avoid the overhead of installing Composer globally:

```
$ sudo docker run --rm -v $(pwd):/app composer install
```

**6**. To define permissions on the project directory so that it belongs to your user:
```
$ sudo chown -R $USER:$USER ~/sm-semec
```

**7**. Make a copy of the .env.example file that Laravel includes by default and then rename the copy to .env, which is the file that Laravel hopes to define its environment:

```
$ cp .env.example .env
```

**8**. In the .env file, change some data related to the database:
```
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=sm_semec
DB_USERNAME=root
DB_PASSWORD=
```

**9**. Issue a single command to start all containers, create the volumes, configure and connect the networks:
```
$ sudo docker-compose up -d
```
**10**. Generate a key for the project:
```
$ docker-compose exec app php artisan key:generate
```

**11**. Cache these settings in a file, which will increase the application loading speed:
```
$ sudo docker-compose exec app php artisan config:cache
```

**12**. To perform the table migrations to the database:
```  
$ sudo docker-compose exec app php artisan migrate
```

**Obs.:** If errors occur, we will run the following commands:

```          
$ sudo docker-compose exec app php artisan cache:clear	 
$ sudo docker-compose exec app php artisan config:clear
```

**13**. Execute the seeds:
```
$ sudo docker-compose exec app php artisan db:seed
```

**14**. To install all packages and libraries:
```
$sudo docker-compose exec app composer install
```

**15**. To compile the project sass:
```
$ sudo docker-compose exec app npm install
```

```
$ sudo docker-compose exec app npm run watch
```

**16**. Access the application in your browser

* The public page url is http://localhost
* The public page url is http://localhost/admins





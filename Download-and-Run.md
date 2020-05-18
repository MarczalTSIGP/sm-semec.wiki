# Run locally

To run SM locally follow these instructions:

**Obs.**: Commands started with $ are runned on terminal.

**1**. Requirements
- Docker
- Docker Compose
- Setup docker without sudo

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
$ docker run --rm -v $(pwd):/app composer install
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
DB_PORT=3307
DB_DATABASE=sm_semec
DB_USERNAME=sm-semec
DB_PASSWORD=sm-semec
```

**9** Build the app container
```
$ docker-compose build --build-arg USER_ID=$(id -u) --build-arg GROUP_ID=$(id -g) app
```

**Obs.:** If errors occur, setup USER_ID and GROUP_ID manually, example for 1000.

**10**. Issue a single command to start all containers, create the volumes, configure and connect the networks:
```
$ docker-compose up -d
```
**11**. Generate a key for the project:
```
$ docker-compose exec app php artisan key:generate
```

**12**. Cache these settings in a file, which will increase the application loading speed:
```
$ docker-compose exec app php artisan config:cache
```

**13**. To perform the table migrations to the database:
```  
$ docker-compose exec app php artisan migrate
```

**Obs.:** If errors occur, we will run the following commands:

```          
$ docker-compose exec app php artisan cache:clear	 
$ docker-compose exec app php artisan config:clear
```

**14**. Execute the seeds:
```
$ docker-compose exec app php artisan db:seed
```

**15**. Populate:
```
$ docker-compose exec app php artisan db:seed --class=PopulateSeeder
```

**16**. To install all packages and libraries:
```
$ docker-compose exec app composer install
```

**17**. To compile the project sass:
```
$ docker-compose exec app npm install
```

```
$ docker-compose exec app npm run dev
```

**Watching Assets For Changes**
```
$ docker-compose exec app npm run watch
```

**16**. Access the application in your browser

* The public page url is http://localhost
* The public page url is http://localhost/admin





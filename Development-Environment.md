#### [🔙 Home](home)

# Features
- 🔥 [Wp-CLI](https://wp-cli.org/) _**WordPress Command Line Tool**, useful to manage your WordPress site by console_
- 🔥 [phpMyAdmin](https://www.phpmyadmin.net/) _**Database Administrator**, useful to manage your database in graphic mode_
- 🔥 [WordMove](https://github.com/welaika/wordmove#wordmove) _Tool that lets you automatically mirror local WordPress installations and DB data back and forth from your local development machine to the remote server_
- [Nginx](https://www.nginx.com/) _**HTTP Server**_
- [MariaDB](https://mariadb.org/) _**DataBase**, same as MySQL but opensource_
- **Change the PHP version.** _You can change with ease the PHP version_

# Steps to begin with a new WP project

1. Pull and Build Docker Images
    - `docker-compose pull`
    - `docker-compose build`
2. Create the user and a DB using phpMyAdmin
    - `export DB_PASS=YOUR_SUPER_SECURE_PASSWORD  && docker-compose up phpmyadmin`
      - Replace `YOUR_SUPER_SECURE_PASSWORD` with the password that you want to use for the `root` user in your DB
    - Create an **User** and a **Database** with the same name and all privileges
      - Access to phpMyAdmin through `http://localhost:8888/` 
      - When creation the user make sure to **allow connection from any host**
3. Download the WordPress core
    - `docker-compose run --rm --user=$UID wp_server wp core download`
4. Create your `wp-config` file 
    - `docker-compose run --rm --user=$UID wp_server wp core config --prompt`
      - 1/12 --dbname=<**dbname**>: `YOUR_DB_NAME`
      - 2/12 --dbuser=<**dbuser**>: `USER_CREATED_AT_1`
      - 3/12 [--dbpass=<**dbpass**>]: `PASS_CREATED_AT_1`
      - 4/12 [--dbhost=<**dbhost**>]: `mariadb`
      - 5...12 - Default values set by enter
5. Install WordPress
    - `docker-compose run --rm --user=$UID wp_server wp core install --prompt`
      - 1/6 --url=<**url**>: `localhost`
      - 2...6 - Your personal configuration
6. Up and Running
    - `export DB_PASS=YOUR_SUPER_SECURE_PASSWORD && export UID && docker-compose up`
      - Visit `localhost` and enjoy
      > `export UID` is needed for create every WordPress file as if were you, not root user. When downloading a theme, plugin and be able to modify it with your text editor.

# Using `wp-CLI`

With the docker-compose running using `export DB_PASS=YOUR_SUPER_SECURE_PASSWORD && export UID && docker-compose up` you can execute `wp-CLI` commands with: 

`docker-compose exec wp_server wp plugin install woocommerce --activate`

# WordMove

1. Configure your move file
    - The file is on `configs/wordmove/movefile.yml`
2. Install `mysqldump` in your server
    - WHY? [Read This](https://github.com/welaika/wordmove/issues/421)
3. Log in into the Wordmove container
    - `docker-compose run --rm wordmove /bin/bash`
4. Pull, Push what ever you want
    - [Wordmove Documentation](https://github.com/welaika/wordmove/wiki/Usage-and-flags-explained)

# Change PHP Version

1. stop everything with
    - `docker-compose stop`
2. On the `docker-compose.yml` file, on service `wp_server` on the section `args` leave uncommented the php version that you want
    ```yml
        args:
            PHP_VERSION: 7.1
            # PHP_VERSION: 7.0
            # PHP_VERSION: 5.6
    ```
3. Then build the new image with:
    - `docker-compose build`
4. Run everything again:
    - `export DB_PASS=YOUR_SUPER_SECURE_PASSWORD && export UID && docker-compose up`
5. To verify the version run
    - `docker-compose exec wp_server php --version`

# Deployment Diagram

![deployment diagram](https://user-images.githubusercontent.com/7026066/37238531-256ceb7e-23f6-11e8-9bcd-7054339f4a57.jpg)

## Prepare server
1. Install [Apache HTTPD](http://httpd.apache.org) 2.2 (or newer) with [mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html) extension. You might also use Nginx as your web server. For instruction on how to set up Nginx check the [Laravel installation instructions](http://laravel.com/docs/4.2/installation#pretty-urls).
2. Install [PostgreSQL](http://www.postgresql.org) 9.3 (or newer)
3. Install [PostGIS](http://postgis.net) 2.0 (or newer)
4. Install [PHP](http://php.net) 5.4 (or newer) with JSON, MCrypt and the other default PHP extensions.
5. Install [Composer](https://getcomposer.org/)

Note: There is currently no interface for administrative tasks to manage My Meta Maps. Therefore you might want to install a database management tool like [phpPgAdmin](phppgadmin.sourceforge.net/doku.php) to manage your My Meta Maps content. Check the documentation about the [[database structure|Database-Structure]] to get to know how to manage your data.

## Set up My Meta Maps
Note: We assume that you execute all the cmd line commands with the root directory of the web server (where your web documents are stored) being the working directory. 

1. Download the files from this repository and upload them to the root folder of your web server.
2. Run `composer install` (cmd line) to install all project dependencies.
3. Create a new PostgreSQL database with UTF8 encoding using the SQL command `CREATE DATABASE project ENCODING 'UTF8';` or any PostgreSQL database administration tool.
4. Enable the PostGIS extension on your new database using the SQL command `CREATE EXTENSION postgis;`.
5. Open `app/config/production/database.php` and change the database settings to fit your PostgreSQL installation.
6. Open `app/config/app.php` and change the settings (url, timezone, key, locale) according to your project environment.
7. *Optional*: Open `app/config/packages/socialism/laravel-opauth/config.php` and change the credentials for the OAuth APIs of the supported authentication providers, like Facebook or Google. You can choose which providers you want to enable by setting the credentials or not.
8. Depending on your server OS you might need to set the `app/storage` permissions recursively to readable, writable and executable. On Linux you can execute `chmod -R 0777 app/storage` (cmd line). Windows usually doesn't need any permissions to be set.
9. Run `php artisan migrate` (cmd line) to create the needed database tables.
10. You are done! Visit your web server and My Meta Maps should be shown in your browser.
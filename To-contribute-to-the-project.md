# Laravel

the project utilize [Laravel](https://laravel.com/) as the primary framework.

## To contribute to the project
* Download [Homestead](https://laravel.com/docs/5.2/homestead), a local development environment for Laravel.
* Install a new [Laravel project](https://laravel.com/docs/5.2/installation) (use the composer installer).
* Create a fork of this Git
* fetch it into the project directory:
```
git init
git remote add origin $url_of_clone_source
git fetch origin
git checkout -b master --track origin/master # origin/master is clone's default
```
* Run `composer update` to up/downgrade the project according
* Run `php artisan key:generate` to refresh the encrypt key
* Run `php artisan migrate` to create database
* Run `npm install` to install exilir and enable gulp
* See the magic happen
* Edit the code
* Send a pull request
* Drink a coffee waiting for me to accept the reques

Sass files become compiled by using `gulp`. A `gulp watch` enables a watchdog who watches changes in sass files and automatically comply the according files.
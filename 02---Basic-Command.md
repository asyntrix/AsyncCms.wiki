# Laravel Basic Command

## Composer
- `composer create-project your-project`
- `composer install`
- `composer update`

## php artisan
- `php artisan app:name your-namespace`
- `php artisan migrate`
- `php artisan db:seed`
- `php artisan make:controller your-controller`

## Migration Command
- `php artisan migrate:install`
- `php artisan migrate`
- `php artisan migrate:rollback`
- `php artisan migrate:status`

## Create Table Command

- `php artisan make:migration --create {name} create_{name}_table`

## Create Seed For Table

- `php artisan make:seeder {name}TableSeeder`
- `php artisan db:seed`
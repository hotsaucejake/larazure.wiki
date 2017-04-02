## Roles

https://httpoz.github.io/roles/

### Composer

Run this command inside your terminal to add the package into your project.

````
composer require httpoz/roles
composer update
````

### Configuration

#### Register the Roles Service Provider

Add the package to your application service providers in ````config/app.php```` file.

````php
'providers' => [

    /*
     * Laravel Framework Service Providers...
     */
    Illuminate\Foundation\Providers\ArtisanServiceProvider::class,
    Illuminate\Auth\AuthServiceProvider::class,
    ...

    /**
     * Package Service Providers...
     */
    HttpOz\Roles\RolesServiceProvider::class,

],
````

#### Publish Config File And Migrations

Optimize Application

````
php artisan optimize
````

Publish the package config file and migrations to your application. Run this command inside your terminal.

````
php artisan vendor:publish --provider="HttpOz\Roles\RolesServiceProvider"
````

And also run migrations.

````
php artisan migrate
````

#### Enable HasRole Trait And Contract

Include ````HasRole```` trait and also implement ````HasRole```` contract inside your ````User```` model.

````php
use HttpOz\Roles\Traits\HasRole;
use HttpOz\Roles\Contracts\HasRole as HasRoleContract;

class User extends Authenticatable implements HasRoleContract
{
    use Notifiable, HasRole;
````
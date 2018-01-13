How to Install?
---------------
_[Using [Composer](http://getcomposer.org/)]_

Add the plugin to your project's `composer.json` - something like this:

```javascript
{
  "require": {
    "folivaresrios/overseer": "^1.1"
  }
}
```

or through command line

```
composer require folivaresrios/overseer
```

### Service Provider and Facade
Once this operation is complete, simply add the service provider and alias to your project's `config/app.php` file and run the provided migrations against your database.
```php
'providers' => [
    //...
    KissDev\Overseer\OverseerServiceProvider::class,
    //...
];
```
```php
'aliases' => [
    // ...
    'Overseer' => KissDev\Overseer\Facades\Overseer::class,
    // ...
],
```

### Migrations
You'll need to run the provided migrations against your database. Publish the migration files using the `vendor:publish` Artisan command and run `migrate`:

```
php artisan vendor:publish
php artisan migrate
```

### Route Middleware
Add the following middleware to the $routeMiddleware array in app/Http/Kernel.php BEFORE the EncryptCookies middleware:

```php
protected $routeMiddleware = [
    //...
    'profile.overseer' => \KissDev\Overseer\Middleware\UserHasProfile::class,
    'permissions.overseer' => \KissDev\Overseer\Middleware\UserHasPermission::class,
    //...
];
```
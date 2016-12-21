Overseer provides two middleware to manage our App between profiles or/and permissions, a flexible feature.

# UserHasPermission
***

This middleware don't need parameters because it's obtained from Route Laravel Feature

## How to use?

```php
Route::get('company', ['middleware' => 'permissions.overseer', function () {
    return view('company.admin');
}]);
```
or

```php
Route::group(['middleware' => 'permissions.overseer'], function () {
    Route::get('/', function ()    {
        // Uses Overseer Middleware
    });

    Route::get('user/profile', function () {
        // Uses Overseer Middleware
    });
});
```

# UserHasProfile
***

this middleware need one parameters and it's a name of profile.

## How to use?

```php
Route::get('company', ['middleware' => 'profile.overseer:admin', function () {
    return view('company.admin');
}]);
```
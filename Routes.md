# Routes

All of them than uses middleware permission should declare your routes with 'Actions' something like that

```php
Route::get('user/profile', 'UserController@showProfile')
```

or

```php
Route::get('user/profile', 
    [
        'uses' => 'UserController@showProfile', 
        'as' => 'user.showprofile'
    ]
);
```
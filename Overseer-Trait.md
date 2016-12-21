This methods are available from you User Model

* profiles()
* getProfiles($column = 'name')
* assignProfile($profileId)
* revokeProfile($profileId)
* syncProfiles($profilesId)
* revokeAllProfiles()
* isAuthorized($permission)
* hasProfile($name)
* getPermissions()
* isActivePermission($permission)

# profiles()
***

User can belong to many profiles.

```php
User::with('profiles')->get();
```

# getProfiles($name = 'name')
***

Get all user's profiles by index, 'name' or 'id'

```php
Auth::user()->getProfiles('id');
```

# assignProfile($profileId)
***

Assigns the given profile to user.

```php
Auth::user()->assignProfile(1);
```

# revokeProfile($profileId)
***

Revokes the given profile to user.

```php
Auth::user()->revokeProfile(1);
```

# syncProfile($profileId)
***

Syncs the given profile(s) with thee user.

```php
Auth::user()->syncProfile(1);
```

# revokeAllProfiles()
***

Revoke all profiles from the user.

```php
Auth::user()->revokeAllProfiles();
```

# getPermissions()
***

Get all user's profiles permissions.

```php
Auth::user()->getPermissions();
```

# isAuthorized($permission)
***

Check if user has the given permission.

```php
Auth::user()->isAuthorized('HomeController@index');
```

# hasProfile($name)
***

Check if user has the given profile.

```php
Auth::user()->hasProfile('admin');
```

# isActivePermission($permission)
***

Check if permission is active.

```php
Auth::user()->isActivePermission('HomeController@index');
```




# Profile
***

* getPermissions()
* isAuthorized($permission)
* assignProfile($profileId)
* revokeProfile($profileId)
* syncProfiles($profilesId)
* revokeAllProfiles()

## getPermissions()

Return permissions assing to profile

```php
$profile = Profile::findOrFail(1);
$myPermissions = $permission->getPermission();
```

## isAuthorized($permission)
***

Check if profile has the given permission.

```php
$profile = Profile::findOrFail(1);
$profile->isAuthorized('HomeController@index');
```

## assignProfile($profileId)
***

Assigns the given profile to the permission.

```php
$profile = Profile::findOrFail(1);
$profile->assignProfile(1);
$profile->save();
```

## revokeProfile($profileId)
***

Revokes the given profile from the permission.

```php
$profile = Profile::findOrFail(1);
$profile->revokeProfile(1);
$profile->save();
```

## syncProfile($profileId)
***

Syncs the given profile(s) with the permission.

```php
$profile = Profile::findOrFail(1);
$profile->syncProfile(1);
$profile->save();
```

## revokeAllProfiles()
***

Revoke all profiles from the permission.

```php
$profile = Profile::findOrFail(1);
$profile->revokeAllPermission();
$profile->save();
```

# Permission
***

* assignProfile($profileId)
* revokeProfile($profileId)
* syncProfiles($profilesId)
* revokeAllProfiles()

## assignProfile($profileId)
***

Assigns the given profile to the permission.

```php
$permission= Permission::findOrFail(1);
$permission->assignProfile(1);
$permission->save();
```

## revokeProfile($profileId)
***

Revokes the given profile from the permission.

```php
$permission= Permission::findOrFail(1);
$permission->revokeProfile(1);
$permission->save();
```

## syncProfile($profileId)
***

Syncs the given profile(s) with the permission.

```php
$permission= Permission::findOrFail(1);
$permission->syncProfile(1);
$permission->save();
```

## revokeAllProfiles()
***

Revoke all profiles from the permission.

```php
$permission= Permission::findOrFail(1);
$permission->revokeAllPermission();
$permission->save();
```

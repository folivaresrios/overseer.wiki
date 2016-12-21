# Permissions
***

* assignProfile($profileId)
* revokeProfile($profileId)
* syncProfiles($profilesId)
* revokeAllProfiles()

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

# Profiles
***
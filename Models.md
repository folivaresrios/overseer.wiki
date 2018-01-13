# Role
***

* isAuthorized($permission)
* assignPermission($permissionId)
* revokePermission($permissionId)
* syncPermissions($permissionId)
* revokeAllPermissions()

## isAuthorized($permission)
***

Check if role has the given permission.

```php
$role = Role::findOrFail(1);
$role->isAuthorized('HomeController@index');
```

## assignPermission($permissionId)
***

Assigns the given role to the permission.

```php
$role = Role::findOrFail(1);
$role->assignPermission(1);
```

## revokePermission($permissionId)
***

Revokes the given role from the permission.

```php
$role = Role::findOrFail(1);
$role->revokePermission(1);
```

## syncPermissions($permissionId)
***

Syncs the given role(s) with the permission.

```php
$role = Role::findOrFail(1);
$role->syncPermissions(1);
```

## revokeAllPermissions()
***

Revoke all roles from the permission.

```php
$role = Role::findOrFail(1);
$role->revokeAllPermissions();
```

# Permission
***

* assignRole($profileId)
* revokeRole($profileId)
* syncRoles($profilesId)
* revokeAllRoles()

## assignRole($roleId)
***

Assigns the given permission to the role.

```php
$permission= Permission::findOrFail(1);
$permission->assignRole(1);
```

## revokeRole($roleId)
***

Revokes the given permission from the role.

```php
$permission= Permission::findOrFail(1);
$permission->revokeRole(1);
```

## syncRole($role)
***

Syncs the given permission(s) with the role.

```php
$permission= Permission::findOrFail(1);
$permission->syncRole(1);
```

## revokeAllRoles()
***

Revoke all permission from the roles.

```php
$permission= Permission::findOrFail(1);
$permission->revokeAllRoles();
$permission->save();
```

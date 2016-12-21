Overseer provides methods than blade helpers has for keep simple your code.


* isAuthorized($permission)
* hasProfile($permission)

# isAuthorized($permission)
***

Check if user has the given permissions.

```php
if(Overseer::isAuthorized('HomeController@index'))
{
    //do whatever
}
```

# hasProfile($permission)
***

Check if user is assigned the given profile.

```php
if(Overseer::hasProfile('admin'))
{
    //do whatever
}

```
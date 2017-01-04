Overseer provides a custom template methods to keep simple your code.

* authorized($permission)
* profile($permission)

#authorized($permission)
***

```
@authorized('HomeController@index')
    do whatever
@else
    do something else
@endauthorized
```

#profile($profile)
***

```
@profile('admin')
    do whatever
@else
    do something else
@endprofile
```
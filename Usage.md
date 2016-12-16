Our package provides a Trait called OverseerTrait in ``KissDev\Overseer\Traits\OverseerTrait``. OverseerTrait provide all the necesary functions to handle the relationship with profiles and permissions.

###User Model Example

```php
<?php

namespace App;

use KissDev\Overseer\Traits\OverseerTrait;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable, OverseerTrait;

    protected $fillable = [/**...**/];
    protected $hidden = [/**...**/];

    /**...Everything else...**/
}


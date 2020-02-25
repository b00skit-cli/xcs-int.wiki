<p align="center"><img src="https://res.cloudinary.com/dtfbvvkyp/image/upload/v1566331377/laravel-logolockup-cmyk-red.svg" width="400"></p>

## Constants File

The Constants File is essentially the **Heartbeat** of the application, it is the essential part of AntelopePHP and communicates with the entire filesystem, the file can be found under `config/constants.php` and any changes in that file effects the entire application altogether.

The constants file is available in AntelopePHP 1.0.0

### .env File Communication

The constants file has a bit of communication with the .env file, just so that some stuff can be setup with the initial application setup.

Whenever you see something like this:

```php
'department' => [
    'department_name' => env('DEPARTMENT_NAME', 'Civilian Operations'),
    'department_short_name' => env('DEPARTMENT_SHORT_NAME', 'Civilians'),
    'department_unit_name' => env('DEPARTMENT_UNIT_NAME', 'Civilian'),
    'department_callsign' => env('DEPARTMENT_CALLSIGN', 'Civilian Number'),
    'department_director' => env('DEPARTMENT_DIRECTOR', 'Ryan S. Civ-1'),
],
```

It means that the config file is calling the .env file, so for that configuration change it in the .env file.

### Adding and editing ranks

Adding new ranks and editing standing ranks is all done through the constants file and does not require any editing of the codebase, the only exception to this rule is that ranks cannot be removed if someone is assigned to the rank, furthermore, the key may not be changed if someone has that rank (it is advised to remove anyone from the rank before making any changes to the rank).

Rank Groups must remain unchanged, however, for your rank to display on the public roster, it must be assigned a rank group.

A new rank can be added like so:

```php
/*
|--------------------------------------------------------------------------
| Rank Constants
|--------------------------------------------------------------------------
|
| Rank Constants are the names of the Chain of Command ranks in the
| community that are also reflected through the website.
|
*/
'rank' => [
	...
    'new_rank_key' => 'New Rank Name'
    ...
],

'rank_groups' => [
	...
    'senior_staff' => [
        'new_rank_key',
    ],
    ...
],
```
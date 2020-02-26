<p align="center"><img src="https://res.cloudinary.com/dtfbvvkyp/image/upload/v1566331377/laravel-logolockup-cmyk-red.svg" width="400"></p>

## Deleting Data from Models

In order to protect the database from potential vulnerabilities, **never write a DROP command within** your code, this also comes down to actually deleting something from a Model. Whenever you require to delete something from a model, use a soft-delete function that Laravel offers.

In your model, below example is User.php, use the SoftDeletes Eloquent module.

```php
namespace App;

...
use Illuminate\Database\Eloquent\SoftDeletes;

class User extends Authenticatable
{
    ...
    use SoftDeletes;
    ...
```

Once you've done that in that, all you have to do now is create a migration with the following:
```bash
php artisan make:migration add_soft_deletes_to_user_table — table=notes
```
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class AddSoftDeletesToUserTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->softDeletes();  //add this line
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropSoftDeletes(); //add this line
        });
    }
}
```

And that's basically it! Whenever you wish to call a delete function, all you have to do is call the destroy method and it will soft-delete it and not completely drop it from the database.
```php
Model::destroy($id);
```

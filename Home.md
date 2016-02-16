Welcome to the laravel-closure-table wiki!

To begin with - create migration files. After successful migration (I had issues when trying to migrate all migrations at once, so this time I migrated each migration file after creation.) add User, Bug, Comment, Product, Tag models and add relations to each.  
After that insert some dummy data to each table.
Note - table such as products have no timestamps, so you will get error in tinker trying to save data.  
vagrant@homestead:~/Code/laravel/testing$ php artisan tinker
Psy Shell v0.6.1 (PHP 7.0.1-1+deb.sury.org~trusty+2 — cli) by Justin Hileman
>>> $product = new App\Models\Product
=> App\Models\Product {#753}
>>> $product->product_name = 'TV'
=> "TV"
>>> $product->save();
Illuminate\Database\QueryException with message 'SQLSTATE[42S22]: Column not found: 1054 Unknown column 'updated_at' in 'field list' (SQL: insert into `products` (`product_name`, `updated_at`, `created_at`) values (TV, 2016-02-16 23:29:02, 2016-02-16
 23:29:02))'  
Simply add public $timestamps = false; into Products Model.

   
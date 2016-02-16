Welcome to the laravel-closure-table wiki!

To begin with - create migration files. After successful migration (I had issues when trying to migrate all migrations at once, so this time I migrated each migration file after creation.) add User, Bug, Comment, Product, Tag models and add relations to each.  
After that insert some dummy data to each table.
> Note - table such as products have no timestamps, so you will get error in tinker trying to save data.  
> Simply add `public $timestamps = false;` into Product Model.

   
## Commands

A `builder:resource` command will help generate the underlying structure needed for extending your application. Run the following command to create an entity, interface and repository for a specific class:

```sh
php artisan builder:resource {class} {namespace} {table}
```

## Entities

The `app/Entities` directory contains specific table definitions for the application. Here is where you can provide table names, fillable properties and relationships.

## Interfaces

The `app/Interfaces` directory contains signature methods that tie [Entities](#Entities) and [Repositories](#Repositories) together.

## Repositories

The `app/Repositories` directory contains all the database queries defined in the [Interfaces](#Interfaces) directory.

## Views

Views can be found in `resources/views`. As a rule of thumb, I try to keep a clear separation of concerns when it comes to the public facing and backend sections of the application. Add layouts, pages, or components as needed to fit your development style.

## Controllers

Controllers are located within `app/Http/Controllers` and are kept as lightweight and as possible by primarily adhering to [CRUD methodology](https://laravel.com/docs/5.6/controllers#resource-controllers) or [single actions](https://laravel.com/docs/5.6/controllers#single-action-controllers).

## Routes

Laravel splits up routes between the `api`, `channels`, `console`, and `web`. Laravel Zoom takes this one step further and provides specific `frontend` and `backend` route files. Add new routes however you normally would. This is just a way to keep your sanity should your application become large over time.

## Assets

Like the rest of this application, assets are broken up into `frontend` and `backend` directories. Laravel Zoom includes [Bootstrap 4](https://getbootstrap.com) but does not come bundled with a JavaScript framework.

The `resources/assets/admin` and `resources/assets/public` directories are self-explanatory and can be customized to fit your needs. [Laravel Mix](https://laravel.com/docs/5.6/mix) has been included in `package.json`, so all you need to do is run the following commands to compile your assets:

```sh
yarn && yarn dev
```

The compiled assets are already being referenced in the different layout files, so unless you want to change the naming conventions or add more files, you'll be all set.
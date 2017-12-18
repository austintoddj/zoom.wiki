## Models

Eloquent models for this application are kept in `app/Models`. If you choose to utilize the [Artisan](https://laravel.com/docs/5.5/artisan) command to generate new models, they'll be placed by default simply in the `app` directory. To maintain consistency, just move the new file into the `Models` directory and update it's namespace.

## Views

Views can be found in `resources/views`. As a rule of thumb, I try to keep a clear separation of concerns when it comes to the public facing and back-end admin sections of the application. Add layouts, pages, or components as needed to fit your style of developing.

## Controllers

Controllers are located within `app/Http/Controllers` and are kept as lightweight and as possible by primarily adhering to [CRUD methodology](https://laravel.com/docs/5.5/controllers#resource-controllers) or [single actions](https://laravel.com/docs/5.5/controllers#single-action-controllers).

## Routes

Laravel splits up routes between the `api`, `channels`, `console`, and `web`. Laravel Zoom takes this one step further and provides specific `public` and `admin` route files. Add new routes however you normally would. This is just a way to keep your sanity should your application become large over time.

## Assets

Like the rest of this application, assets are broken up into `public` and `admin` directories. Laravel Zoom includes [Bootstrap 4](https://v4-alpha.getbootstrap.com) but does not come bundled with a JavaScript framework.

The `resources/assets/admin` and `resources/assets/public` directories are self-explanatory and can be customized to fit your needs. [Laravel Mix](https://laravel.com/docs/5.5/mix) has been included in `package.json`, so all you need to do is run the following commands to compile your assets:

```sh
yarn && yarn dev
```

The compiled assets are already being referenced in the different layout files, so unless you want to change the naming conventions or add more files, you'll be all set.
## PHP Secure Headers

Setting secure headers can be done by modifying `config/secure-headers.php` to fit your needs. Read more about this package from the [official documentation](https://github.com/BePsvPT/secure-headers).

## Laravel Debugbar

The Laravel Debugbar by [Barry vd. Heuvel](https://laravel-news.com/artisan-files-barry-vd-heuvel) is a package that allows you to quickly and easily keep tabs on your application during development. With a simple installation and powerful features, the [Debugbar package](https://github.com/barryvdh/laravel-debugbar) is one of the cornerstone packages for Laravel.

## Laravel IDE Helper

This package generates a file that your IDE understands, so it can provide accurate autocompletion. Generation is done based on the files in your project, so they are always up-to-date. Read more about this package from the [official documentation](https://github.com/barryvdh/laravel-ide-helper).

## Laravel Socialite

Authentication through Facebook, Twitter, Google, or Github can be toggled by setting `SOCIALITE` to either `true` or `false` in your `.env` file.

Once you turn on this feature, you'll need to add credentials for the OAuth services your application utilizes. These can be set in your `.env` file. If you choose to exclude one service or another, just leave its values set to `null`. Read more from the [official documentation](https://laravel.com/docs/5.6/socialite) for a deep dive into this package.

## Activity Log

When you run `php artisan migrate` for the first time, an `activity_log` table will be created for you. Out of the box, Laravel Zoom will track successful user logins, failed user logins, and user information updates. Read more from the [official documentation](https://docs.spatie.be/laravel-activitylog/v1/introduction) on basic or advanced usage.

## User Authentication & Registration

Not every application will require users to register. You can toggle this feature by setting `APP_REGISTRATION` to either `true` or `false` in your `.env`  file. 

## Google Analytics

The script to begin tracking page views on has already been created for you at `resources/views/public/components/analytics/tracking.blade.php`. You'll need to set up a web property on <a href="https://www.google.com/analytics/#?modal_active=none">Google Analytics</a> and then enter your tracking ID in the `.env` file. If you don't need this feature enabled, just leave the `GOOGLE_ANALYTICS` variable set to `null`.
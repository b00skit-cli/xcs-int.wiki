<p align="center"><img src="https://res.cloudinary.com/dtfbvvkyp/image/upload/v1566331377/laravel-logolockup-cmyk-red.svg" width="400"></p>

## Updating AntelopePHP

Whenever there is a new version of AntelopePHP, there is three things that always must be run when updating the application:

```bash
$ composer install
```

```bash
$ php artisan migrate
```

```bash
$ php artisan cache:clear
```

## Advanced Deployment Script

As of version 1.0.0 AntelopePHP provides a deployment script whenever the filesystem is updated, with this deployment script there is no need to shut down the artisan before updating.

All you have to do is run deploy.sh in the root directory of the application and everything will be prepared for usage.
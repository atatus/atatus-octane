# Atatus Laravel Octane Middleware

The Atatus Laravel Octane Middleware enables the automatic instrumentation of API requests, capturing them and sending data to [Atatus for analysis](https://www.atatus.com).


## Requirements

- PHP >= 7.2.0
- Laravel >= 5.5

## How to install

Via Composer

```bash
composer require atatus/atatus-octane
```
or add `atatus/atatus-octane` to your `composer.json` file accordingly.

## How to use

### Add to Middleware

To monitor web requests, attach the `WebRequestMonitoring` middleware to the `web` and `api` middleware groups.

Laravel 11 and later, in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->web(prepend: [
        \Atatus\Laravel\Octane\Middleware\WebRequestMonitoring::class,
    ]);

    $middleware->api(prepend: [
        \Atatus\Laravel\Octane\Middleware\WebRequestMonitoring::class,
    ]);
})
```

Laravel 10 and earlier, in `app/Http/Kernel.php`:

```php
protected $middlewareGroups = [
    'web' => [
        ...,
        \Atatus\Laravel\Octane\Middleware\WebRequestMonitoring::class,
    ],

    'api' => [
        ...,
        \Atatus\Laravel\Octane\Middleware\WebRequestMonitoring::class,
    ]
]
```

## What it sends

- **Transaction name:** the HTTP method and the route, for example `GET /api/orders/{id}`. Versions before 1.1.0 sent the route only (`api/orders/{id}`), so update dashboards and alerts that use the old names.
- **Request details:** domain, path, method, status code and client IP address.
- **Request and response headers:** shown in API Analytics, with sensitive headers masked. This needs PHP agent 1.20.0 or higher and `atatus.analytics.enabled = true`.

Request and response bodies are not sent, because they can contain passwords. To send them for a route, call `atatus_set_request_body()` and `atatus_set_response_body()` in your app while you handle the request.

See the [Laravel Octane docs](https://docs.atatus.com/application-monitoring/php-agent/other-installations/laravel-octane) for details.

## LICENSE

This package is licensed under the [MIT](LICENSE) license.

# Stackdriver Error Reporting for Laravel

![actions/workflows/run-tests.yaml](https://github.com/absszero/laravel-stackdriver-error-reporting/actions/workflows/run-tests.yaml/badge.svg)


## Requirements

Laravel `11.x` ~ `13.x`

## Installation

1. `composer require absszero/laravel-stackdriver-error-reporting`
2. This package provides Package Auto-Discovery.
3. `php artisan vendor:publish --provider="Absszero\ErrorReportingServiceProvider"`

## Configuration
1. Get [service account credentials](https://cloud.google.com/docs/authentication/getting-started)
    with the role `logging.logWriter` ([docs](https://cloud.google.com/error-reporting/docs/iam?hl=en#iam_roles))

2. Store the key file in your project directory and refer to it in your `.env` like this:
    ```
    GOOGLE_APPLICATION_CREDENTIALS=/My_Authentication.json
    ```

3. For Laravel 11 and after versions. Edit `bootstrap/app.php`.

    ```php
        ->withExceptions(function (Exceptions $exceptions) {
            $exceptions->report(function (\Throwable $e) {
                (new \Absszero\ErrorReporting)->report($e);
            });
    ```

## Contributing

1. Fork it!
2. Create your feature branch: `git checkout -b my-new-feature`
3. Commit your changes: `git commit -am 'Add some feature'`
4. Push to the branch: `git push origin my-new-feature`
5. Submit a pull request :D

## Credits

TODO: Write credits

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

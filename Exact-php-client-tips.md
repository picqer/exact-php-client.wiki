Welcome to the exact-php-client wiki!

# Log API request and response
```php
$connection = new ExactOnlineConnection();
/* Some setters for client id, secret etc. */

$connection->insertMiddleWare(\GuzzleHttp\Middleware::log($this->logger, new \GuzzleHttp\MessageFormatter()));
```

# Persisting new access & refresh token when newly acquired
```php
$connection = new ExactOnlineConnection();
/* Some setters for client id, secret etc. */

$connection->setTokenUpdateCallback(function (Connection $connection) {
    /** Implement your own callback function to persistence newly acquired tokens */
});
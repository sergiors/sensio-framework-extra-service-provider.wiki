

```php
<?php
//...
use Silex\Application;
use Silex\ServiceProviderInterface;
use Symfony\Component\Debug\ExceptionHandler;

class ExceptionHandlerServiceProvider implements ServiceProviderInterface
{
    public function register(Application $app)
    {
        $app->error(function(\Exception $e) use ($app) {
            $handler = new ExceptionHandler($app['debug']);
            return $handler->createResponse($e);
        }, Application::EARLY_EVENT);
    }

    public function boot(Application $app)
    {
    }
}
```
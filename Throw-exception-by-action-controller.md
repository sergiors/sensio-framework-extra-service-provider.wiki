If you have problem with exception throws at action controller, you can solve that with below code.  
Commonly this occurs when you use `@Template` annotation at controller.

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
        // BC with Symfony < 2.8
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
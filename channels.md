# Channels

In today's E-commerce the shop site is no longer the only point of sale.

Channels represent a single sales channel, which can be one of the following things:

- Website
- Mobile application
- Cashier in your physical store
- Facebook integration,

or pretty much anything similar you can imagine.

Many E-commerce businesses run multiple sites and/or brands, working with the same set of products and infrastructure.
Such "brands" are typically also channels.

Typically, you can define per channel:

- different set of available products
- different currencies and/or prices
- available language(s)

In the end, each of your orders should be aware of which channel has it been placed, therefore you can measure
the performance of each sales channel.

## The Current Channel

Vanilo doesn't know which channel your application is operating in, because that depends on your application: it can be
based on the domain, the URL, the logged in user, etc.

The `ChannelContext` is the place where your application can tell Vanilo what the current channel is:

```php
use Vanilo\Channel\Contracts\ChannelContext;

$context = app(ChannelContext::class);

$context->exists(); // Whether there is a current channel
$context->id();     // The id of the current channel, or null
$context->channel(); // The current Channel model, or null
```

The context is always available, but having a channel in it is optional. If your shop doesn't use channels, then there's
nothing to do: `exists()` returns false, `id()` and `channel()` return null.

> `exists()` and `id()` don't query the database. If the id you've set belongs to no channel, then `exists()` returns true,
> but `channel()` returns null.

When using the entire Vanilo Framework, the current channel has an effect on the following:

- New carts get assigned to the current channel;
- Users only get back [their previous carts](cart.md#carts-and-channels) from the current channel when they log in;
- Orders [created from the checkout](checkout.md#create-order-from-checkout) get the channel of the cart, or the current channel if the cart has none;
- Orders [created from a data array](orders.md#setting-the-channel) get the current channel, unless you pass a `channel_id`.

### Setting The Current Channel

You can pass either a channel or its id to the `set()` method. The most common place for this is a middleware:

```php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Vanilo\Channel\Contracts\ChannelContext;
use Vanilo\Foundation\Models\Channel;

class SetCurrentChannel
{
    public function __construct(private ChannelContext $context)
    {
    }

    public function handle(Request $request, Closure $next)
    {
        $this->context->set(Channel::findByDomain($request->getHost()));

        return $next($request);
    }
}
```

The channel **must be set before the user gets authenticated**, because that's when the user's previous cart gets restored.
Adding the middleware to the `web` group is not enough, since Laravel runs the `auth` middleware earlier. Add your middleware
to the priority list as well:

```php
// bootstrap/app.php
use App\Http\Middleware\SetCurrentChannel;
use Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests;

->withMiddleware(function (Middleware $middleware) {
    $middleware->web(append: [SetCurrentChannel::class]);
    $middleware->prependToPriorityList(before: AuthenticatesRequests::class, prepend: SetCurrentChannel::class);
})
```

Passing null to `set()` explicitly states that there is no current channel. To discard what has been set, use the `forget()`
method.

### Resolving The Current Channel

Instead of setting the channel, you can also register a callback that returns the channel, its id or null. This is useful when
the channel doesn't depend on the request, for example if each channel has its own deployment:

```php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Vanilo\Channel\DefaultChannelContext;
use Vanilo\Foundation\Models\Channel;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        DefaultChannelContext::resolveUsing(fn () => Channel::findBySlug(config('app.channel')));
    }
}
```

The callback runs when the current channel is needed for the first time. The result is kept until the end of the request (or
queued job), unless it's null, in which case the callback runs again the next time.

A channel that was set with the `set()` method takes precedence over the callback. If the channel can change during the
request, then use `set()`.

### Using Another Channel Temporarily

The `within()` method runs a callback in the context of another channel, returns its result, and restores the original
channel afterward:

```php
$cart = app(ChannelContext::class)->within($channel, fn () => Cart::create());
```

> Every other change made to [Laravel's Context](https://laravel.com/docs/13.x/context) in the callback gets reverted as well.

### Queued Jobs And Logs

The id of the current channel is stored in [Laravel's Context](https://laravel.com/docs/13.x/context) under the
`vanilo.channel_id` key. As a consequence:

- queued jobs have the same current channel as the request (or job) that dispatched them;
- the channel id gets added to the log entries.

If a job works with something that belongs to a specific channel, then set the channel explicitly:

```php
public function handle(ChannelContext $context): void
{
    $context->set($this->order->channel_id);
    // ...
}
```

### Using Your Own Channel Context

To take over the control completely, implement the `Vanilo\Channel\Contracts\ChannelContext` interface, and bind your class in
a service provider:

```php
$this->app->scoped(ChannelContext::class, MyChannelContext::class);
```

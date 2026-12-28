# Taxes

The taxes module makes use of the [adjustments](adjustments.md) module,
and can be used to for various tax calculations, like the Sales Tax,
GST and VAT in most countries.

Most countries are using various rates for different types of articles/services.

As an example, in Austria, there are 3 separate VAT rates (as of 2023):

- 20% the standard rate,
- 13% for plants, live animals and animal food, art, wine
- 10% for rental for the purpose of habitation, food, garbage collection, most transportation

## Tax Categories

Tax Categories can be freely defined and assigned to products (buyables) via the `tax_category_id` field.

As an example, food in most countries falls in a different, reduced tax category.
Tax categories don't have rates, since the tax rate of food varies from country to country.

A Tax Category consists of an id, a name and a type.

### Tax Category Type

Each tax category can be assigned, to a broader, generic type, which are:

- Physical Goods
- Digital Goods/Services (E-Services)
- Transport Services
- Telecommunications Services
- Broadcasting Services
- Location-Tied Services
- Intangible/Remote Services
- Real Estate Services
- Event-Related Services

The type field is optional, but certain Tax engines* might need it.

> *: The Cross-border EU VAT engine uses the type to distinguish whether the shipping or
> the billing address country needs to be taken into account when looking up the tax rates.
> Additionally it uses the type to determine whether the reverse-charge schema is appicable.

## Tax Engines

Tax Engines are the basic entry points of tax calculations.
Their primary scope is to return the tax rate based on a taxable, a shipping and/or billing address.
This simple operation may involve complex logic like validating tax identifiers based on the configuration,
merchant attributes and other specific rules.

Vanilo ships with two engines built-in: the "null" and the "simple" driver.

The `vanilo.taxes.engine.driver` configuration tells Vanilo which engine to use.

### The No-Tax Scenario

To **default** driver is `none` that implies the NullDriver, which doesn't do any tax calculation.

This is the _most common scenario_, meaning the product prices are the final, tax-inclusive retail prices,
there are neither cross-border nor net-based pricing implications in the system.

### The Simple Tax Driver

The built-in simple tax driver can be activated by setting the configuration:

```php
// config/vanilo.php
return [
    'taxes' => [
        'engine' => [
            'driver' => 'simple',
        ],
    ],
];
```

This engine will use the rules based on tax categories, tax zones, buyables and tax rates to calculate taxes.

By default, the simple driver uses the billing address for looking up the tax zone. To use the shipping address instead,
set the `vanilo.taxes.engine.use_shipping_address` config value to **true**.

### Custom Tax Engine

To use your custom tax engine, create a class, that implements the `TaxEngineDriver` interface. Its `resolveTaxRate()` method
returns the [tax rate](#tax-rates) to apply, or null if there's none:

```php
namespace App\Taxes;

use Vanilo\Contracts\Address;
use Vanilo\Contracts\Billpayer;
use Vanilo\Taxes\Contracts\Taxable;
use Vanilo\Taxes\Contracts\TaxEngineDriver;
use Vanilo\Taxes\Contracts\TaxRate;

class CanadianTaxEngine implements TaxEngineDriver
{
    public static function getName(): string
    {
        return 'Canadian Sales Tax';
    }

    public function resolveTaxRate(Taxable $taxable, ?Billpayer $billpayer = null, ?Address $shippingAddress = null): ?TaxRate
    {
        // Find and return the tax rate based on the arguments
    }
}
```

Register the engine in your application's service provider:

```php
// app/Providers/AppServiceProvider.php
use App\Taxes\CanadianTaxEngine;
use Vanilo\Taxes\Facades\TaxEngine;

public function boot()
{
    TaxEngine::extend('canada', CanadianTaxEngine::class);
}
```

To activate the driver, set the driver in the configuration:

```php
// config/vanilo.php
return [
    'taxes' => [
        'engine' => [
            'driver' => 'canada',
        ],
    ],
];
```

## Tax Rates

Tax rates contain the final rules for tax calculation, including the rate that needs to be applied to
the product/service.

The tax engine (driver) will use its own logic to look up the tax rate for a given scenario (cart, checkout, order),
based on the shipping/billing address, [tax zone](zones.md), merchant config, buyable items, etc.

The tax rate will then be passed to the selected tax calculator, and Vanilo will apply the tax as
[adjustment](adjustments.md) to the cart/order and/or its items.

A tax rate consists of a:

- Tax Category;
- Taxation [Zone](zones.md);
- Validity date range (optional);
- Rate (%);
- Calculator, and
- Configuration (array stored as json).

The configuration is required for the calculator, and is specific to the selected tax calculator.
The configuration will be passed over to the calculator when calculating taxes.

## Calculators

The actual calculation is being done by the specific tax calculators that serve as bridges
between the Tax and the [Adjustment](adjustments.md) system.

Calculators receive the tax subject and the configuration from the tax rate and calculate the tax amount(s).

Their configuration is crucial, and can vary from one tax system to the other.
As an example, the Canadian Sales Tax Calculator needs to receive 3 values, the HST, GST and PST rates to
be able to calculate. The simple calculator requires a rate.

Therefore, each calculator has to define its own configuration schema.

The following calculators are shipped with Vanilo:

| ID                       | Description                                                                | Configuration               |
|:-------------------------|:---------------------------------------------------------------------------|:----------------------------|
| `none`                   | Doesn't calculate any tax                                                  | -                           |
| `default`                | Calculates the tax based on the rate. The tax can be included in the price | `rate`, `title`, `included` |
| `embedded_tax_deduction` | Deducts the tax that the price contains                                    | `rate`, `title`             |
| `deductive`              | Deprecated, use `embedded_tax_deduction` instead                           | `rate`, `title`, `included` |

> The `deductive` calculator is **deprecated as of v6.2**, and will be removed in Vanilo 7.
> See [how to replace it](#replacing-the-deductive-calculator).

To use your own calculator, implement the `Vanilo\Taxes\Contracts\TaxCalculator` interface, and register the class in your
application's service provider:

```php
use Vanilo\Taxes\TaxCalculators;

TaxCalculators::add('canadian_sales_tax', CanadianSalesTaxCalculator::class);
```

### Deducting Taxes From Gross Prices

If your prices include the tax, but some of your sales are tax-free, then the tax needs to be deducted from the price.

As an example, a German shop sells a product for 119, which includes 19% VAT. Customers in Germany pay 119, but if the product
gets exported to Switzerland, then no German VAT applies, and the customer pays 100.

To achieve this, create a tax rate for the [zone](zones.md) of the export countries, and use the `embedded_tax_deduction`
calculator:

```php
use Vanilo\Taxes\Models\TaxRate;

TaxRate::create([
    'name' => 'Export',
    'rate' => 0,
    'tax_category_id' => $standardRate->id,
    'zone_id' => $nonEuCountries->id,
    'calculator' => 'embedded_tax_deduction',
    'configuration' => ['rate' => 19, 'title' => 'German VAT deduction'],
]);
```

> The `rate` in the configuration must be the rate that **your prices include**, and not the rate of the destination country.

Exports depend on the destination of the goods, therefore set the simple tax driver to
[use the shipping address](#the-simple-tax-driver).

The calculator uses the [`EmbeddedTaxDeduction`](adjustments.md#deducting-embedded-taxes) adjuster.

#### Replacing The Deductive Calculator

The `deductive` calculator doesn't deduct the correct amount from gross prices. With a price of 119 and a rate of 19%, the
results are:

| Calculator                          | Adjustment | Total |
|:------------------------------------|:-----------|:------|
| `embedded_tax_deduction`            | -19        | 100   |
| `deductive`                         | -22.61     | 96.39 |
| `deductive` with `included` enabled | -19        | 119   |

If any of your tax rates use the `deductive` calculator, change them to `embedded_tax_deduction`, and remove `included` from
their configuration. The tax amounts will change, as shown above.

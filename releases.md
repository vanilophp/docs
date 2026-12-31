# Release Notes

> For upcoming releases refer to the [Roadmap](roadmap.md).

## 6.2.0
##### 2026-12-31

- Changed the minimum Laravel versions to v12.77 and v13.46, respectively
- Added PHP 8.6 support
- Added the `channel_id` field to carts (foundation) and the possibility to scope carts by channel (opt-in)
- Added the `ChannelContext` interface and its default implementation to the Channel module, that tells which channel (if any) the application is operating in. It stores the channel id in Laravel's Context
- Added the overridden `createFromDataArray()` method to Foundation's `OrderFactory` which taps into it and sets the order's channel id from the context if not explicitly passed in the data array
- Added the `restorableForUser` scope to the Cart model, that defines which carts can be restored/merged when the user logs in
- Added the `InvalidCartItemQuantityException` that gets thrown when attempting to save a cart item with a negative quantity
- Changed the Foundation cart: new carts get assigned to the channel in the `ChannelContext` (if any), and only the user's carts from the same channel get restored/merged on login. If there is no current channel, then only the carts without a channel. Existing carts have no channel, thus they won't be restored/merged within a channel
- Changed the Foundation `OrderFactory::createFromCheckout()` method to copy the channel of the cart to the order with fallback to the `ChannelContext` (if any)
- Changed the merging of carts on login to skip the items with a quantity below 1
- Added the possibility to pass the `is_published` field as an attribute to `Translation::createForModel()` and set it on the model, and not as the `fields.is_published`
- Added the `EmbeddedTaxDeduction` adjuster with the aim of applying tax deductions to gross priced items
- Added the `EmbeddedTaxDeductionCalculator` (`embedded_tax_deduction`) that deducts the tax contained in gross prices
- Added the support for net-based thresholds to the `SimpleShippingFee` adjuster
- Added the `ItemTaxes` helper class that sums the taxes that are added on top of the prices of the items of an adjustable
- Added the `foundation.shipping_thresholds_exclude_taxes` config option (default: `false`). When enabled, the built-in shipping fee calculators compare the items total without the taxes
- Added the `WeightBasedShippingFeeCalculator` (`weight_based_fee`) and the `WeightBasedShippingFee` adjuster. The fee is the price of the configured weight range that the weight of the cart/order belongs to
- Added the `ShippingWeightChecker` to the `AvailableShippingMethods` class: shipping methods with a weight based fee aren't offered if none of their ranges cover the weight of the checkout. Can be turned off with `withoutWeightCheck()`
- Added the `ShippingWeight` utility class (support) that tells the weight of a checkout, cart, order or product
- Added the `vanilo.checkout.default.length_unit` config key which defaults to 'cm'
- Deprecated the `SimpleTaxDeduction` adjuster due to its possibly incorrect calculations, and potential for confusion
- Deprecated the `DeductiveTaxCalculator` in favor of the `EmbeddedTaxDeductionCalculator` - will be removed in Vanilo 7
- Fixed the possibility of having cart items with negative quantities, which decreased the cart total
- Fixed the possibility of generating duplicate order numbers with the `TimeHashGenerator` within the same PHP process
- Fixed the `weight()` method of the checkout, which ignored the weight of the products and the item quantities
- Fixed the inverted "at least one product has to match" shipping category condition in the `ShippingCategoryChecker`: methods were offered if no product matched, and weren't if two or more did
- Fixed the missing Snapshot module from Foundation's box configuration
- Fixed deprecation notices [#212](https://github.com/vanilophp/framework/pull/212); Thanks [Andréas Lundgren](https://github.com/adevade)

## 6.1.0
##### 2026-11-06

- Added MySQL 9.7 support
- Added the `cart_id` field to the `orders` table along with a unique constraint. The scope is to prevent two orders from a single cart when a race condition occurs.
- Added the `findByCartId` method to the `Order` model
- Added the **Snapshot** module
- Added the `issuedRequests` relation to the `Payment` model
- Added the opt-in `RestoresPaymentRequestFromSnapshot` interface
- Added file attachment support (via the `attachments` media collection) to the Foundation `Product`, `MasterProduct` and `MasterProductVariant` models
- Added support for configurable thousand separator (`vanilo.foundation.currency.thousand_separator`) used by the `format_price()` helper function
- Changed the minimum Laravel versions to v12.69.0 and v13.30, respectively
- Fixed a rare cart bug where, with `preserve_for_user` and `merge_duplicates` enabled, merging on login picked the current session cart instead of the previous one

## 6.0.0
##### 2026-09-25

- Dropped PHP 8.3 support
- Dropped Laravel 10 & 11 support
- Changed the minimum Laravel 12 version to v12.61.1
- Changed the minimum Laravel 13 version to v13.12
- Changed the minimum konekt/address module requirement to v3.9 (adds the `notes` field to addresses)
- Dropped MySQL 5.7 support (it still works, but it is no longer included in the CI tests)
- Dropped MySQL 8.0 support (it still works, but it is no longer included in the CI tests)
- Added explicit MySQL 8.4 support (being actively tested against in the CI)
- Added the konekt/xtend package dependency (v2.0) to the contracts and support modules
- Added vanilo/support dependency to the adjustments module
- Added the `Rounding` class that acts as a system-wide, configurable rounding handler
- Added rounding to all tax and the percentage discount adjusters (via Support\Rounding)
- Added the `is_active` field to the `Taxon` model/table
- Added the `activeRootLevelTaxons()` method to the `Taxonomy` model
- Added the `activeChildren` relationship to the `Taxon` model
- Added the `excerpt` and `description` fields to the `Property` model/table
- BC: Added the `getCart()` method to the `CartItem` interface
- Added the `LineItem` interface (Contracts)
- Added the `LineItemType` interface (Contracts)
- Added the `LineItemTypes` registry class (Support)
- Added `Taxable` and `Buyable` to the ShippingMethod model (Foundation)
- Added support for shipping line items, where the Buyable is a ShippingMethod (opt-in via the `foundation.use_shipping_lines` config flag)
- Added `usage_count` and `last_usage_at` fields to shipping methods
- Added the update of shipping method's usage count both for line-based and adjustment-based shipping fee modes
- Added the `feature()`, `feature_is_enabled()`, and `feature_is_disabled()` helpers
- Added the `WITHDRAWN` order status
- Added the `OrderStateChangedToPending` and `OrderWasWithdrawn` events
- Added the `taxonsIn()` and `firstTaxonIn()` methods to the `HasTaxons` trait.
- Changed the order of tax and promotion calculations so that promotions are applied before taxes
- Changed the Postgres testing policy to use v15 and v18
- Changed the Tax adjusters to take the adjusted amount as base for the tax calculation (taking discounts and other adjustments into account)
- BC: Added the `total()` method to the `Adjustable` interface
- BC: Changed the implementation of the `TaxCalculators` to comply with the Extend's Registry interface
- BC: Changed the `TaxCalculator` interface method signatures:
  - The `calculate()` method now requires the `$subject` argument to be an instance of `Adjustable` (instead of `?object`)
  - The `getAdjuster()` method has `?Adjuster` return type instead of `?object`
  - The interface extends the `Registerable` interface
- BC: Changed the `TaxEngineDriver` interface to extend the `Registerable` interface
- BC: Changed the OrderFactory to use `ref`/`parent_ref` fields internally, instead of `id`/`parent_id` for setting `order_item.parent_id` relationships on the fly
- Changed the OrderFactory to remove the `ref`, `parent_ref`, and `parent_id` fields from raw order items before saving them to the database. These fields are not persisted and should only be used internally.
- Fixed errors in a possible race condition scenario (cart, adjustments)
- Fixed the stale data issue when removing adjustments by type from a relation-based adjustment collection

---

## 5.0.0
##### 2025-09-03

- Dropped PHP 8.2 Support
- Changed the minimum Laravel 10 version to v10.48
- Added Laravel 12 Support
- BC: Added the `getBuyable()` method to the `OrderItem` interface
- BC: Added the `addSubItem()`, `getRootItems()` and `getState()` methods to the Cart interface
- BC: Added the `$forceNewItem` (default false) parameter to the `Cart::addItem()` method
- BC: Added the following methods to the CartItem interface:
    - `hasParent()`
    - `getParent()`
    - `hasChildItems()`
    - `getChildItems()`
- BC: Added the `getOriginalPrice()` and `hasAHigherOriginalPrice()` methods to the Buyable interface
- BC: Added the `isShippable()` method to the `CheckoutSubjectItem` interface
- BC: Added the `getShippableItems()` method to the `CheckoutSubject` interface
- BC: Added the `getName()` method to the `Carrier` interface
- BC: Added the following methods to the `ShippingMethod` interface:
    - `hasShippingCategory()`
    - `getShippingCategory()`
    - `getShippingCategoryMatchingCondition()`
- BC: Added the following methods to the `ProductState` interface:
    - `isListable()`
    - `isViewable()`
    - `isBuyable()`
    - `isInScope()`
    - `getListableStates()`
    - `getViewableStates()`
    - `getBuyableStates()`
    - `getStatesOfScope()`
- Added the `unlisted` product state
- Added the `ProductAvailabilityScope` enum class with `listing`, `viewing` and `buying` values
- Added the `gtin` field to the products and master product variants tables
- Fixed the missing float cast of the order item's price field
- Fixed PHP 8.4 deprecation notices
- Added support for calculating item-level promotions on checkout
- Added ETA fields to Shipping Methods
- Added Shipping Categories
- Added shipping category and matching condition fields to the shipping methods table
- Added a customizable Shipping Method eligibility checker class
- Added the Order::inChannel() scope (Foundation)
- Added the Video module
- Added the Translation module
- Added the `HasVideos` trait to the `Product`, `MasterProduct`, `MasterProductVariant`, `Taxon` and `Taxonomy` models in the Foundation module
- Added the possibility to extend the `Features` helper
- Added the MultiLanguage feature configuration wrapper
- Added the `StaggeredDiscount` promotion action type
- Added the `Sale` and `SaleItem` interfaces to the contracts module
- Changed the `Order` and `OrderItem` interfaces to extend the new `Sale` and `SaleItem` interfaces from the contracts module
- Changed the TimeHash order number generator to use uppercase by default
- Added the `extra_digit` flag to the Time Hash generator that created 4+4+4 char number (eg. "77IG-13T3-5FH9") instead of 3+4+4 ones (eg. "77I-13TX-C002")
- Fixed issue where the `linkable` pointed to a missing product thus returning null
- Added the following methods to the `ProductSearch` class:
    - `excludingSkus()`
    - `forListing()` - static factory method that initializes with a `listable` global scope
    - `forViewing()` - static factory method that initializes with a `viewable` global scope
    - `forBuying()` - static factory method that initializes with a `buyable` global scope
- Added SubItem support to the cart items
- Added SubItem support to the order items
- Added the `items.shippable_by_default` configuration option (default: null) which is used to determine whether a cart item is shippable or not by default
- Added the dual-field logic + Enum conversion to the MasterProductVariant model's `state` field
- Fixed linked products retrieval: linked products with the same ID but a different type are now returned correctly
- Removed the enum constraint from the `product.state` database field
- Marked the `Carrier::name()` method as deprecated in favor of the `getName()` method

---

## 4.2.1
##### 2025-05-12

- Improved PHP 8.4 compatibility by [Oli Mortimer](https://github.com/olimortimer) in [#202](https://github.com/vanilophp/framework/pull/202)

## 4.2.0
##### 2024-12-14

- Added PHP 8.4 support
- Added the Promotion module with promotions, actions, rules and coupons support
- Added a listener to recalculate shipping fees after a `PaymentMethodSelected` event (Foundation)
- Added the `PercentDiscount` adjuster class
- Added `domain` field to the orders table
- Added then automatic completion of `$order->domain` from the current request to the OrderFactory
- Added the `promotions_total` attribute getter to the Foundation `Order` model
- Added the search engine and inventory feature configuration wrappers
- Added the `OrderBillpayerUpdated` event
- Added the `OrderShippingAddressUpdated` event
- Various fixes

## 4.1.0
##### 2024-07-11

- Added the `includeVariants()` method to the ProductSearch class ⚠️ DOES NOT WORK ON POSTGRES (YET) ⚠️
- Added the `priceGreaterThan`, `priceLessThan` and `priceBetween` methods to the ProductSearch class by [Matima](https://github.com/mahdirezaei-dev) in [#176](https://github.com/vanilophp/framework/pull/176)
- Added the `Macroable` trait to the `ProductSearch` class
- Added the unidirectional links feature
- Added the `isUnidirectional()`, `isOmnidirectional()` and `isEmpty()` methods to the `LinkGroup` class
- Added the `pointsTo()` method to the `LinkGroupItem` class
- Added the possibility to retrieve the link items directly using `linkItems()` method as `Get::the($type)->linkItems()->of($model)`
- Added the `link_items` helper, shortcut to Get::the()->linkItems()
- Added the possibility to force new link group creation using the `new()` method of the `Establish` class
- Added support for configurable decimal separator used by the `format_price()` helper function
- Added the discountable shipping fee calculator
- Added the `taxes_total`, `shipping_total` and `total` attribute getters to the Foundation `Order` model
- Added the following getters to the default Billpayer model (proxies down to the underlying address):
  - `country_id`
  - `province_id`
  - `postalcode`
  - `city`
  - `street_address` (fetches $billpayer->address->address) - can't use `address` since that collides with the address() relation
  - `address2`
  - `access_code`
- Added the following content fields to the Taxon model/table:
  - `subtitle`
  - `excerpt`
  - `description`
  - `top_content`
  - `bottom_content`
- Fixes
 
## 4.0.1
##### 2024-04-25

- Removed the Doctrine DBAL dependency

## 4.0.0
##### 2024-04-25

- Dropped PHP 8.0 & PHP 8.1 Support
- Dropped Laravel 9 Support
- Dropped Enum v3 Support
- Added PHP 8.3 Support
- Added Laravel 11 Support
- Changed minimum Laravel version to v10.43
- Changed minimal Enum requirement to v4.2
- Changed minimal Address module requirement to v3.3
- Upgraded to Konekt Address, Customer and User modules to v3
- Upgraded to Laravel Media Library v11
- Removed the Vanilo v2 `Framework` namespace compatibility layer
- Removed the throwing of `CartUpdated` event when destroying a cart (`CartDeleting` and `CartDeleted` remains)
- Removed the deprecated `BuyableImageSpatieV7` and `BuyableImageSpatieV8` traits
- Added the `SimpleTaxDeduction` adjuster
- Added Cart item configuration support (different configurations constitute separate cart items) to the `Cart::addItem()` method
- Added the `currency` field to the orders table
- Added the following fields to the Channel model/table:
  - `currency`
  - `language`
  - `domain`
  - billing fields (emitter's data)
  - `billing_zone_id`
  - `shipping_zone_id`
  - `theme`
  - `color`
- Added `ProductSearch` features:
  - added the optional $limit parameter to the `getResults()` method
  - added the `orderBy()` method
  - added the `slugEquals()` method: it takes into account other query parameters as well, whereas the findBySlug solely queries by the given slug
- Added the `payment_method_id` to the orders table
- Added the processing of the `payment_method_id` field to the OrderFactory (Foundation)
- Added the `BillpayerChanged` checkout event
- Added the `is_hidden` field to the `Property` model
- Changed the behavior of assignPropertyValues/assignPropertyValue methods so that it throws an `UnknownPropertyException` when passing an inexistent property slug
- Added the `withImages` and `withChannels` methods to the product search class (eager loads media)
- Added the `channelables` table for being many-to-many polymorphic relationships with channels and arbitrary models
- Added the `mapInto()` method to the `RelationAdjustmentCollection` class, which forwards the call to the underlying Eloquent collection
- Added the `Zoneable` support to the Foundation PaymentMethod class
- Added the `Channelable` behavior to Foundation Product, MasterProduct, PaymentMethod, ShippingMethod and Taxonomy classes
- Added and extended Foundation Channel model that contains the known relationships to the "channelable" models
- Added the `withinChannel[s]` methods to the ProductSearch class
- Added the `Features` accessor class, which is a syntactic sugar for areas of the configuration
- Added `isZoneRestricted()` & `isNotZoneRestricted()` helper methods to the `ShippingMethod` class
- Added the payment dependent shipping fee calculator
- Added the `units_sold` and the `last_sale_at` attributes to the master product model (SUM/MAX from variants)
- Added the `Stockable` interface (Contracts)
- Added the `Stockable` interface to the `Product` and `MasterProductVariant` models
- Added the `backorder` field to products and product variants
- Added the `type` field to the TaxCategory model
- Added the `Taxable` interface
- Added the `Taxable` implementation to Foundation's CartItem, Product and MasterProductVariant classes
- Added the extendable `TaxEngine` (facade) that can resolve tax rates from taxables, billing/shipping addresses (a place for various country-specific taxation drivers)
- Added the `Merchant` interface
- Added the `DefaultTaxCalculator` class - calculates simply by rate
- Added the `DeductiveTaxCalculator` class similar to the default one, but it deducts the amount
- Added the `CalculateTaxes` listener to cart update and shipping address change events
- Added the `Merchant` DTO class, that complies with the common, v4 `Merchant` interface
- Added the `Address` DTO class (implements the `Address` interface)
- Added the `AdjusterAliases` class that for decoupling FQCNs from the database
- Added automatic mapping of adjuster FQCN <-> aliases when saving an adjustment into the DB and when calling the `getAdjuster()` method
- Added the `itemsPreAdjustmentTotal()` method to the Foundation's adjustable Cart model
- Added the `replacePropertyValues()` and `replacePropertyValuesByScalar()` methods to the `HasPropertyValues` trait
- BC: Added the following methods to the `PropertyValue` interface:
  - `findByPropertyAndValue()`
  - `getByScalarPropertiesAndValues()`
- BC: Added the mixed return type to the `getCastedValue` method of the `PropertyValue` interface
- BC: Added the `findBySku()` method to the `Product` and `MasterProductVariant` interfaces
- BC: The `MasterProduct` interface no longer extends the `Product` interface
- BC: The `Checkout` interface now extends the `ArrayAccess` and the `Shippable` interfaces (until here, only the concrete classes have implementation it)
- BC: Added cart and order item models to the Relation morph map: the `adjustable_type` field in the `adjustments` table needs to be converted!
- BC: Added the `?CheckoutSubject` return type to the `getCart()` method of the `Checkout` interface
- BC: Changed `Checkout::getShippingAddress()` return type to be nullable
- BC: Added the void return type to `Checkout::setShippingAddress()`
- BC: Added the following methods to the Checkout interface:
  - `removeShippingAddress()`
  - `getShipToBillingAddress()`
  - `setShipToBillingAddress()`
  - `getShippingMethodId()`
  - `setShippingMethodId()`
  - `getPaymentMethodId()`
  - `setPaymentMethodId()`
  - `getNotes()`
  - `setNotes()`
  - `clear()`
  - `getShippingAmount()`
  - `setShippingAmount()`
  - `getTaxesAmount()`
  - `setTaxesAmount()`
  - `itemsTotal()`
- BC: The unused `$config` parameter has been removed from the `RequestStore` checkout driver constructor
- BC: Removed the following traits from the Checkout module:
  - `HasCart`
  - `ComputesShipToName`
  - `FillsCommonCheckoutAttributes`
- BC: Added the `deleteByType()` and `clear()` methods to the `AdjustmentCollection` interface
- BC: Added the `getAddress2()` method to the `Address` interface
- BC: The `Adjustable::itemsTotal()` has been renamed to `preAdjustmentTotal()`
- BC: The `invalidateAdjustments()` method has been added to the `Adjustable` interface
- BC: The `exceptTypes()` method has been added to the `AdjustmentCollection` interface
- BC: The `AdjustmentType` interface extends the `EnumInterface`
- BC: Added the `isNotIncluded()` method to the `Adjustment` interface
- BC: Changed the behavior of `AdjustmentCollection::total()`:
  1. it ignores "included" adjustments by default,
  2. to incorporate the "included" adjustments pass true to the method: `$adjustments->total(withIncluded: true)`
- BC: Changed the `TaxRate` interface so that it extends the `Configurable` interface
- BC: Added the `itemsTotal()` method to the `CheckoutSubject` interface
- BC: Added argument and return types to all `Cart` and `CartManager` interface methods
- BC: Added the `findOneByZoneAndCategory` static method to the `TaxRate` interface
- BC: Changed the ShippingFeeCalculator, Carrier and Shipment interfaces to Configurable & Schematized
- BC: Changed the `CheckoutSubjectItem` interface into Configurable & Schematized
- BC: Added the `$hooks` and `$itemHooks` parameters to the `OrderFactory` interface
- BC: Changed the `OrderItem` interface into Configurable
- BC: Added 7 methods to the `OrderItem` interface
- BC: Added the `getLanguage()`, `getFulfillmentStatus()` and `itemsTotal()` methods to the `Order` interface
- BC: Added to float return type to the `total()` method of the `Order` interface
- BC: The `OrderStatus` and `FulfillmentStatus` interfaces extend the `EnumInterface`
- BC: Added the `getConfigurationSchema()` method to the `Configurable` interface
- BC: Changed the `PaymentMethod` interface into Configurable
- BC: Added the `getRemoteId()` method to the `PaymentRequest` interface
- BC: Added the following methods to the `Payment` interface:
  - `getSubtype()`
  - `hasRemoteId()`
  - `getRemoteId()`
  - `isOffline()`
- BC: Added the `getTransactionAmount()` method to the `PaymentResponse` interface
- BC: Added the `transactionHandler()` method to the `PaymentGateway` interface (**experimental** feature)
- BC: Added the `svgIcon()` static method to the `PaymentGateway` interface
- BC: Added the following methods to the `Payable` interface:
  - `getNumber()`
  - `getPayableRemoteId()`
  - `setPayableRemoteId()`
  - `findByPayableRemoteId()`
  - `hasItems()`
  - `getItems()`
- BC: The return type of the `getNumber()` method of the Order interface is no longer nullable
- BC: Added the `getCalculator()` & `estimate()` methods to the `ShippingMethod` interface
- BC: The `Channel` interface extends the `Configurable` interface
- BC: Added the following methods to the `Channel` interface:
  - `getLanguage()`
  - `getCurrency()`
  - `getDomain()`
  - `getMerchant()`
  - `getBillingCountries()`
  - `getShippingCountries()`
- Deprecated the `PaymentMethod::getConfiguration()` in favor of `configuration()`
- Deprecated the `PaymentResponse::getAmountPaid()` method in favor of `getTransactionAmount()`
- Added a series of **experimental** transaction-style interfaces. They shouldn't be used yet, but
  have been added so that they can be implemented during the v4.x lifecycle without breaking existing implementations
- Added the `Schematized` interface
- Added the nette/schema package requirement (v1.2.5+)
- Fixed possible null return type on Billpayer::getName() when is_organization is true but the company name is null
- Fixed the remnant orphan cart adjustments in the database during cart to order transformation

---

## 3.8.1
##### 2023-10-09

- Fixed the hinting of `Taxon` interface in the `ProductSearch` class (#163)
- Changed the visibility of `ProductSearch` properties  from `private` to `proteced` (#161)

## 3.8
##### 2023-05-24

- Added the `ofUser()` scope to the base Order model
- Added missing Payment Status magic comparison annotations to the interface/model
- Added the `hasRemoteId()`, `getRemoteId()` and `isOffline()` helper methods to the Payment model (v4 interface candidates)
- Added the `link_type_exists()` helper function (to be used in blade templates)

## 3.7
##### 2023-04-04

- Added the `OrderProcessingStarted` event
- Added the following order item events: `OrderItemShipped`, `OrderItemPickedUp`, `OrderItemsIsReadyForDelivery`, `OrderItemsIsReadyForPickup` and `OrderItemHasBeenPutOnHold`
- Changed the visibility of the `OrderFactory::callHook` method from `private` to `protected`
- Added the Taxes module with: tax categories, tax rates and calculators
- Added `tax_category_id` field to products/master products/variants
- Added the `SimpleTax` adjuster (it calculates the tax amount based on a flat rate in %)
- Added the extended `CartItem` and `OrderItem` models to Foundation that are `Adjustable`
- Added the `fromKeyValuePairs` static factory and `getDetail()` methods to the DetailedAmount Dto class
- Added the `carrier_cost`, `label_url` and `label_base64` fields to the shipments table/model
- Added feature to assign shipments to order items, and vice versa (Foundation)
- Added optional hooks (callbacks) support to order items creation in the order factory class
- Added item adjustments total to the order grand total (Foundation)
- Added the `benefit` adjusmtent type
- Added the experimental `ProductSearch` class to replace ProductFinder with a multi-model (products + masters) variant
  - Added the required konekt/search v1.2+ dependency
- Changed the minimal Address module requirement to v2.7.1
-  Added getRemoteId to NullRequest (PaymentRequest interface v4 method candidate)
- Added testing against MySQL 8.0 (besides v5.7)

## 3.6
##### 2023-03-07

- Added Laravel 10 support
- Added the `CartCreated`, `CartUpdated`, `CartDeleted` and `CartDeleting` events
- Added master product & variant (Foundation) to the morph map
- Added the `processing` order status enum value
- Added the `ready_for_pickup` fulfillment status enum value
- Added the `DetailedAmount` interface (Contracts) and its Dto (Support)
- Added Zone support to shipping methods (optional)
- Added the `Order::getLanguage()` method
- Added the `ShippingMethodSelected` checkout event
- Added Shipping fee calculator support
- Added the flat fee shipping fee calculator (Foundation)
- Added a listener (Foundation) that calculates the shipping fee on checkout shipping method change
- Added the following fields as recognized, regular fields of the checkout:
  - `shipping_method_id`
  - `payment_method_id`
  - `ship_to_billing_address`
  - `notes`
- Added `ArrayAccess` to the CheckoutManager and to the Checkout Stores
- Added `Shippable` to the CheckoutManager and to the Checkout Stores
- Added the `vanilo.checkout.default.weight_unit` config key which defaults to 'kg'
- Added the following methods to the Checkout implementations (Manager, Stores but not the interfaces):
  - `getShipToBillingAddress()`
  - `setShipToBillingAddress()`
  - `getShippingMethodId()`
  - `setShippingMethodId()`
  - `getPaymentMethodId()`
  - `setPaymentMethodId()`
  - `getShippingAmount()`
  - `setShippingAmount()`
  - `getTaxesAmount()`
  - `setTaxesAmount()`
  - `getNotes()`
  - `setNotes()`
- Added optional hooks (callbacks) support to the `OrderFactory::createFromDataArray()` method
- Added `payable_remote_id` field with getter/setter methods to the Foundation Order model
- Added implementation of the `Adjustable` interface to the Foundation Order model
- Added the copying of checkout/cart adjustments to the order created by the Foundation OrderFactory
- Added `int` cast to OrderItem::quantity property
- Added `dimensions()` and `hasDimensions()` methods to the `MasterProductVariant` model
  Added the `Dimension` DTO class in the support module (provides a default implementation for the same name interface)
- Added the vanilo/support ^3.6 dependency to the Product module
- Added the `subtype` field and the `getSubtype()` method to the `Payment` model
- Added the `DeleteCartAdjustments` listener on `CartDeleting` event
- Added the `CalculateShippingFees` listener connected to shipping address/method change and cart updated events
- Added the `clear()` method to `AdjustmentCollection` implementations
- Added the `invalidateAdjustments()` method to `Adjustable` implementations
- Added the `shippingAdjustmentsTotal()`, `taxAdjustmentsTotal()` and `promotionAdjustmentsTotal()` methods to the Adjustable Cart model in foundation
- Refactored the internals of the Checkout stores (session and request)
- Changed the return value of `Product::dimension()` to be a `Dimension` object from the support package instead of an anonymous class object
- Changed minimum Address module requirement to v2.5
- Fixed the data loss issue when using the session checkout driver with cookie session driver in Laravel

## 3.5
##### 2023-02-23

- Added the `description` and `state` fields to the master product variants table
- Added the Address comparison utility
- Added the `reference_number` field to the shipments model
- Added the `shippables` many-to-many, polymorphic relationship.  
  It allows all the following scenarios:  
  a) shipping one order in one shipment  
  b) shipping one order in multiple shipments  
  c) shipping multiple orders in one shipment
- Added `Shipment::orders` and `Order::shipments` to the Foundation models
- Added the `FulfillmentStatus` enum to the Orders module
- Added `fulfillment_status` to the `orders` and `order_items` tables
- Added `language` field to orders
- Added `ordered_at` field to orders (defaults to `created_at` unless explicitly specified)
- Added `shippingMethod` and `customer` fields/relations to the extended (Foundation) Order model
- Changed the random number algo in `TimeHash` generator from `mt_rand` to `random_int` for a decreased collision probability
- Fixed the `Carrier::name()` method to overcome accessor infinite loop
- Fixed the address creation with order factory when passing an explicit address type

## 3.4
##### 2023-01-25

- Added the `MasterProdcutVariant::findBySku()` method
- Added the `Product::findBySku()` method
- Added the `ConfigurableModel` trait
- Added processing of `configuration` to the order factory, if the checkout item is a configurable
- Added `Configurable` to the `CartItem` model (incl. implementing the interface)
- Added `Configurable` to the `OrderItem` model (incl. implementing the interface)
- Added the `Configurable` and the `Configuration` interfaces
- Added `Configurable` interface to the `PaymentMethod` model
- Added the missing `ShippingMethod` interface and proxy
- Added `Configurable` interface to the `Carrier`, `Shipment` and `ShippingMethod` models
- Changed the `Carrier`, `Shipment` and `ShippingMethod` models to use the `ConfigurableModel` trait
- Changed the `PaymentMethod` model to use the `ConfigurableModel` trait
- Fixed missing required argument from checkout drivers using the `update()` method

## 3.3
##### 2023-01-05

- Fixed the session checkout store persistence error
- Fixed float conversion of master product variant fields (price, original price and dimensions)
- Changed the product stock field to be cast to float
- Removed the Buyable interface/trait from `Foundation\MasterProduct` - it was conceptually wrong;
- Added `Buyable` to `Foundation\MasterProductVariant`
- Added the `Product::findBySku()` method to the base product class
- Added the `MasterProdcutVariant::findBySku()` method

## 3.2
##### 2022-12-08

- Added forwarding/proxying of method calls and property getters from the Checkout manager to the underlying store
- Added `is_active` flag to shipping methods
- Added `Cart::fresh()` method to the Cart facade
- Added the `is_master_product()` helper function (Foundation)
- Added the `MasterProduct::actives()` and `inactives()` query builder scopes
- Added the `Product::inactives()`query builder scope
- Added an extended `MasterProduct` model (Foundation)
- Changed checkout store resolution to happen via the Laravel DI instead of `new SpecificStoreClass()`
- Changed both built-in checkout stores to save unknown properties as custom attributes on the `update()` method call
- Changed minimum Concord version requirement to v1.12
- Fixed missing implementation parts of the checkout session store


## 3.1
##### 2022-11-07

- Added the Master Product module
- Added the Adjustments module
- Added the extended Adjustable Cart model to `Foundation` (original Cart model still there, intact)
- Added `channel_id` to the extended `Order` model in Foundation
- Added Shipping methods
- Added the `getGatewayName()` method to the PaymentMethod class.
  It can retrieve the gateway name without instantiating it,
  thus gateway configuration errors don't affect it
- Added the `PropertyValue::findByPropertyAndValue('color', 'red')` finder method
- Added the `valueOfProperty()`, `assignPropertyValue()` and `assignPropertyValues()` methods to the `HasPropertyValues` trait
- Added the Sluggable behavior to the Channel model
- Added configuration getter and setter methods to the Channel model
- Added PHP 8.2 Support
- Added Enum 4.0 Support
- Changed minimum Laravel requirement to 9.2
- Changed minimum Konekt module requirements to:
  - Address: 2.2
  - Concord: 1.11
  - Customer: 2.3.1
  - Enum: 3.1.1
  - Laravel Migration Compatibility: 1.5
  - User: 2.4

## 3.0
##### 2022-02-28

- Removed PHP 7.4 Support
- Removed Laravel 6-8 Support
- Removed Admin from "Framework" - it is available as an optional separate package see [vanilo/admin](https://github.com/vanilophp/admin)
- Added Laravel 9 Support (minimum requirement)
- Added PHP 8.1 Support
- Added the Links module
- Added the Shipment module
- Added `original_price` field to products
- Added product dimension (`width`, `height`, `depth`) and `weight` fields
- BC Change: Renamed Framework Module and Namespace to "Foundation"
- BC Change: Renamed `vanilo.framework.*` config values to `vanilo.foundation.*`
- BC Change: Interfaces have been improved with types and extended with methods
- BC: Added the static `findBySlug(string $slug): ?Property;` method to the Property interface
- Switched to monorepo layout: Core modules are all in the monorepo, separated as readonly subtree split in their own repositories

---

## 2.2
##### 2021-09-11

- Dropped PHP 7.3 support
- Stripe, PayPal, Adyen, SimplePay and Netopia payment modules
- Added Payment History
- Improved the Payment Module to work with more gateways
- Added Order print in Admin
- Added show/hide closed orders button to order list in admin
- Several minor fixes and improvements

## 2.1
##### 2020-12-31

- Added PHP 8 Support
- Added Payment module
- Added Primary Image feature
- Added Spatie Media Library v9 Support
- Refactored image handling
- Added images to taxonomies and taxons
- Added option to define separate image conversions per entity type (product, taxonomy, taxon)
- Added the `HasImages` interface - extracted it from `Buyable` (in a compatible manner)
- Added an extended `Order` model (in Framework module) that implements the `Payable` interface
- Added Payment method CRUD
- Added dispatching of order cancelled and completed events when updating their status in the admin panel
- Added `HasImagesFromMediaLibrary` trait (support module) for supporting the new `HasImages` interface
- Deprecated the `BuyableImageSpatieV8` and `BuyableImageSpatieV7` traits
- Added generic NanoId generator utility class to support module
- Added `Order::findByNumber()` method
- Added unique index to `orders.number` field
- Added `Taxon::findOneByParentsAndSlug` method
- Added `Taxonomy::findOneBySlug` method
- Added `taxa` (and `taxons` alias) relationship to `Taxonomy` model
- Added payments, payment statuses, payment methods
- Added gateway registry
- Added Payment factory (creates payment from payables and payment methods)
- Added payment events
- Added payment- gateway, method, request and response contracts
- Added NullGateway
- Changed (reverted) the Product model's route key to the default (id) instead of `slug`. Resolving by slug must be done by the host application.
- Changed the internal implementation of the nanoid order number generator to utilize the generic nanoid generator from the support module
- Changed Payable interface signature (since it wasn't used until 2.1 not considering it as BC)
- Fixed model registration to take into account Concord's `register_route_models` setting

## 2.0 (Framework)
##### 2020-10-31

- Themeable Admin
- PHP 7.4+ (Framework only)

## 2.0
##### 2020-10-11

> All components, except the framework have been released.

- Added Laravel 8 support
- Dropped Laravel 5 support
- Dropped PHP 7.2 support
- BC: Upgrade to Enum v3
- BC: Contracts have been updated (mostly missing return types have been added)
- BC: Renamed getValue() -> getCastedValue() in the PropertyValue module
- Added the Payable interface
- Added the Shippable interface
- Added nanoid style order number generator

---

## 1.2
##### 2020-03-29

- Added Laravel 7 support
- Added PHP 7.4 support
- Dropped PHP 7.1 support
- Combination of PHP 7.4 & Laravel 5.6|5.7 is not recommended
  due to improper order of `implode()` arguments in eloquent-sluggable dependency

## 1.1
##### 2019-11-25

- Fully supports Laravel 6

## 1.0
##### 2019-11-11

- Stable release
- Supports PHP 7.1 - 7.3 & Laravel 5.5 - 5.8
- Added simple product stock
- Added ProductFinder pagination support
- Added Channel Module
- Added custom checkout attributes
- Migration compatibility fixes with bigint user id

---

## 0.5
##### 2019-02-11

- Arbitrary product properties (eg. color, RAM size, Wheel size, etc)
- Product filtering

## 0.4
##### 2018-11-12

- Product Categories
- Cart can be preserved for a user across devices and logins
- Product sales figures (units sold, last sale date)
- Laravel 5.7 Support
- PHP 7.3 Support (tested against RC)
- Lots of UI improvements

## 0.3
##### 2018-08-19

- Product images
- Custom Product attributes in cart
- Settings/Preferences in admin (arbitrary settings can be added)
- Minimum Laravel is 5.5 if using the Framework, due to Spatie Media Library v7 being incompatible with it
- Individual modules (cart, order, product, etc) still support Laravel 5.4

## 0.2
##### 2018-02-19

- Starting with v0.2 there is an upgrade path to the upcoming versions (0.3, etc).
- Support for Laravel 5.6,
- Bugfixes,
- Cart improvements.

## 0.1
##### 2017-12-11

Vanilo v0.1 was the very first Vanilo release ever.
Consider it as a **TECHNOLOGY PREVIEW**.

This version is not yet ready to create applications with. Feel free to
discover it, play with it, and
[submit issues on github](https://github.com/vanilophp/framework/issues).

### What's in it:

- Concord (foundation for customizing E-commerce components)
- Customers
- Products
- Cart
- Checkout
- Orders
- Admin
    - Users
    - Acl (permissions, roles)
    - Extendable

Please note that Vanilo as of v0.1:
- lacks many features,
- features are incomplete,
- there are shortcuts, bugs, TODOs and other nasty things in the codebase,
- even basic concepts are subject to change,
- 0.1 is not intended to be upgradable to v0.2.

Beginning with version 0.2 Vanilo provides a documented [upgrade path](upgrade.md) up to the 1.0
stable release.

For more details on future releases refer to the [Roadmap](roadmap.md).

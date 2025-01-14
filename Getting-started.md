# Documentation

This PHP packages offers an implementation of the 'Zaakgericht Werken' (ZGW) API's, in accordance with the [Gemma standards](https://vng-realisatie.github.io/gemma-zaken/standaard/). The library enables developers to easily integrate and access the ZGW API's of various registries.

## Registry support

| Client | 📥 ZRC | 🗂️ ZTC | 📄 DRC | 🔐 Auth |
|--|--|--|--|--|
| OpenZaak | ✅ `1.5.1` | ✅ `1.5.1` | ✅ `1.5.1` | JWT tokens |
| RxMission | ✅ `1.5.1` | ✅ `1.5.1` | ✅ `1.5.1` | JWT tokens |
| XXLLNC | ✅ `unkown version` | ✅ `unkown version` | ✅ `1.5.1` | Pre-distributed API key |
| DecosJoin | unknown | unknown | unknown | unknown |
| Procura | unknown | unknown | unknown |unknown |

## Before you start

At a high level, this package can be broken down in three elements:

1. Clients: they represent the connection to a registry. For example: OpenZaak.
2. Endpoints: an endpoint within a component. For example: Zaken in the ZRC component or Enkelvoudiginformatieobjecten in the DRC component.
3. Entities: typed objects of data, usually returned from the API. For example a 'Zaak' or Objectinformatie.

Good to know: names of most endpoints and entities are not translated. Some classes therefore have names that is a mix of Dutch and English. 

In most cases you'd:
1. Resolve your client of your choice (e.g. OpenZaak)
2. Access the endpoint you need through the client (e.g. Zaken)
3. Request the entity of your choice through the endpoint (e.g. Zaak)

# Clients

This package supports multiple ZGW 'clients'. A client represents the connection to a registry. For example: OpenZaak. It does not come with a pre-configured client. This will show you how to add and access one.

## Adding a client

Zaaksysteem clients are easily configured and resolved through the `OWC\ZGW\ApiClientManager` class. Every client requires two elements: a collection of URLs and some credentials. For both are designated classes available:

1. `OWC\ZGW\ApiUrlCollection`: contains URLs to the endpoints
2. `OWC\ZGW\ApiCredentials`: contains credentials and (optionally!) SSL certificates

> [!IMPORTANT]
> Decos JOIN has a custom implementation of the `ApiCredentials` class. Use the `OWC\ZGW\Clients\DecosJoin\ApiCredentials` class to correctly set the client secret for the ZRC component.

Add any Zaaksysteem client through the `addClient()` method on the `ApiClientManager`. It requires:

- a unique name, e.g. 'my-oz-client',
- a fully qualified class name of the client implementation,
- the `ApiUrlCollection` instance,
- and the `ApiCredentials` instance.

```php
use OWC\ZGW\ApiCredentials;
use OWC\ZGW\ApiClientManager;
use OWC\ZGW\ApiUrlCollection;

$manager = new ApiClientManager();

$uris = new ApiUrlCollection();
$uris->setApiVersion('1.5.0');
$uris->setZakenEndpoint('https://url.com/zaken/api/v1');
$uris->setCatalogiEndpoint('https://url.com/catalogi/api/v1');
$uris->setDocumentenEndpoint('https://url.com/documenten/api/v1');

$credentials = new ApiCredentials();
$credentials->setClientId('client_id');
$credentials->setClientSecret('client_secret');

$manager->addClient('my-oz-client', OWC\ZGW\Clients\OpenZaak\Client::class, $credentials, $uris);
```

## Accessing a client
After adding a client, you'll be able to access a fully built client through the `getClient(string $name)` method!

```php
// Resolve it by it's name
$client = $manager->getClient('my-oz-client');
```

## Using helper functions
The `ApiClientManager` class has some helper functions which can be accessed after initializing the class. These helper functions are within the `OWC\ZGW` namespace.

1. `apiClient(string $name)`: returns any defined client
2. `apiClientManager()`: returns the `ApiClientManager` class
3. `resolve(string $name)`: quickly access any definition in the container
4. `container()`: returns the internal `DI\Container` instance

### Build a client
The easiest way to build any configured zaaksysteem client:

```php
use function OWC\ZGW\apiClient;

apiClient(string $name): OWC\ZGW\Contracts\AbstractClient
```

All clients inherit from `OWC\ZGW\Contracts\AbstractClient`. 

### ApiClientManager access

```php
use function OWC\ZGW\apiClientManager;

apiClientManager(): OWC\ZGW\ApiClientManger
```

### Container access

Use the `container()` function to access the `DI\Container` instance. This container is used to easily resolve classes. 

```php
use function OWC\ZGW\container;

container(): Di\Container
```

[View the documentation of the PHP-DI container.](https://php-di.org/doc/container.html)

## WordPress integration

This package offers a WordPress settings page integration. With it, clients can be configured by filling in some fields. [View the WordPress documentation](wordpress.md).

## Endpoints

We've added our client(s). [Now lets access an endpoint](endpoints.md)

# Endpoints

The ZGW standard has several endpoints which can be accessed. This will show you how to access them. We'll be using OpenZaak with the 'zaken' endpoint in this example, but it can be exchanged with any of the supported ZGW clients or endpoints.

## Accessing endpoints

The easiest way to access any endpoint is through a Client instance. All (supported) endpoints are available as a method on the Client class. For example:
```php
use function OWC\ZGW\ApiClient;

$openzaakClient = apiClient('my-oz-client');

$zakenEndpoint = $openzaakClient->zaken();
```

### Available endpoints

At the time of writing, the following endpoints are available to most (but not all!) ZGW clients. Remember: the endpoints are available as methods on a client instance.

| 📥 ZRC | 🗂️ ZTC | 📄 DRC |
|--|--|--|
| zaken | zaaktypen | objectinformatieobjecten |
| statussen | statustypen | enkelvoudiginformatieobjecten |
| rollen | roltypen |  |
| resultaten | catalogussen |  |
| zaakeigenschappen | resultaattypen |  |
| zaakinformatieobjecten | informatieobjecttypen |  |
| zaakobjecten | eigenschappen |  |

All of these endpoints are callable as a method on your client. It will return an subtype of the `OWC\ZGW\Endpoints\Endpoint` class.

```php
$zakenEndpoint = $openzaakClient->zaaktypen();
$zakenEndpoint = $openzaakClient->objectinformatieobjecten();
$zakenEndpoint = $openzaakClient->catalogussen();
// etc.
```

### Endpoint support

Not every ZGW client supports every endpoint, so it's a good habit to check for its support:

```php
if ($openzaakClient->supports('zaken')) {
    // here be magic
}
```

## Requesting entities

Most endpoints support three basic operations: `all()`, `filter()` and `get()`.

### All entities

Request all entities through the `all()` method:

```php
$zakenEndpoint = $openzaakClient->zaken();

$zaken = $zakenEndpoint->all();
```

The result will be a `OWC\ZGW\Support\PagedCollection` [(read more about collections)](collections.md). 

### Single entity

Request a single entity through the `get()` method:

```php
$zakenEndpoint = $openzaakClient->zaken();

$zaak = $zakenEndpoint->get('unique-identifier-here');
```

The result will be a `OWC\ZGW\Entities\Entity` [(read more about entities)](entities.md).

### Filtering entities

Request entities which match a given filter. 

```php
$filteredZaken = $zakenEndpoint->filter($filter);
```

The `$filter` has to be of type `OWC\ZGW\Endpoints\Filter\AbstractFilter`. This will give any filter a few basic operations:

```php
use OWC\ZGW\Endpoints\Filter\ZakenFilter;

$filter = new ZakenFilter();

// Add any parameter
$filter->add('myparameter', 'myvalue');

// Check if it exists
$filter->has('myparameter', 'myvalue');

// Or remove it
$filter->remove('myparameter');

```

All endpoints have their own filter implementation with their own methods, in respect to that endpoint. For example the `ZakenFilter` will have a method to add a BSN-number filter:

```php
use OWC\ZGW\Endpoints\Filter\ZakenFilter;

$filter = new ZakenFilter();
$filter->byBsn('111222333');

$zakenByBsnNumber = $zakenEndpoint->filter($filter);
```

### Other methods

Other endpoints might support different methods. Check the [technical docs]() to see which endpoint supports what method.

## Collections and entities

Most operations on an endpoint either return an Entity or a Collection. 

- [Read more about Entities](entities.md)
- [Read more about Collections](collections.md)


# Entities

Data from an endpoint is wrapped in its own entity class (e.g. `Zaak`, `Zaaktype`, `Informatieobjecttype`, etc.). All entities are derived from the `OWC\ZGW\Entities\Entity` class. This way accessing data from a `Zaak` entity works the same as with any other entity.

## Available data

View the [technical documentation](../technical/entities.md) (WIP) to see which properties are available. Alternatively, use the [Gemma standard](https://vng-realisatie.github.io/gemma-zaken/standaard/zaken/#releases) documentation. All property names are equal to the standard.

## Accessing data

All data is exposed through class properties and can be accessed as such.

```php
$zaak = $zakenEndpoint->get('aabbbccddeeff');

var_dump($zaak->omschrijving); // (string) 'aabbbcc'
```

Alternatively use the `getValue(string $name, $default = null)` method. It alows for a default return value if the property is not available.

```php
var_dump($zaak->getValue('this-does-not-exist', false)); // (boolean) false
```

Use the `getAttributeValue(string $name, $default = null)` method if you want to access the _raw_ value, without casting applied (see below).

```php
var_dump($zaak->getAttributeValue('zaaktype')); // (string) 'aaaaa-bbbbb-ccccc'
```

## Castable properties

All properties can be made 'castable'. This means that any value on the Entity can be cast (changed, updated) when setting, getting or serializing that value on the Entity. For example: all date related properties on a `OWC\ZGW\Entities\Zaak` model (e.g. registratiedatum, startdatum, einddatum) are automatically cast to a `DateTimeImmutable` instance. This allows easy formatting when displaying the value or comparing it to other `DateTimeInterface` instances.

```php
$zaak = $zakenEndpoint->get('aabbbccddeeff');

var_dump($zaak->startdatum->format('Y-m-d')); // (string) '2024-11-11'
```

Most properties can be `null`. Make sure to check the value beforehand:
```php
// PHP 7.4 and down
if ($zaak->startdatum) {
    echo $zaak->startdatum->format('Y-m-d');
}

// PHP 8.0 and up
echo $zaak->startdatum?->format('Y-m-d');
```

View the [technical documentation](../technical/entities.md) (WIP) to see which properties are casted to different data types.

## Defined castable properties

All castable properties are defined in the entity class. The property `$casts` stores them in an array. The key is the property name, it's value a qualified class name of the class doing the casting. This class has to either extend `OWC\ZGW\Entities\Casts\AbstractCast` or implement the `OWC\ZGW\Entities\Casts\CastsAttributes` interface.

For example: in the `Zaak` entity, a `Casts\NullableDate` caster has been defined for the `registratiedatum` property. 

```php
<?php

// Code omitted for clarity

class Zaak extends Entity
{
    protected array $casts = [
        'registratiedatum' => Casts\NullableDate::class,
    ];

    //...
}
```

The `NullableDate` makes sure the value is cast to a `DateTimeImmutable` instance whenever it is accessed if it has a valid date value. If not, it's value will be `null`. 

## Adding functionality

All entities support custom functionality through macros. This makes it easy to add additional methods to entities at run time. A macro is a closure that will be executed when it's called. The closure can access the entity through `$this` just like any other method.

```php
use OWC\ZGW\Entities\Zaak;

Zaak::macro('permalink', function () {
    return sprintf(
        '%s/zaak/%s',
        get_site_url(),
        $this->getValue('identificatie', '')
    );
});

var_dump($zaak->permalink()); // (string) 'https://...'
```

### Macro parameters

If needed, additional parameters are also supported:

```php
Zaak::macro('isRegisteredBefore', function (DateTime $date) {
    $registrationDate = $this->registratiedatum;
    if (! $registrationDate) {
        return false;
    }

    return $registrationDate < $date;
});

$date = new DateTime('2012-12-12');

var_dump($zaak->isRegisteredBefore($date));
```

### Static macros

In some cases a static method may be prefered. For example when creating a new entity from a specific set of data. Adding one works exactly the same as a 'normal' macro. The difference is that the closure has no access to `$this` in a static context. 

```php
use OWC\ZGW\Entities\Zaak;
use OWC\ZGW\Contracts\Client;

Zaak::macro('fromSpecificData', function (array $data, Client $client) {
    // Do some form of preparation here, for example:
    $zaakData = [
        'bronorganisatie' => 'Foo Bar',
        'zaaktype' => $data['field.4.1'],
        'verantwoordelijkeOrganisatie' => 'Baz Foo',
        // More data preparation...
    ];

    return new Zaak($zaakData, $client);
});

$zaak = Zaak::fromSpecificData(
    ['field.4.1' => 'asdfasdf'],
    apiClientManager()->getClient('my-registered-client')
);
```

## Lazy loadable entities

Most entities have connected entities. For example: a Zaak has a Zaaktype attached to it. When a Zaak has been resolved through the ZGW API, it usually* has an URL reference to the connected Zaaktype:

```json
{
  "identificatie": "string",
  "bronorganisatie": "string",
  "omschrijving": "string",
  "toelichting": "string",

  "zaaktype": "http://example.com/zaken/api/v1/aaabbbbbcccc",
  // data omitted for clarity
}
```

These connected entities are not automatically loaded. Only when accessed the entity is resolved through the API.

```php
// We'll start with finding a specific zaak.
$zaak = $zakenEndpoint->get('aabbbccddeeff');


// The $zaak has references to zaaktype, deelzaken, status, resultaat, etc. At
// this point in time, the $zaak Entity only has an URL reference. However, 
// accessing the attribute causes the plugin to load the actual resource.

$zaaktype = $zaak->zaaktype; // Causes a HTTP request.

// The $zaaktype also has reference to multiple entities. The same thing will
// happen here: accessing the attribute will make the plugin load the full
// resource from the API and return an Entity instance of that resource. 

$statustypen = $zaaktype->statustypen; // Causes a HTTP request.

// In this case, $statustypen is a OWC\ZGW\Support\Collection 
// which can be looped over and has additional helper methods.

foreach ($statustypen->sortByAttribute('volgnummer') as $statustype) {
    echo $statustype->omschrijving;
}
```

Additional calls to loaded entities will not cause additional HTTP requests. The loaded resource is set on the Entity model.

## Expand

In some cases it might be more efficient to preload connected resources. Since ZGW version 1.5.0 this is possible on select endpoints. Not all connected resources can be expanded.

To expand a resource, either specify which resources to expand or to exclude from expansion:

```php
$zaak = $client->zaken()->expandExcept(['status.statustype'])->get('aaabbbbccc');
$zaak = $client->zaken()->expandOnly(['zaaktype'])->get('aaabbbbccc');
```

It's also possible to disable expand completely or enable it for all possible resources:
```php
$zaak = $client->zaken()->expandNone()->get('aaabbbbccc');

$zaak = $client->zaken()->expandAll()->get('aaabbbbccc');
```

> [!IMPORTANT]
> If expand is enabled, it will try to expand the 'zaaktype' and 'status' by default.

### Supported expandable resources

#### Zaken endpoint

1.5.0
- zaaktype
- status
- status.statustype
- hoofdzaak.status.statustype

1.5.1
- deelzaken
- deelzaken.resultaat
- deelzaken.resultaat.resultaattype
- deelzaken.rollen
- deelzaken.rollen.roltype
- deelzaken.status
- deelzaken.status.statustype
- deelzaken.zaakinformatieobjecten
- deelzaken.zaakobjecten
- deelzaken.zaaktype
- eigenschappen
- eigenschappen.eigenschap
- hoofdzaak
- hoofdzaak.resultaat
- hoofdzaak.resultaat.resultaattype
- hoofdzaak.rollen
- hoofdzaak.rollen.roltype
- hoofdzaak.status
- hoofdzaak.status.statustype
- hoofdzaak.zaakinformatieobjecten
- hoofdzaak.zaakobjecten
- hoofdzaak.zaaktype
- resultaat
- resultaat.resultaattype
- rollen
- rollen.roltype
- status
- status.statustype
- zaakinformatieobjecten
- zaakobjecten
- zaaktype

# Collections

Collections are like an array, but with builtin functions. They implement the `ArrayAccess` and `Iterator` interfaces, which means it's possible to use a collection in a `foreach()` loop or access values like you would with an array (`$collection['array-key']`).

The following methods are builtin:

## get
Get any value from the collection. Return an optional `$default` value if the `$key` does not exist.

```php 
$collection->get($key, $default = null)
```

## set

Set any value in the collection.

```php 
$collection->set($key, $value)
```

## has

Check if the given `$key` exists.

```php 
$collection->has($key)
```

## all

Returns all data.

```php 
$collection->all(): iterable
```

## take

Returns entries up to the given limit.

```php 
$collection->take($limit): iterable
```

## push

Appends the given item to the collection.

```php 
$collection->push($item): CollectionInterface
```

## count

Well.. what do you think this does?

```php 
$collection->count()
```

## is (not) empty

```php 
$collection->isEmpty(): bool

$collection->isNotEmpty(): bool
```

## first/last/nth

```php 
$collection->first()

$collection->last()
```

Returns the nth item or the `$default` value if it does not exist.

```php 
$collection->nth(int $index, $default)
```

## keys

```php 
$collection->keys(): CollectionInterface
```

## filter

```php 
$collection->filter(Closure $predicate): CollectionInterface
```

Filters the collection elements using a callback function. Returns a new collection.

## map

```php 
$collection->map(Closure $callback): CollectionInterface
```

Applies the callback to the collection elements. Returns a new collection.

## mapWithKeys

```php 
$collection->mapWithKeys(Closure $callback): CollectionInterface
```

Applies the callback to the collection elements. Injects the collection keys as second argument to the callback. Returns a new collection.

## flatten

```php 
$collection->flatten(Closure $callback, $initial = null)
```

## flattenAndAssign

```php 
$collection->flattenAndAssign(Closure $callback, $initial = null)
```


## groupBy

```php 
$collection->groupBy(Closure $callback): CollectionInterface
```

Group the collection by any value.

## sorting

```php 
$collection->sort(?Closure $callback = null, bool $reverse = false)

$collection->asort(?Closure $callback = null, bool $reverse = false)

$collection->ksort(?Closure $callback = null, bool $reverse = false)

$collection->sortByAttribute(string $attribute, bool $reverse = false)
```

# WordPress

This package offers a WordPress settings page integration. With it, clients can be configured by filling in some fields.

## Setup

This integration requires the [CMB2 plugin](https://github.com/CMB2/CMB2). Make sure you install it before you continue. 

After installation, two service providers have to be registered. The `SettingsProvider` class adds the settings page to WordPress. The `ClientProvider` automatically loads configured clients into the `ApiClientManager`. 

It is recommended to register the service providers inside the `plugins_loaded` hook.

```php
use OWC\ZGW\ApiClientManager;
use OWC\ZGW\WordPress\ClientProvider;
use OWC\ZGW\WordPress\SettingsProvider;

add_action('plugins_loaded', function () {
    $manager = new ApiClientManager();
    $manager->container()->get(SettingsProvider::class)->register();
    $manager->container()->get(ClientProvider::class)->register();
});
```

After this, you'll be able to access the settings page. It's located in the submenu of 'Settings' and is called 'ZGW API instellingen'. 

![Settings page example](../../data/settings-page.png)

Two settings are notable:
1. Register naam: A unique(!) name for this client. This name is used when resolving it.
2. Register versie: The supported version of the registry. ZGW 1.5.0 and later have support for the 'expand' functionality

After you've added the settings, the client can be resolved by it's name:

```php
use function OWC\ZGW\apiClientManager;

$client = apiClientManager()->getClient('my-oz-register');
```

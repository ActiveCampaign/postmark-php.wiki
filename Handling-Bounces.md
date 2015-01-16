The `PostmarkClient` allows you to search and process bounces from email that you send through the Postmark API.

#### Get Delivery Stats:

```php
$client = new PostmarkClient("<server token>");

$deliveryStats = $client->getDeliveryStatistics();
```

#### Get Bounces:

```php
$client = new PostmarkClient("<server token>");

$bounces = $client->getBounces();
```

#### Get a Single Bounce:

```php
$client = new PostmarkClient("<server token>");

$bounceId = 42;
$bounces = $client->getBounce($bounceId);
```


#### Get Bounce Dump:

```php
$client = new PostmarkClient("<server token>");

$bounceId = 42;
$bounceDump = $client->getBounceDump($bounceId);
```

#### Activate a Bounce:

```php
$client = new PostmarkClient("<server token>");

$bounceId = 42;
$bounceActivationStatus = $client->activateBounce($bounceId);
```

#### Get Bounce Tags:

```php
$client = new PostmarkClient("<server token>");
$bounceTags = $client->getBounceTags();
```
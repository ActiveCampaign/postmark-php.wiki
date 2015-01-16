The Postmark API provides powerful features to process inbound messages. You can use `PostmarkClient` to retrieve these messages.

#### Get Inbound Messages:

```php
$client = new PostmarkClient("<server token>");

$matchedInboundMessages = $client->
	getInboundMessages(100, 0, "customer@example.com", 
	"support@example.com", 
	"Reply to this message verify your email address.");
```

#### Get A Single Inbound Message:

```php
$client = new PostmarkClient("<server token>");

$inboundMessageId = "a message id";
$inboundMessage = $client->getInboundMessageDetails($inboundMessageId);
```


#### Bypass Inbound Rule for Message:

(See our [developer documentation on *Inbound Rules*](http://developer.postmarkapp.com/developer-api-triggers-rules.html) for more information.)

```php
$client = new PostmarkClient("<server token>");

$inboundMessageId = "a message id";
$bypassResult = $client->bypassInboundMessageRules($inboundMessageId);
```
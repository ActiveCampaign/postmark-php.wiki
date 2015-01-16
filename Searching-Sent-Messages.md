You can search for messages that you have previously sent using Postmark with the `PostmarkClient` class.

#### Get Sent Messages Matching Criteria:

```php
$client = new PostmarkClient("<server token>");

$matchedSentMessages = $client->
	getOutboundMessages(100, 0, 
		"customer@example.com", "support@example.com",
        "onboarding-message", "Welcome to the best service ever!");
```

#### Get Sent Message Detail:

```php
$client = new PostmarkClient("<server token>");

$messageId = "sent message id";
$messageDetail = $client->getOutboundMessageDetails(messageId);
```

#### Get Sent Message Dump:

```php
$client = new PostmarkClient("<server token>");

$messageId = "sent message id";
$messageDump = $client->getOutboundMessageDump(messageId);
```
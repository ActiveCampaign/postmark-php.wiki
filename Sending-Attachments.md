You may add file attachments to any outgoing email provided they comply with the current [white-list](http://developer.postmarkapp.com/developer-send-api.html#attachments) of accepted email attachments.

```php

//TODO

$client = new PostmarkClient("server_token");

$response = $client.sendEmail(/*TODO*/);
```

You may add as many attachments as you like as long as you don't go past the total size limit of 10MB.
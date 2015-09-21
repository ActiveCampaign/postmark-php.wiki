**Postmark-PHP** utilizes a PHP extension called `libcurl`. On Windows, the default implementation of `libcurl` can have issues verifying SSL/TLS certificates.

This results in error messages like the following:

```bash
cURL error 60: SSL certificate problem: unable to get local issuer certificate in...
```

Although it's not a problem *specific* to the Postmark library, we see it frequently enough that we wanted to share how to resolve it, when you're developing on Windows.

1. Download and save the [CA bundle](https://raw.githubusercontent.com/bagder/ca-bundle/master/ca-bundle.crt), to a location of your choice, perhaps `c:\curl_ca_bundle.crt`
2. In `c:\windows`, if there is not already a `php.ini` text file, create one.
3. Add or update the following lines to the php.ini:

    ```ini
    [PHP]
    curl.cainfo=c:\curl_ca_bundle.crt
    ```

4. Run your PHP scripts as normal.

This process will ensure you have the appropriate certificate chain needed to allow `libcurl` to verify the SSL/TLS certificates presented by the Postmark API, as well as many other Web Services.
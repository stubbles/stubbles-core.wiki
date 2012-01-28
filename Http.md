# Working with HTTP URLs

While the basic implementation for [[Url]]s already provides useful help when working with URLs, sometimes one needs slightly better support for HTTP URLs. Stubbles Core provides `net\stubbles\peer\http\HttpUrl` for such cases.

New instances can be created via `HttpUrl::fromString('http://example.net/');`. The following rules apply:

 * If the supplied url string is empty no instance will be returned, but `null` instead.
 * If the supplied url string is not a valid HTTP URL a `net\stubbles\peer\MalformedUrlException` will be thrown.
 * For all other cases, an instance of `net\stubbles\peer\http\HttpUrl` is returned.

In order for a url string to be a valid URL it must adhere to the specification laid out in [RFC 1738](https://www.ietf.org/rfc/rfc1738.txt). Additionally, the scheme must be either _http_ or _https_. Any url strings with other schemes are rejected and lead to a thrown `net\stubbles\peer\MalformedUrlException`.

## Rules for specific methods

 * `hasDefaultPort()` returns `true` if the scheme is _http_ and the port is 80. In case no port was originally supplied, port 80 is assumed. The method also returns `true` if the scheme is _https_ and the port is 443. In case no port was originally supplied, port 443 is assumed. In any other case the method returns `false`.
 * `getPort()` will return the port if it was originally supplied. If it was not supplied and scheme is _http_ return value will be 80, and if scheme  is _https_ return value will be 443.

## Changing portions of the HTTP URL

Instances of `HttpUrl` can only be changed regarding their URL parameters. It is not possible to change the host, user, password, port, or fragment of the URL. Additionally it is possible to change the scheme, but this will return a new instance:

 * `toHttp()`: If the scheme is _http_ the same instance will be returned. If the scheme is _https_ a new instance with the same URL but scheme _http_ will be returned.
 * `toHttps()`: If the scheme is _https_ the same instance will be returned. If the scheme is _http_ a new instance with the same URL but scheme _https_ will be returned.

The current scheme can be checked with `isHttp()` and `isHttps()`.

## Establish connections to HTTP URLs

Additionally, the class provides possibilities to establish connections to the name HTTP URL:

 * `openSocket()` will create a `net\stubbles\peer\Socket` instance to which one can connect. See [[Sockets]] for more details.
 * `connect()` provides higher level access with a full HTTP connection. The method can optionally take an instance of `net\stubbles\peer\HeaderList` from which headers will be applied to the request.

### Establishing a HTTP connection

A HTTP request to the target URL can be done in the following way:

    $response = $httpUrl->connect()->asUserAgent('Not Mozilla')
                                   ->timeout(5)
                                   ->usingHeader('X-Money', 'Euro')
                                   ->get();

Please note that the call to `connect()` does not open the connection, but establishes it locally only.  Rather, it can be used to add some more headers to the request: user agent, referer, cookies or any other header. Only the last method really opens the connection. Currently, _GET_, _HEAD_ and _POST_ requests are supported:

    $response = $httpUrl->connect()->get();
    $response = $httpUrl->connect()->head();
    $response = $httpUrl->connect()->post($postBody);

For _POST_ there is one required parameter which should contain the post body. Alternatively an associative `array` can be supplied which will be transformed into form post values, which will lead to an automatically added _Content-type: application/x-www-form-urlencoded_ header to the request.

The response can then be read. It provides access to all single details of the HTTP response.
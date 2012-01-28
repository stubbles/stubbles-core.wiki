# Working with URLs

Sometimes it's useful to have a URL wrapped into a class which provides methods to work with this URL. Stubbles Core provides `net\stubbles\peer\Url` for such cases.

New instances can be created via `Url::fromString('ftp://user:secret@example.net/');`. The following rules apply:

 * If the supplied url string is empty no instance will be returned, but `null` instead.
 * If the supplied url string is not a valid URL a `net\stubbles\peer\MalformedUrlException` will be thrown.
 * For all other cases, an instance of `net\stubbles\peer\Url` is returned.

In order for a url string to be a valid URL it must adhere to the specification laid out in [RFC 1738](https://www.ietf.org/rfc/rfc1738.txt).

Please note that hostnames will be normalized, which means if the given hostname is e.g. _eXAMple.net_, it will be normalized to _example.net_ and always returned in normalized form.

For the methods, the following rules apply:

 * `hasDnsRecord()` returns `false` if the URL does not contain a host.
 * `hasDnsRecord()`always returns true for _localhost_, _127.0.0.1_ and _[::1]_.
 * `hasDefaultPort()` always returns false. This method is meant for child classed which provide additional methods for certain protocols.

URL instances can only be changed regarding their URL parameters. It is not possible to change the scheme, host, user, password, port, or fragment of the URL.
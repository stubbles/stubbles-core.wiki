# Other utility classes

## stubbles\peer\HeaderList

This class provides possibilities to work with headers, mainly parsing a string which contains headers and maintaining a list of headers.

## stubbles\peer\http\AcceptHeader

This class can parse the [accept header](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html) from HTTP and provides access to check if a certain type is accepted, what it's priority is, and to find the best match if the accept header is compared against a selection of types. It can cope with _Accept_, _Accept-Charset_ and _Accept-Encoding_.

## stubbles\peer\ParsedUrl

Takes a url string as construction argument and provides access to each part of the url. In constrast to [[URL]] or [[HTTP]] no checks are done on the url string which means you can construct instances from invalid url strings, which is not possible with `stubbles\peer\Url` or `stubbles\peer\http\HttpUrl`.

## stubbles\peer\QueryString

Takes a query string as construction argument and provides access to all of the parameters within the query string to modify and remove them or to add other parameters; and to rebuild a complete query string from this.

## stubbles\peer\IpAddress

_Available since release 4.0.0_

Represents an ip address and possible operations on an ip address.

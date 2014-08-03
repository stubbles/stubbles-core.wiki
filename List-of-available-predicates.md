## CallablePredicate

Wraps a predicate evaluation into a callable.

## Contains

Predicate to test that something is contained.

## Equals

Predicate to test that something is equal. It can compare any scalar value with an expected value. The value to test has to be of the same type and must have the same content as the expected value in order for the predicate to evaluate to `true`.

## IsExistingDirectory

Predicate to test that a string denotes an existing directory.

If no base path is given the test will be done against the whole file system, given values can not be relative then.

## IsExistingFile

Predicate to test that a string denotes an existing file.

If no base path is given the test will be done against the whole file system, given values can not be relative then.


## IsExistingHttpUri

Predicate to test that a string is an existing http uri, i.e. has a DNS record.

## IsHttpUri

Predicate to test that a string is a http uri. Does a syntactical check only, to ensure that the HTTP uri really exists use `IsExistingHttpUri` instead (see above).


## IsIpAddress

Predicate to test that something is an IP address, either v4 or v6.

## IsIpV4Address

Predicate to test that something is an IPv4 address.

## IsIpV6Address

Predicate to test that something is an IPv6 address.

## IsMailAddress

Predicate to test that a string is a mail address.

## IsOneOf

Predicate to test a value against a list of allowed values.

## Regex

Predicate to ensure a value complies to a given regular expression. The predicate uses `preg_match()` and checks if the value occurs exactly one time. Please make sure that the supplied regular expression contains correct delimiters, they will not be applied automatically. The `test()` method throws a `stubbles\lang\exception\RuntimeException` in case the regular expression is invalid.

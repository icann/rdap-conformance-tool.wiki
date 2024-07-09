If the conformance tool exists with "Exit Code: 5", this means it was able to get a response from the server but the response did not have the correct media type for RDAP, which is "application/rdap+json".

[RFC 7480 Section 4.2](https://datatracker.ietf.org/doc/html/rfc7480#autoid-6) states the following:

> To indicate to servers that an RDAP response is desired, clients
> include an Accept header field with an RDAP-specific JSON media type,
> the generic JSON media type, or both.  Servers receiving an RDAP
> request return an entity with a Content-Type header containing the
> RDAP-specific JSON media type.

This means that a client may use either the "application/json" or "application/rdap+json" media type in the "accept" HTTP header of an RDAP
request, but the RDAP response must only have the "application/rdap+json" media type in the "content-type" HTTP header.

This can be demonstrated using the curl command: `curl -v -H "accept: application/rdap+json" https://rdap.example`

The output will contain a lot of information, but it should contain the following lines:

```
...
> accept: application/rdap+json
...
< Content-Type: application/rdap+json
...
```

**NOTE:** HTTP headers are not required to be capitalized.

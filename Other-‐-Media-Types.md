Testing an RDAP service with just a web browser (i.e. not an RDAP web-app) can mask issues with the acceptance of media types (formerly called MIME types). A bare web browser will not properly account for the correct media types required of RDAP.

[RFC 7480 Section 4.2](https://datatracker.ietf.org/doc/html/rfc7480#autoid-6) states the following:

> To indicate to servers that an RDAP response is desired, clients
> include an Accept header field with an RDAP-specific JSON media type,
> the generic JSON media type, or both.  Servers receiving an RDAP
> request return an entity with a Content-Type header containing the
> RDAP-specific JSON media type.

This means that a client may use either the "application/json" or "application/rdap+json" media type in the "accept" HTTP header of an RDAP
request, but the RDAP response must only have the "application/rdap+json" media type in the "content-type" HTTP header.

This can be demonstrated using these curl command:
* `curl -v -H "accept: application/rdap+json" https://rdap.example`. The output should contain:
  * `> accept: application/rdap+json`
  * `< content-type: application/rdap+json`
* `curl -v -H "accept: application/json" https://rdap.example`. The output should contain:
  * `> accept: application/json`
  * `< content-type: application/rdap+json`


**NOTE:** HTTP headers are not required to be capitalized.

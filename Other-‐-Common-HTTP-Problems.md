The following is a list of some common problems with RDAP services with regard to the use of HTTP.

## Media Types

RDAP servers are required to accept either the `application/json` or `application/rdap+json` media types,
but return only the `application/rdap+json` media type for RDAP responses. Testing with a bare web browser
(that is, a web browser not explicitly running an RDAP client) can sometime mislead operators into believing
their services are compliant.

See [this information on media types](https://github.com/icann/rdap-conformance-tool/wiki/Other-%E2%80%90-Media-Types).

## HTTPS

The RDAP RFCs strongly recommend the use of HTTPS instead of HTTP, and the ICANN RDAP Technical Implementation Guide (TIG)
requires the use of HTTPS and HTTPS only.

See [this information on HTTPS](https://github.com/icann/rdap-conformance-tool/wiki/Compliance-Code:-%E2%80%9020101-%E2%80%90-RDAP-Response-Over-HTTP)

## CORS Header

The "access-control-allow-origin" HTTP header is part of the 
[Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) mechanism
to help applications that run inside of web browsers to access web APIs, such as RDAP.

See [this information on the access-control-allow-origin header](https://github.com/icann/rdap-conformance-tool/wiki/Compliance-Code:-%E2%80%9020500-%E2%80%90-Access%E2%80%90Control%E2%80%90Allow%E2%80%90Origin).
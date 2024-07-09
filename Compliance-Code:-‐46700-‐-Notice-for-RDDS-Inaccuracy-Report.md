Section 2.10 of the 2024 ICANN [RDAP Response Profile](https://www.icann.org/en/system/files/files/rdap-response-profile-21feb24-en.pdf)
requires servers provide an RDAP notice with a link the ICANN RDDS Inaccuracy Form:

> 2.10. RDDS Inaccuracy - A domain name RDAP response MUST contain a notices
> member with a title “RDDS Inaccuracy Complaint Form”, a description containing
> the string “URL of the ICANN RDDS Inaccuracy Complaint Form:
> https://icann.org/wicf” and a links member with the https://icann.org/wicf URL in
> the href, rel:help, and a value with the RDAP lookup path that generated the
> RDAP response.

**NOTE:** This is section 2.11 of the 2019 [Profile](https://www.icann.org/en/system/files/files/rdap-response-profile-15feb19-en.pdf).

Here is an example of the notice, which is one of the JSON objects inside the "notices" array that MUST only appear at the top-most JSON of the RDAP response:

```json
{
  "title": "RDDS Inaccuracy Complaint Form",
  "description": [
    "URL of the ICANN RDDS Inaccuracy Complaint Form: https://icann.org/wicf"
  ],
  "links": [
    {
      "value": "https://some-value.example",
      "rel": "help",
      "href": "https://icann.org/wicf",
      "type": "text/html"
    }
  ]
}
```

The "type" attribute is not required to be set, but if set it should match the media type of the value
used in "href", which is "text/html" for "https://icann.org/wicf". Setting this attribute is good practice.

## The "value" attribute

The "value" attribute must be the request URL of the RDAP query. For example, if the RDAP query used
"https://rdap.example/domain/foo.example" to query for a domain where this notice is found, then the
"value" attribute must be "https://rdap.example/domain/foo.example".

## The "rel" attribute

The value of the "rel" attribute must be "help". Values of "alternate" or "about" will trigger a compliance issue.

## Using www.icann.org

While using the URL of "https://www.icann.org/wicf" in either the "href" attribute or the link description
will lead user to the right page, the conformance tool strictly checks for the usage of "https://icann.org/wicf"
(notice the lack of "www.").


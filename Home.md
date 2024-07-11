Welcome to the rdap-conformance-tool wiki, which documents and explains some of the compliance codes and exit codes from the RDAP Conformance Tool.

Use the sidebar to find a compliance code or exit code.

## Testing for RFC Compliance

By default, the RDAP Conformance Tool tests only for compliance with the IETF RDAP RFCs. To invoke the tool for this purpose, no special parameters are required:

Docker method:
```
docker run rdapct https://test.example
```

Java method:
```
java -jar rdapct-1.0.x.jar -c ./rdapct-config.json https://test.example
```

## Testing As a gTLD Registry

For gTLD registries, there are additional parameters to be used:
* `--gtld-registry` signifies to test the output for gTLD registry compliance
* `--thin` if the gTLD registry is a "thin" registry
* `--use-rdap-profile-february-2019` to test for compliance with the ICANN gTLD RDAP Profile.

Docker method:
```
docker run rdapct --gtld-registry --use-rdap-profile-february-2019 https://test.example
```

or for thin registries
```
docker run rdapct --gtld-registry --thin --use-rdap-profile-february-2019 https://test.example
```

Java method:
```
java -jar rdapct-1.0.x.jar -c ./rdapct-config.json --gtld-registry --use-rdap-profile-february-2019 https://test.example
```

or for thin registries
```
java -jar rdapct-1.0.x.jar -c ./rdapct-config.json --gtld-registry --thin --use-rdap-profile-february-2019 https://test.example
```

## Testing as gTLD Registrar

For gTLD registrars, the following parameters are requried:
* `--gtld-registrar` signifies to test the output for gTLD registrar compliance
* `--use-rdap-profile-february-2019` to test for compliance with the ICANN gTLD RDAP Profile.

Docker method:
```
docker run rdapct --gtld-registrar --use-rdap-profile-february-2019 https://test.example
```

Java method:
```
java -jar rdapct-1.0.x.jar -c ./rdapct-config.json --gtld-registrar --use-rdap-profile-february-2019 https://test.example
```


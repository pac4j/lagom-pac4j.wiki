You need to add the required dependencies:
 
- the `lagom-pac4j` library (_groupId_: **org.pac4j**, *version*: **2.2.0**)
- the appropriate `pac4j` [submodules](http://www.pac4j.org/docs/clients.html) (_groupId_: **org.pac4j**, *version*: **3.7.0**): `pac4j-http` for `HeaderClient` or `CookieClient` support, `pac4j-jwt` for JWT support, `pac4j-oidc` for OIDC profile support, etc.

All released artifacts are available in the [Maven central repository](https://search.maven.org/search?q=g:org.pac4j).

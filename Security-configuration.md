You need to define the authentication mechanisms (`Client`) and authorization checks (`Authorizer`) you want.

The configuration (`org.pac4j.core.config.Config`) contains all the clients and authorizers required by the application to handle security.

The `Config` is bound for injection in a `SecurityModule` (or whatever the name you call it):

*In Java:*

```java
public class SecurityModule extends AbstractModule {

    ...

    @Provides
    @Named(HEADER_CLIENT)
    protected HeaderClient provideHttpClient() {
        HeaderClient headerClient = new HeaderClient(AUTHORIZATION_HEADER, (credentials, webContext) -> {
            final CommonProfile profile = new CommonProfile();
            profile.setId(((TokenCredentials)credentials).getToken());
            credentials.setUserProfile(profile);
        });
        headerClient.setName(HEADER_CLIENT);
        return headerClient;
    }

    @Provides
    protected Config provideConfig(@Named(HEADER_CLIENT) HeaderClient headerClient) {
        final Config config = new Config(headerClient);
        config.getClients().setDefaultSecurityClients(headerClient.getName());
        config.addAuthorizer("_anonymous_", isAnonymous());
        config.addAuthorizer("_authenticated_", isAuthenticated());
        return config;
    }
}
```

*In Scala:*

```scala
trait SecurityModule {

    lazy val client: HeaderClient = {
        val headerClient = new HeaderClient(AUTHORIZATION_HEADER, new Authenticator[Credentials]() {
            override def validate(credentials: Credentials, webContext: WebContext): Unit = {
                val profile = new CommonProfile()
                profile.setId(credentials.asInstanceOf[TokenCredentials].getToken)
                credentials.setUserProfile(profile)
            }
        })
        headerClient.setName(ClientNames.HEADER_CLIENT)
        headerClient
    }

    lazy val serviceConfig: Config = {
        val config = new Config(client)
        config.getClients.setDefaultSecurityClients(client.getName)
        config.addAuthorizer("_anonymous_", isAnonymous())
        config.addAuthorizer("_authenticated_", isAuthenticated())
        config
    }
}
```
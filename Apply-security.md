## Protect service calls

You can protect (authentication + authorizations) the service calls of your Lagom application by using the `SecuredService` interface/trait. 

### Initialize

*In Java:*
```java
public class MyServiceImpl implements MyService, SecuredService {

    private final Config securityConfig;

    @Inject
    public TestServiceImpl(Config securityConfig) {
        this.securityConfig = securityConfig;
    }

    // Implemantation service calls

    @Override
    public Config getSecurityConfig() {
        return securityConfig;
    }

}
```

*In Scala:*
```scala
class MyServiceImpl(override val securityConfig: Config) extends MyService with SecuredService {
    // Implemantation service calls
}
```

### Authentication by using default client

The profile can be anonymous.

*In Java:*
```java
public class MyServiceImpl implements MyService, SecuredService {
    ...
    @Override
    public ServiceCall<NotUsed, String> defaultAuthenticate() {
        return authenticate(profile ->
                request -> completedFuture(profile.getId())
        );
    }
}
```

*In Scala:*
```scala
class MyServiceImpl(override val securityConfig: Config) extends MyService with SecuredService {
    ...
    override def defaultAuthenticate: ServiceCall[NotUsed, String] = {
        authenticate((profile: CommonProfile) => ServerServiceCall { 
            request: NotUsed => Future.successful(profile.getId) 
        })
    }
}
```

### Authentication by using custom client

The profile can be anonymous.

*In Java:*
```java
public class MyServiceImpl implements MyService, SecuredService {
    ...
    @Override
    public ServiceCall<NotUsed, String> namedAuthenticate() {
        return authenticate(CLIENT_NAME, profile ->
                request -> completedFuture(profile.getId())
        );
    }
}
```

*In Scala:*
```scala
class MyServiceImpl(override val securityConfig: Config) extends MyService with SecuredService {
    ...
    override def namedAuthenticate: ServiceCall[NotUsed, String] = {
        authenticate(CLIENT_NAME, (profile: CommonProfile) => ServerServiceCall { 
            request: NotUsed => Future.successful(profile.getId) 
        })
    }
}
```

### Authorization by using default client

*In Java:*
```java
public class MyServiceImpl implements MyService, SecuredService {
    ...
    @Override
    public ServiceCall<NotUsed, String> defaultAuthorize() {
        return authorize(isAuthenticated(), profile ->
                request -> completedFuture(profile.getId())
        );
    }
}
```

*In Scala:*
```scala
class MyServiceImpl(override val securityConfig: Config) extends MyService with SecuredService {
    ...
    override def defaultAuthorize: ServiceCall[NotUsed, String] = {
        authorize(isAuthenticated[CommonProfile](), (profile: CommonProfile) => ServerServiceCall { 
            request: NotUsed => Future.successful(profile.getId) 
        })
    }
}
```

### Authorization by using custom client

*In Java:*
```java
public class MyServiceImpl implements MyService, SecuredService {
    ...
    @Override
    public ServiceCall<NotUsed, String> namedAuthorize() {
        return authorize(CLIENT_NAME, isAuthenticated(), profile ->
                request -> completedFuture(profile.getId())
        );
    }

}
```

*In Scala:*
```scala
class MyServiceImpl(override val securityConfig: Config) extends MyService with SecuredService {
    ...
    override def namedAuthorize: ServiceCall[NotUsed, String] = {
        authorize(HEADER_CLIENT, isAuthenticated[CommonProfile](), (profile: CommonProfile) => ServerServiceCall { 
            request: NotUsed => Future.successful(profile.getId) 
        })
    }
}
```

### Authorization by using custom client and named authorizer

Authorizer must be added to Config (see [Security Configuration](https://github.com/pac4j/lagom-pac4j/wiki/Security-configuration))

*In Java:*
```java
public class MyServiceImpl implements MyService, SecuredService {
    ...
    @Override
    public ServiceCall<NotUsed, String> namedAuthorize() {
        return authorize(CLIENT_NAME, AUTHORIZER_NAME, profile ->
                request -> completedFuture(profile.getId())
        );
    }
}
```

*In Scala:*
```scala
class MyServiceImpl(override val securityConfig: Config) extends MyService with SecuredService {
    ...
    override def namedAuthorize: ServiceCall[NotUsed, String] = {
        authorize(CLIENT_NAME, AUTHORIZER_NAME, (profile: CommonProfile) => ServerServiceCall { 
            request: NotUsed => Future.successful(profile.getId) 
        })
    }
}
```
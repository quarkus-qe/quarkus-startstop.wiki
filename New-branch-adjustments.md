## POM

In the root POM, adjust Quarkus version:
```xml
    <properties>
        <quarkus.version>1.13.3.Final</quarkus.version>
        ...
    </properties>
```

## code.quarkus testing
 - Use code.quarkus.redhat.com for CI runs
   - example PR: https://github.com/quarkus-qe/quarkus-startstop/pull/218
 - Run site checks and download applications from stream relevant for the branch
   - example PR: https://github.com/quarkus-qe/quarkus-startstop/pull/241

No longer needed:
 - Remove repositories and pluginRepositories from pom.xml
   - https://github.com/quarkus-qe/quarkus-startstop/pull/234 and https://github.com/quarkus-qe/quarkus-startstop/pull/247 should handle that for the future branches

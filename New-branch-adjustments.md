# New branch - needed adjustments and things to look out for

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
 - Remove repositories and pluginRepositories from pom.xml
   - https://github.com/quarkus-qe/quarkus-startstop/pull/234 should handle that for the future branches
 - Run site checks and download applications from stream relevant for the branch
   - example PR: https://github.com/quarkus-qe/quarkus-startstop/pull/241
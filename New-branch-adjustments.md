## POM

In the root POM, adjust Quarkus version:
```xml
    <properties>
        <quarkus.version>3.2.6.Final</quarkus.version>
        ...
    </properties>
```

## code.quarkus testing
 - Run site checks and download applications from relevant stream
   - example: https://github.com/quarkus-qe/quarkus-startstop/pull/320
 - Create draft PR to change the upstream code.quarkus to prod code.quarkus. Draft as it's not available before release and it could be forgotten.
   - example https://github.com/quarkus-qe/quarkus-startstop/pull/895/changes/b261ff634fc41c9c30c5f7134527f5fc501e9b9a

# Changelog

See the [Maven Central version history](https://central.sonatype.com/artifact/eu.metaengine/metaengine-graphql-java-spring-maven-plugin/versions) for all published versions.

## 1.0.0

Initial release — generate Java Spring GraphQL service clients and models from a GraphQL schema (SDL).

- **Spring RestClient clients** — typed Query, Mutation, and Subscription clients with base-URL injection via a Spring property
- **Models** — Java records generated from GraphQL types, with sealed interfaces for `@oneOf` tagged-union inputs and unions
- **Fragments** — `fragments` emits reusable named fragments for object-type selections
- **Authentication** — `bearerAuth`, `bearerAuthHeader`, `basicAuth`, and repeatable `customHeaders` from environment variables
- **Resilience** — `timeout` (or split `timeoutConnect` / `timeoutRead`) and `retry` with exponential backoff
- **Error handling** — `errorHandling` enables smart error handling on the HTTP client
- **JavaDoc** — `documentation` emits doc comments from GraphQL schema descriptions
- **Options-object pattern** — `optionsThreshold` collapses long parameter lists into an options object
- **Output management** — `clean` and configurable `outputDirectory`

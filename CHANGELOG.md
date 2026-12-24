# Changelog

See the [Maven Central version history](https://central.sonatype.com/artifact/eu.metaengine/metaengine-graphql-java-spring-maven-plugin/versions) for all published versions.

## 2.0.1

Selected responses preserve recursive references and nested lists. Java records retain selected discriminators. Typed options can group variables alongside existing positional calls.

`MetaEngine.Java.GraphQL.Spring` 2.0.1 fixes `@oneOf` arguments in the [NuGet generator](https://www.nuget.org/packages/MetaEngine.Java.GraphQL.Spring/2.0.1). With @oneOf inputs enabled, Spring clients accept generated input types and lists in direct and grouped calls. Each input sends only its selected field.

**Migration** Update explicit return types and fixtures to match the selected fields and every list level. Set `<optionsThreshold>4</optionsThreshold>` for grouped calls.

## 1.1.0

[Version 1.1.0 on Maven Central](https://central.sonatype.com/artifact/eu.metaengine/metaengine-graphql-java-spring-maven-plugin/1.1.0)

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

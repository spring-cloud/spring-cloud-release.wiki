# 2026.0

## Breaking Changes

### Spring Cloud Release

- Spring Cloud Bus is now part of Spring Cloud Stream ([#3279](https://github.com/spring-cloud/spring-cloud-stream/pull/3279)). The `spring-cloud-bus` artifacts keep their coordinates and are released with Spring Cloud Stream (`5.1.0`). `spring-cloud-bus-dependencies` is no longer published after `5.1.0-M1`; import `spring-cloud-dependencies` or `spring-cloud-stream-dependencies` instead.
- Spring Cloud Contract is no longer part of the release train.

### Spring Cloud Commons

- The deprecated Reactor cache and retry support has been removed, following its removal from Reactor Addons.
- HTTP `QUERY` requests are now retried by default ([#1775](https://github.com/spring-cloud/spring-cloud-commons/pull/1775)).

### Spring Cloud Config

- Config Client retry now uses Spring Framework's native retry support instead of Spring Retry ([#3303](https://github.com/spring-cloud/spring-cloud-config/pull/3303)). Retry can be turned off per import with the `enabled` parameter on `configserver:` URLs.

### Spring Cloud Gateway

- Spring Cloud Gateway Server WebFlux now rejects cross-origin WebSocket handshakes with a 403 by default. To allow other origins, set `spring.cloud.gateway.server.webflux.websocket.allowed-origins` (patterns are supported, and `*` allows all origins).
- Spring Cloud Gateway Server Web MVC now depends on `spring-boot-starter-webmvc` instead of `spring-boot-starter-web` ([#4293](https://github.com/spring-cloud/spring-cloud-gateway/pull/4293)).

### Spring Cloud Kubernetes

- Upgrade to Fabric8 Kubernetes Client 8.0.0 ([#2329](https://github.com/spring-cloud/spring-cloud-kubernetes/pull/2329)) and Kubernetes Java Client 27 ([#2328](https://github.com/spring-cloud/spring-cloud-kubernetes/pull/2328)).

### Spring Cloud OpenFeign

- Nested objects in a `@SpringQueryMap` parameter are now sent as nested query parameters ([#1448](https://github.com/spring-cloud/spring-cloud-openfeign/pull/1448)).

### Spring Cloud Vault

- The unsupported `AppIdProperties` (AppId authentication) has been removed.

## Deprecations

- Spring Cloud Function: the RSocket and gRPC modules are deprecated.
- Spring Cloud Stream: the reactive Kafka binder and the Schema Registry are deprecated.

## Notable Changes

- Spring Cloud 2026.0 is based on Spring Boot 4.2.0.
- Spring Cloud Circuitbreaker: upgrade to Resilience4J 2.4.0 ([#301](https://github.com/spring-cloud/spring-cloud-circuitbreaker/pull/301)).
- Spring Cloud Commons: new option to combine instances from all reactive discovery clients ([#1786](https://github.com/spring-cloud/spring-cloud-commons/pull/1786)).
- Spring Cloud Config: OAuth 2 support in the Config Client ([#3129](https://github.com/spring-cloud/spring-cloud-config/pull/3129)), Google Cloud Storage ([#3343](https://github.com/spring-cloud/spring-cloud-config/pull/3343)) and Google Cloud Parameter Manager ([#3278](https://github.com/spring-cloud/spring-cloud-config/pull/3278)) environment repositories, an HTTP property path notifier ([#3279](https://github.com/spring-cloud/spring-cloud-config/pull/3279)), Azure DevOps workload identity support ([#3272](https://github.com/spring-cloud/spring-cloud-config/pull/3272)), and an option to disable the default environment repository ([#3365](https://github.com/spring-cloud/spring-cloud-config/pull/3365)).
- Spring Cloud Gateway: Spring Cloud Gateway Server Web MVC adds WebSocket support ([#4324](https://github.com/spring-cloud/spring-cloud-gateway/pull/4324)) and the `LocalResponseCache` filter ([#4249](https://github.com/spring-cloud/spring-cloud-gateway/pull/4249)).
- Spring Cloud Kubernetes: high availability support for the Configuration Watcher.
- Spring Cloud Netflix: the Eureka client no longer uses `@LoadBalanced` `RestClient` and `WebClient` builders for its own transport ([#4602](https://github.com/spring-cloud/spring-cloud-netflix/pull/4602)), plus a pause handler for Eureka clients ([#4606](https://github.com/spring-cloud/spring-cloud-netflix/pull/4606)) and custom Eureka health status mapping ([#4593](https://github.com/spring-cloud/spring-cloud-netflix/pull/4593)).
- Spring Cloud OpenFeign: upgrade to Feign 13.17.
- Spring Cloud Stream: Spring Cloud Bus adds JGroups support and a Bus trace endpoint.
- Spring Cloud Vault: upgrade to Spring Vault 4.1.
- This release train includes security fixes. See [spring.io/security](https://spring.io/security) for the advisories.

# 2026.0.0

2026-11-20

 - Spring Cloud Build `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v5.1.0))
 - Spring Cloud Circuitbreaker `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/releases/tag/v5.1.0))
 - Spring Cloud Commons `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v5.1.0))
 - Spring Cloud Config `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v5.1.0))
 - Spring Cloud Consul `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v5.1.0))
 - Spring Cloud Function `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v5.1.0))
 - Spring Cloud Gateway `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.1.0))
 - Spring Cloud Kubernetes `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v5.1.0))
 - Spring Cloud Netflix `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v5.1.0))
 - Spring Cloud Openfeign `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v5.1.0))
 - Spring Cloud Stream `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v5.1.0))
 - Spring Cloud Task `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-task/releases/tag/v5.1.0))
 - Spring Cloud Vault `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v5.1.0))
 - Spring Cloud Zookeeper `5.1.0` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/releases/tag/v5.1.0))
 - Spring Cloud Starter Build `2026.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-release/releases/tag/v2026.0.0))

# 2026.0.0-RC2

2026-11-05

 - Spring Cloud Build `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v5.1.0-RC2))
 - Spring Cloud Circuitbreaker `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/releases/tag/v5.1.0-RC2))
 - Spring Cloud Commons `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v5.1.0-RC2))
 - Spring Cloud Config `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v5.1.0-RC2))
 - Spring Cloud Consul `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v5.1.0-RC2))
 - Spring Cloud Function `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v5.1.0-RC2))
 - Spring Cloud Gateway `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.1.0-RC2))
 - Spring Cloud Kubernetes `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v5.1.0-RC2))
 - Spring Cloud Netflix `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v5.1.0-RC2))
 - Spring Cloud Openfeign `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v5.1.0-RC2))
 - Spring Cloud Stream `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v5.1.0-RC2))
 - Spring Cloud Task `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-task/releases/tag/v5.1.0-RC2))
 - Spring Cloud Vault `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v5.1.0-RC2))
 - Spring Cloud Zookeeper `5.1.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/releases/tag/v5.1.0-RC2))
 - Spring Cloud Starter Build `2026.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-release/releases/tag/v2026.0.0-RC2))

# 2026.0.0-RC1

2026-10-23

 - Spring Cloud Build `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v5.1.0-RC1))
 - Spring Cloud Circuitbreaker `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/releases/tag/v5.1.0-RC1))
 - Spring Cloud Commons `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v5.1.0-RC1))
 - Spring Cloud Config `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v5.1.0-RC1))
 - Spring Cloud Consul `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v5.1.0-RC1))
 - Spring Cloud Function `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v5.1.0-RC1))
 - Spring Cloud Gateway `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.1.0-RC1))
 - Spring Cloud Kubernetes `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v5.1.0-RC1))
 - Spring Cloud Netflix `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v5.1.0-RC1))
 - Spring Cloud Openfeign `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v5.1.0-RC1))
 - Spring Cloud Stream `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v5.1.0-RC1))
 - Spring Cloud Task `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-task/releases/tag/v5.1.0-RC1))
 - Spring Cloud Vault `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v5.1.0-RC1))
 - Spring Cloud Zookeeper `5.1.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/releases/tag/v5.1.0-RC1))
 - Spring Cloud Starter Build `2026.0.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-release/releases/tag/v2026.0.0-RC1))

# 2026.0.0-M1

2026-09-24

 - Spring Cloud Build `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v5.1.0-M1))
 - Spring Cloud Bus `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-bus/releases/tag/v5.1.0-M1))
 - Spring Cloud Circuitbreaker `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/releases/tag/v5.1.0-M1))
 - Spring Cloud Commons `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v5.1.0-M1))
 - Spring Cloud Config `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v5.1.0-M1))
 - Spring Cloud Consul `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v5.1.0-M1))
 - Spring Cloud Function `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v5.1.0-M1))
 - Spring Cloud Gateway `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.1.0-M1))
 - Spring Cloud Kubernetes `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v5.1.0-M1))
 - Spring Cloud Netflix `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v5.1.0-M1))
 - Spring Cloud Openfeign `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v5.1.0-M1))
 - Spring Cloud Stream `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v5.1.0-M1))
 - Spring Cloud Task `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-task/releases/tag/v5.1.0-M1))
 - Spring Cloud Vault `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v5.1.0-M1))
 - Spring Cloud Zookeeper `5.1.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/releases/tag/v5.1.0-M1))
 - Spring Cloud Starter Build `2026.0.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-release/releases/tag/v2026.0.0-M1))

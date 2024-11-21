# Breaking Changes


* Spring Cloud CLI
  * This project has been removed from the release train.
* Spring Cloud Cloudfoundry
  * This project has been removed from the release train.
* Spring Cloud Commons
  * AsyncRestTemplate has been removed in Spring Framework 6, therefore auto-configuration for LoadBalancer has been removed.
  * Migrated to new Spring Security OAuth 2 for Token Relay.
  * `spring.config.use-legacy-processing=true` no longer enables bootstrap because of changes in Spring Boot 3.0. Please use `spring.cloud.bootstrap.enabled=true`.
  * LoadBalancer `ResponseData` now uses `org.springframework.http.HttpStatusCode`.
  * Deprecated constructors have been removed from `ReactorLoadBalancerExchangeFilterFunction`, `RetryableLoadBalancerExchangeFilterFunction`, `RetryLoadBalancerInterceptor`, `BlockingLoadBalancerClient`, `HealthCheckServiceInstanceListSupplier`, `HintBasedServiceInstanceListSupplier`, `LoadBalancerServiceInstanceCookieTransformer`, `RequestBasedStickySessionServiceInstanceListSupplier`, `LoadBalancerClientFactory`. There are newer constructors in place that the users will need to migrate to.
  * The way the scheme is being resolved for service instances has been changed [#1168](https://github.com/spring-cloud/spring-cloud-commons/pull/1168). The users can now override the `getScheme()` method to provide their own implementation and might need to do so to maintain compatibility.
  * Removed `@EnableCircuitBreaker` as it was only used by Hystrix in Spring Cloud Netflix which is no longer supported
  * Remove `@SpringCloudApplication` annotation.  `@EnableDiscoveryClient` and `@EnableCircuitBreaker` are no longer needed.
  * Removed classes and interfaces under `org.springframework.commons.httpclient` [#1171](https://github.com/spring-cloud/spring-cloud-commons/issues/1171)
* [Spring Cloud Contract](https://github.com/spring-cloud/spring-cloud-contract/wiki/Spring-Cloud-Contract-4.0-Migration-Guide)
* Spring Cloud Sleuth
  * This project has been removed from the release train. The core of this project has moved to [Micrometer Tracing](https://micrometer.io/docs/tracing) project and the instrumentations will be moved to [Micrometer](https://micrometer.io) and all respective projects (no longer all instrumentations will be done in a single repository.
* Spring Cloud Kubernetes
  * In versions prior to 3.0.0-M1, Kubernetes awareness was implemented using `spring.cloud.kubernetes.enabled` property. This property was removed and is un-supported. Instead, we use Spring Boot API: [ConditionalOnCloudPlatform](https://docs.spring.io/spring-boot/docs/current/api/org/springframework/boot/autoconfigure/condition/ConditionalOnCloudPlatform.html). If it is needed to explicitly enable or disable this awareness, use `spring.main.cloud-platform=NONE/KUBERNETES`.
* Spring Cloud OpenFeign
  * LoadBalancer `ResponseData` now uses `org.springframework.http.HttpStatusCode`.
  * OAuth2 support has been migrated to Spring Security OAuth2 client.
  * `feign.autoconfiguration.jackson.enabled` is now set to `true` by default.
  * In keeping with the changes in the upstream Feign project, `decode404` property and `decode404` segments in method signatures have been changed to `dismiss404`.
  * Deprecated constructors and methods have been removed.
  * In keeping with the changes in Spring Framework, support for Apache HttpClient 4 has been removed. Apache HttpClient 5 is the recommended replacement and its support has been available for some time now.
  * `spring.cloud.openfeign.metrics` property prefix has been changed to `spring.cloud.openfeign.micrometer`.
  * The property prefix for Spring Cloud OpenFeign has changed from `feign` to `spring.cloud.openfeign`.
* Spring Cloud Netflix
  * Removed unnecessary `@EnableEurekaClient` annotation
  * Removed deprecated `RestTemplateDiscoveryClientOptionalArgs#RestTemplateDiscoveryClientOptionalArgs()` constructor
  * Switched to default eager `@FeignClient` attribute resolution. If you would like to go back to lazy attributes resolution (for example, for tests with Spring Cloud Contract integration), set `spring.cloud.openfeign.lazy-attributes-resolution` to `true`.

















# 2022.0.9

2024-11-21

 - Spring Cloud Contract `4.0.9` ([issues](https://github.com/spring-cloud/spring-cloud-contract/releases/tag/v4.0.9))
 - Spring Cloud Netflix `4.0.7` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v4.0.7))
 - Spring Cloud Starter Build `2022.0.9` ([issues](https://github.com/spring-cloud/spring-cloud-starter-build/releases/tag/v2022.0.9))
 - Spring Cloud Build `4.0.10` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v4.0.10))
 - Spring Cloud Openfeign `4.0.8` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v4.0.8))


# 2022.0.8

2024-09-09

 - Spring Cloud Bus `4.0.4` ([issues](https://github.com/spring-cloud/spring-cloud-bus/releases/tag/v4.0.4))
 - Spring Cloud Contract `4.0.8` ([issues](https://github.com/spring-cloud/spring-cloud-contract/releases/tag/v4.0.8))
 - Spring Cloud Gateway `4.0.11` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v4.0.11))
 - Spring Cloud Zookeeper `4.0.3` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/releases/tag/v4.0.3))
 - Spring Cloud Build `4.0.9` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v4.0.9))
 - Spring Cloud Config `4.0.8` ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v4.0.8))
 - Spring Cloud Task `3.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-task/releases/tag/v3.0.5))
 - Spring Cloud Function `4.0.9` ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v4.0.9))
 - Spring Cloud Kubernetes `3.0.6` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v3.0.6))
 - Spring Cloud Openfeign `4.0.7` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v4.0.7))
 - Spring Cloud Stream `4.0.6` ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v4.0.6))
 - Spring Cloud Vault `4.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v4.0.5))
 - Spring Cloud Commons `4.0.6` ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v4.0.6))
 - Spring Cloud Circuitbreaker `3.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/releases/tag/v3.0.5))
 - Spring Cloud Starter Build `2022.0.8` ([issues](https://github.com/spring-cloud/spring-cloud-starter-build/releases/tag/v2022.0.8))
 - Spring Cloud Netflix `4.0.6` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v4.0.6))
 - Spring Cloud Consul `4.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v4.0.5))


# 2022.0.7

2024-05-29

 - Spring Cloud Starter Build `2022.0.7` ([issues](https://github.com/spring-cloud/spring-cloud-starter-build/releases/tag/v2022.0.7))
 - Spring Cloud Build `4.0.8` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v4.0.8))
 - Spring Cloud Config `4.0.7` ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v4.0.7))
 - Spring Cloud Vault `4.0.4` ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v4.0.4))


# 2022.0.6-SNAPSHOT

2024-02-23

 - Spring Cloud Netflix `4.0.5-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v4.0.5-SNAPSHOT))
 - Spring Cloud Function `4.0.7-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v4.0.7-SNAPSHOT))
 - Spring Cloud Gateway `4.0.10-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v4.0.10-SNAPSHOT))
 - Spring Cloud Kubernetes `3.0.6-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v3.0.6-SNAPSHOT))
 - Spring Cloud Commons `4.0.6-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v4.0.6-SNAPSHOT))
 - Spring Cloud Contract `4.0.6-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-contract/releases/tag/v4.0.6-SNAPSHOT))
 - Spring Cloud Config `4.0.6-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v4.0.6-SNAPSHOT))
 - Spring Cloud Bus `4.0.4-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-bus/releases/tag/v4.0.4-SNAPSHOT))
 - Spring Cloud Stream `4.0.6-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v4.0.6-SNAPSHOT))
 - Spring Cloud Openfeign `4.0.7-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v4.0.7-SNAPSHOT))
 - Spring Cloud Zookeeper `4.0.3-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/releases/tag/v4.0.3-SNAPSHOT))
 - Spring Cloud Build `4.0.7-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v4.0.7-SNAPSHOT))
 - Spring Cloud Task `3.0.5-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-task/releases/tag/v3.0.5-SNAPSHOT))
 - Spring Cloud Consul `4.0.5-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v4.0.5-SNAPSHOT))
 - Spring Cloud Vault `4.0.3-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v4.0.3-SNAPSHOT))
 - Spring Cloud Circuitbreaker `3.0.5-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/releases/tag/v3.0.5-SNAPSHOT))
 - Spring Cloud Starter Build `2022.0.6-SNAPSHOT` ([issues](https://github.com/spring-cloud/spring-cloud-starter-build/releases/tag/v2022.0.6-SNAPSHOT))


# 2022.0.5

2024-01-26

 - Spring Cloud Vault `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v4.0.2))
 - Spring Cloud Bus `4.0.3` ([issues](https://github.com/spring-cloud/spring-cloud-bus/releases/tag/v4.0.3))
 - Spring Cloud Zookeeper `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/releases/tag/v4.0.2))
 - Spring Cloud Openfeign `4.0.6` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v4.0.6))
 - Spring Cloud Commons `4.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v4.0.5))
 - Spring Cloud Task `3.0.4` ([issues](https://github.com/spring-cloud/spring-cloud-task/releases/tag/v3.0.4))
 - Spring Cloud Kubernetes `3.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v3.0.5))
 - Spring Cloud Function `4.0.6` ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v4.0.6))
 - Spring Cloud Circuitbreaker `3.0.4` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/releases/tag/v3.0.4))
 - Spring Cloud Netflix `4.0.4` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v4.0.4))
 - Spring Cloud Starter Build `2022.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-starter-build/releases/tag/v2022.0.5))
 - Spring Cloud Stream `4.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v4.0.5))
 - Spring Cloud Gateway `4.0.9` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v4.0.9))
 - Spring Cloud Build `4.0.6` ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v4.0.6))
 - Spring Cloud Config `4.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v4.0.5))
 - Spring Cloud Consul `4.0.4` ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v4.0.4))
 - Spring Cloud Contract `4.0.5` ([issues](https://github.com/spring-cloud/spring-cloud-contract/releases/tag/v4.0.5))


# 2022.0.3

2023-05-25

See all issues and pull requests for this release [here](https://github.com/orgs/spring-cloud/projects/107).

 - Spring Cloud Kubernetes `3.0.3` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/58?closed=1))
 - Spring Cloud Task `3.0.3` 
 - Spring Cloud Function `4.0.3` 
 - Spring Cloud Commons `4.0.3` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/113?closed=1))
 - Spring Cloud Circuitbreaker `3.0.2` 
 - Spring Cloud Openfeign `4.0.3` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/64?closed=1))
 - Spring Cloud Gateway `4.0.6` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/83?closed=1))
 - Spring Cloud Stream `4.0.3` 
 - Spring Cloud Contract `4.0.3` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/101?closed=1))
 - Spring Cloud Config `4.0.3` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/115?closed=1))
 - Spring Cloud Build `4.0.3` 
 - Spring Cloud Starter Build `2022.0.3` 
 - Spring Cloud Netflix `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/milestone/121?closed=1))


# 2022.0.2

2023-03-28

[All issues/PRs](https://github.com/orgs/spring-cloud/projects/104/views/1?layout=board)

 - Spring Cloud Vault `4.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-vault/milestone/55?closed=1))
 - Spring Cloud Circuitbreaker `3.0.1` 
 - Spring Cloud Kubernetes `3.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/57?closed=1))
 - Spring Cloud Task `3.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/71?closed=1))
 - Spring Cloud Function `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-function/milestone/46?closed=1))
 - Spring Cloud Commons `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/112?closed=1))
 - Spring Cloud Openfeign `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/61?closed=1))
 - Spring Cloud Stream `4.0.2` 
 - Spring Cloud Consul `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-consul/milestone/67?closed=1))
 - Spring Cloud Contract `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/100?closed=1))
 - Spring Cloud Gateway `4.0.4` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/79?closed=1))
 - Spring Cloud Config `4.0.2` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/113?closed=1))
 - Spring Cloud Netflix `4.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/milestone/119?closed=1))
 - Spring Cloud Build `4.0.2` 
 - Spring Cloud Starter Build `2022.0.2` 


# 2022.0.1

2023-01-25

 - Spring Cloud Function `4.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-function/milestone/45?closed=1))
 - Spring Cloud Task `3.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/70?closed=1))
 - Spring Cloud Kubernetes `3.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/56?closed=1))
 - Spring Cloud Openfeign `4.0.1` 
 - Spring Cloud Bus `4.0.1` 
 - Spring Cloud Stream `4.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-stream/milestone/85?closed=1))
 - Spring Cloud Commons `4.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/111?closed=1))
 - Spring Cloud Contract `4.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/98?closed=1))
 - Spring Cloud Netflix `4.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/milestone/117?closed=1))
 - Spring Cloud Consul `4.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-consul/milestone/65?closed=1))
 - Spring Cloud Config `4.0.1` 
 - Spring Cloud Build `4.0.1` 
 - Spring Cloud Starter Build `2022.0.1` 
 - Spring Cloud Gateway `4.0.1` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/75?closed=1))


# 2022.0.0

2022-12-16

 - Spring Cloud Vault `4.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-vault/milestone/53?closed=1))
 - Spring Cloud Kubernetes `3.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/55?closed=1))
 - Spring Cloud Function `4.0.0` 
 - Spring Cloud Zookeeper `4.0.0` 
 - Spring Cloud Circuitbreaker `3.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/milestone/19?closed=1))
 - Spring Cloud Task `3.0.0` 
 - Spring Cloud Bus `4.0.0` 
 - Spring Cloud Stream `4.0.0` 
 - Spring Cloud Openfeign `4.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/59?closed=1))
 - Spring Cloud Commons `4.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/109?closed=1))
 - Spring Cloud Contract `4.0.0` 
 - Spring Cloud Starter Build `2022.0.0` 
 - Spring Cloud Netflix `4.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/milestone/117?closed=1))
 - Spring Cloud Consul `4.0.0` 
 - Spring Cloud Config `4.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/112?closed=1))
 - Spring Cloud Build `4.0.0` 
 - Spring Cloud Gateway `4.0.0` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/74?closed=1))



# 2022.0.0-RC3

2022-12-01

 - Spring Cloud Task `3.0.0-RC3` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/68?closed=1))
 - Spring Cloud Contract `4.0.0-RC3` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/97?closed=1))
 - Spring Cloud Kubernetes `3.0.0-RC3` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/54?closed=1))
 - Spring Cloud Bus `4.0.0-RC3` 
 - Spring Cloud Function `4.0.0-RC3` 
 - Spring Cloud Circuitbreaker `3.0.0-RC3` 
 - Spring Cloud Zookeeper `4.0.0-RC3` 
 - Spring Cloud Commons `4.0.0-RC3` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/108?closed=1))
 - Spring Cloud Vault `4.0.0-RC3` ([issues](https://github.com/spring-cloud/spring-cloud-vault/milestone/54?closed=1))
 - Spring Cloud Openfeign `4.0.0-RC3` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/58?closed=1))
 - Spring Cloud Stream `4.0.0-RC3` 
 - Spring Cloud Starter Build `2022.0.0-RC3` 
 - Spring Cloud Consul `4.0.0-RC3` 
 - Spring Cloud Config `4.0.0-RC3` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/111?closed=1))
 - Spring Cloud Build `4.0.0-RC3` 
 - Spring Cloud Gateway `4.0.0-RC3` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/73?closed=1))
 - Spring Cloud Netflix `4.0.0-RC3` 


# 2022.0.0-RC2

[All issues](https://github.com/orgs/spring-cloud/projects/87)

2022-11-17

 - Spring Cloud Task `3.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/67?closed=1))
 - Spring Cloud Bus `4.0.0-RC2` 
 - Spring Cloud Contract `4.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/95?closed=1))
 - Spring Cloud Circuitbreaker `3.0.0-RC2` 
 - Spring Cloud Function `4.0.0-RC2` 
 - Spring Cloud Openfeign `4.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/57?closed=1))
 - Spring Cloud Zookeeper `4.0.0-RC2` 
 - Spring Cloud Commons `4.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/107?closed=1))
 - Spring Cloud Vault `4.0.0-RC2` 
 - Spring Cloud Kubernetes `3.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/52?closed=1))
 - Spring Cloud Stream `4.0.0-RC2` 
 - Spring Cloud Starter Build `2022.0.0-RC2` 
 - Spring Cloud Consul `4.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-consul/milestone/64?closed=1))
 - Spring Cloud Config `4.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/109?closed=1))
 - Spring Cloud Build `4.0.0-RC2` 
 - Spring Cloud Gateway `4.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/72?closed=1))
 - Spring Cloud Netflix `4.0.0-RC2` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/milestone/116?closed=1))


# 2022.0.0-RC1

2022-10-28

 - Spring Cloud Bus `4.0.0-RC1` 
 - Spring Cloud Contract `4.0.0-RC1` 
 - Spring Cloud Function `4.0.0-RC1` 
 - Spring Cloud Vault `4.0.0-RC1` 
 - Spring Cloud Circuitbreaker `3.0.0-RC1` 
 - Spring Cloud Openfeign `4.0.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/56?closed=1))
 - Spring Cloud Zookeeper `4.0.0-RC1` 
 - Spring Cloud Commons `4.0.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/106?closed=1))
 - Spring Cloud Kubernetes `3.0.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/51?closed=1))
 - Spring Cloud Task `3.0.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/66?closed=1))
 - Spring Cloud Netflix `4.0.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/milestone/115?closed=1))
 - Spring Cloud Stream `4.0.0-RC1` 
 - Spring Cloud Consul `4.0.0-RC1` 
 - Spring Cloud Starter Build `2022.0.0-RC1` 
 - Spring Cloud Gateway `4.0.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/71?closed=1))
 - Spring Cloud Config `4.0.0-RC1` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/108?closed=1))
 - Spring Cloud Build `4.0.0-RC1` 


# 2022.0.0-M5

2022-10-06

NOTE: To use Eureka in this milestone, you will need to add the Netflix Candidates repository.
```
<repository>
       <id>netflix-candidates</id>
       <name>Netflix Candidates</name>
       <url>https://artifactory-oss.prod.netflix.net/artifactory/maven-oss-candidates</url> 
       <snapshots>
	    <enabled>false</enabled>
       </snapshots>
</repository>
```

 - Spring Cloud Stream `4.0.0-M5` 
 - Spring Cloud Config `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/105?closed=1))
 - Spring Cloud Build `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-build/milestone/41?closed=1))
 - Spring Cloud Consul `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-consul/milestone/63?closed=1))
 - Spring Cloud Gateway `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/70?closed=1))
 - Spring Cloud Kubernetes `3.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/49?closed=1))
 - Spring Cloud Netflix `4.0.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/milestone/110?closed=1))
 - Spring Cloud Starter Build `2022.0.0-M5` 
 - Spring Cloud Circuitbreaker `3.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/milestone/17?closed=1))
 - Spring Cloud Contract `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/93?closed=1))
 - Spring Cloud Bus `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-bus/milestone/49?closed=1))
 - Spring Cloud Function `4.0.0-M5` 
 - Spring Cloud Task `3.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/62?closed=1))
 - Spring Cloud Zookeeper `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/milestone/40?closed=1))
 - Spring Cloud Openfeign `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/53?closed=1))
 - Spring Cloud Vault `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-vault/milestone/52?closed=1))
 - Spring Cloud Commons `4.0.0-M5` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/104?closed=1))


# 2022.0.0-M4

2022-07-29

 - Spring Cloud Stream `4.0.0-M4` 
 - Spring Cloud Config `4.0.0-M4` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/103?closed=1))
 - Spring Cloud Build `4.0.0-M4` 
 - Spring Cloud Consul `4.0.0-M4` ([issues](https://github.com/spring-cloud/spring-cloud-consul/milestone/62?closed=1))
 - Spring Cloud Kubernetes `3.0.0-M4` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/47?closed=1))
 - Spring Cloud Gateway `4.0.0-M4` 
 - Spring Cloud Starter Build `2022.0.0-M4` 
 - Spring Cloud Circuitbreaker `3.0.0-M4` 
 - Spring Cloud Contract `4.0.0-M4` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/92?closed=1))
 - Spring Cloud Bus `4.0.0-M4` 
 - Spring Cloud Function `4.0.0-M4` 
 - Spring Cloud Task `3.0.0-M4` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/61?closed=1))
 - Spring Cloud Zookeeper `4.0.0-M4` 
 - Spring Cloud Openfeign `4.0.0-M4` 
 - Spring Cloud Vault `4.0.0-M4` ([issues](https://github.com/spring-cloud/spring-cloud-vault/milestone/51?closed=1))
 - Spring Cloud Commons `4.0.0-M4` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/102?closed=1))


# 2022.0.0-M3

2022-06-15

 - Spring Cloud Stream `4.0.0-M3` 
 - Spring Cloud Config `4.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/101?closed=1))
 - Spring Cloud Build `4.0.0-M3` 
 - Spring Cloud Starter Build `2022.0.0-M3` 
 - Spring Cloud Kubernetes `3.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/44?closed=1))
 - Spring Cloud Circuitbreaker `3.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/milestone/15?closed=1))
 - Spring Cloud Contract `4.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/88?closed=1))
 - Spring Cloud Consul `4.0.0-M3` 
 - Spring Cloud Gateway `4.0.0-M3` 
 - Spring Cloud Function `4.0.0-M3` 
 - Spring Cloud Vault `4.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-vault/milestone/50?closed=1))
 - Spring Cloud Bus `4.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-bus/milestone/48?closed=1))
 - Spring Cloud Zookeeper `4.0.0-M3` 
 - Spring Cloud Task `3.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/58?closed=1))
 - Spring Cloud Openfeign `4.0.0-M3` 
 - Spring Cloud Commons `4.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/101?closed=1))


# 2022.0.0-M2

All [issues](https://github.com/orgs/spring-cloud/projects/73)

2022-04-01

 - Spring Cloud Stream `4.0.0-M2` 
 - Spring Cloud Config `4.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/100?closed=1))
 - Spring Cloud Build `4.0.0-M2` 
 - Spring Cloud Kubernetes `3.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/42?closed=1))
 - Spring Cloud Circuitbreaker `3.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/milestone/13?closed=1))
 - Spring Cloud Contract `4.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/85?closed=1))
 - Spring Cloud Consul `4.0.0-M2` 
 - Spring Cloud Gateway `4.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/64?closed=1))
 - Spring Cloud Starter Build `2022.0.0-M2` 
 - Spring Cloud Function `4.0.0-M2` 
 - Spring Cloud Vault `4.0.0-M2` 
 - Spring Cloud Bus `4.0.0-M2` 
 - Spring Cloud Zookeeper `4.0.0-M2` 
 - Spring Cloud Task `3.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/56?closed=1))
 - Spring Cloud Commons `4.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/99?closed=1))
 - Spring Cloud Openfeign `4.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/51?closed=1))


# 2022.0.0-M1

All [issues](https://github.com/orgs/spring-cloud/projects/71)

2022-01-27

 - Spring Cloud Vault `4.0.0-M1` 
 - Spring Cloud Config `4.0.0-M1` 
 - Spring Cloud Zookeeper `4.0.0-M1` 
 - Spring Cloud Commons `4.0.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/98?closed=1))
 - Spring Cloud Kubernetes `3.0.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/milestone/41?closed=1))
 - Spring Cloud Task `3.0.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-task/milestone/51?closed=1))
 - Spring Cloud Starter Build `2022.0.0-M1` 
 - Spring Cloud Circuitbreaker `3.0.0-M1` 
 - Spring Cloud Bus `4.0.0-M1` 
 - Spring Cloud Consul `4.0.0-M1` ([issues](https://github.com/spring-cloud/spring-cloud-consul/milestone/60?closed=1))
 - Spring Cloud Gateway `4.0.0-M1` 
 - Spring Cloud Openfeign `4.0.0-M1` 
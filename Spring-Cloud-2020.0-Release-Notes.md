# Backwards incompatible changes

- As [announced](https://spring.io/blog/2019/12/23/spring-cloud-roadmap-and-hoxton-and-greenwich-maintenance-and-eol-announcements), the following modules have been removed from spring-cloud-netflix:
  - spring-cloud-netflix-archaius
  - spring-cloud-netflix-concurrency-limits
  - spring-cloud-netflix-core
  - spring-cloud-netflix-dependencies
  - spring-cloud-netflix-hystrix
  - spring-cloud-netflix-hystrix-contract
  - spring-cloud-netflix-hystrix-dashboard
  - spring-cloud-netflix-hystrix-stream
  - spring-cloud-netflix-ribbon
  - spring-cloud-netflix-sidecar
  - spring-cloud-netflix-turbine
  - spring-cloud-netflix-turbine-stream
  - spring-cloud-netflix-zuul
  - spring-cloud-starter-netflix-archaius
  - spring-cloud-starter-netflix-hystrix
  - spring-cloud-starter-netflix-hystrix-dashboard
  - spring-cloud-starter-netflix-ribbon
  - spring-cloud-starter-netflix-turbine
  - spring-cloud-starter-netflix-turbine-stream
  - spring-cloud-starter-netflix-zuul


- Bootstrap is no longer enabled by default
  - TODO: how to re-enable
- TODO: describe new Spring Boot spring.config.import=configserver:
- TODO: describe new Spring Boot spring.config.import=zookeeper:
- Previously the property to disable the Spring Cloud Config Client Health Indicator was `health.config.enabled=false`. It is now `management.health.config.enabled=false`.
  - TODO: describe previous behavior and new.
- The `spring-cloud-gateway-core` modules was moved to `spring-cloud-gateway-server`.
- spring-cloud-bus moves to spring-cloud-function
- actuator endpoints with dashes changed (bus-* -> bus*)
- spring.cloud.gateway.global-filter.gateway-metrics.enabled=false new property

# 2020.0.0-M3

[All Issues](https://github.com/orgs/spring-cloud/projects/42)

2020-07-23

 - Spring Cloud Sleuth `3.0.0-M3` 
 - Spring Cloud Kubernetes `2.0.0-M3` 
 - Spring Cloud Consul `3.0.0-M3` 
 - Spring Cloud Config `3.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-config/milestone/77?closed=1))
 - Spring Cloud Gateway `3.0.0-M3` 
 - Spring Cloud Starter Build `2020.0.0-M3` 
 - Spring Cloud Circuitbreaker `2.0.0-M3` 
 - Spring Cloud Contract `3.0.0-M3` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/67?closed=1))
 - Spring Cloud Cloudfoundry `3.0.0-M3` 
 - Spring Cloud Security `3.0.0-M3` 
 - Spring Cloud Netflix `3.0.0-M3` 
 - Spring Cloud Cli `3.0.0-M3` 
 - Spring Cloud Bus `3.0.0-M3` 
 - Spring Cloud Zookeeper `3.0.0-M3` 
 - Spring Cloud Commons `3.0.0-M3` 
 - Spring Cloud Vault `3.0.0-M3` 
 - Spring Cloud Openfeign `3.0.0-M3` 


# 2020.0.0-M2

[All Issues](https://github.com/orgs/spring-cloud/projects/39)

2020-05-29

 - Spring Cloud Netflix `3.0.0-M2` 
 - Spring Cloud Sleuth `3.0.0-M2` 
 - Spring Cloud Consul `3.0.0-M2` 
 - Spring Cloud Kubernetes `2.0.0-M2` 
 - Spring Cloud Gateway `3.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/38?closed=1))
 - Spring Cloud Circuitbreaker `2.0.0-M2` 
 - Spring Cloud Contract `3.0.0-M2` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/65?closed=1))
 - Spring Cloud Starter Build `2020.0.0-M2` 
 - Spring Cloud Config `3.0.0-M2` 
 - Spring Cloud Build `3.0.0-M2` 
 - Spring Cloud Cloudfoundry `3.0.0-M2` 
 - Spring Cloud Security `3.0.0-M2` 
 - Spring Cloud Bus `3.0.0-M2` 
 - Spring Cloud Cli `3.0.0-M2` 
 - Spring Cloud Vault `3.0.0-M2` 
 - Spring Cloud Zookeeper `3.0.0-M2` 
 - Spring Cloud Commons `3.0.0-M2` 
 - Spring Cloud Openfeign `3.0.0-M2` 


# 2020.0.0-M1

2020-04-16

 - Spring Cloud Netflix `3.0.0.M1` ([issues](https://github.com/spring-cloud/spring-cloud-netflix/milestone/88?closed=1))
 - Spring Cloud Function `3.1.0.M1` 
 - Spring Cloud Sleuth `3.0.0.M1` ([issues](https://github.com/spring-cloud/spring-cloud-sleuth/milestone/74?closed=1))
 - Spring Cloud Consul `3.0.0.M1` ([issues](https://github.com/spring-cloud/spring-cloud-consul/milestone/47?closed=1))
 - Spring Cloud Kubernetes `2.0.0.M1` 
 - Spring Cloud Gateway `3.0.0.M1` ([issues](https://github.com/spring-cloud/spring-cloud-gateway/milestone/36?closed=1))
 - Spring Cloud Circuitbreaker `2.0.0.M1` 
 - Spring Cloud Contract `3.0.0.M1` ([issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/63?closed=1))
 - Spring Cloud Starter Build `2020.0.0-M1` 
 - Spring Cloud Config `3.0.0.M1` 
 - Spring Cloud Build `3.0.0.M1` 
 - Spring Cloud Cloudfoundry `3.0.0.M1` 
 - Spring Cloud Security `3.0.0.M1` 
 - Spring Cloud Bus `3.0.0.M1` 
 - Spring Cloud Vault `3.0.0.M1` 
 - Spring Cloud Zookeeper `3.0.0.M1` ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/milestone/28?closed=1))
 - Spring Cloud Commons `3.0.0.M1` ([issues](https://github.com/spring-cloud/spring-cloud-commons/milestone/72?closed=1))
 - Spring Cloud Openfeign `3.0.0.M1` ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/milestone/23?closed=1))



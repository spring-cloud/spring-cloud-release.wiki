# Breaking Changes

* Spring Cloud Commons
  * AsyncRestTemplate has been removed in Spring Framework 6, therefor auto-configuration for load balancer has been removed.
  * Migrated to new Spring Security OAuth 2 for Token Relay.
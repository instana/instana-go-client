# Changelog

## [v1.6.5](https://github.com/instana/instana-go-client/releases/tag/v1.6.5) - 2026-12-09

### Added
- **Resource Actions (Enable/Disable)**: Added `ResourceActions(basePath)` to the `InstanaAPI` interface, returning a new `rest.ActionRestResource` that invokes `{basePath}/{id}/{action}` sub-endpoints (supports `PUT`, `POST`, and `PATCH` via `rest.ActionMethod`), with `rest.ActionEnable` and `rest.ActionDisable` constants
- **Infrastructure Alert Configuration**: Added read-only `Enabled` field to `InfraAlertConfig`
- **Log Alert Configuration**: Added read-only `Enabled` field to `LogAlertConfig`
- **SLO Alert Configuration**: Added read-only `Enabled` field to `SloAlertConfig`
- **Synthetic Alert Configuration**: Added read-only `Enabled` field to `SyntheticAlertConfig`


## [v1.6.4](https://github.com/instana/instana-go-client/releases/tag/v1.6.4) - 2026-10-23

### Added
- **Team Scope (RBAC)**: Added `LoggingPerspectives` and `ApdexIDs` fields to `TeamScope`
- **Synthetic Alert Configuration**: Added `IncludeOnDemand`, `EvaluationType`, and `AffectedLocationsCount` fields to `SyntheticAlertConfig`



## [v1.6.3](https://github.com/instana/instana-go-client/releases/tag/v1.6.3) - 2026-10-22

### Added
- **HTTP 403 Error Details**: Included response body in error messages on HTTP 403 Forbidden responses to provide detailed error context and facilitate debugging
- **Authentication Error Status Code**: Updated `AuthenticationError` constructor to accept and retain the specific HTTP status code (supporting both 401 Unauthorized and 403 Forbidden)


## [v1.6.2](https://github.com/instana/instana-go-client/releases/tag/v1.6.2) - 2026-10-08

### Added
- **Custom Event Specifications**: Support for transient event configurations with `TransientEventEnabled`, `TransientEventThreshold`, and `TransientEventAlertMuted` fields
- **Infrastructure Alert Enhancements**:
  - Support for multi-rule configurations using the `RuleLogicalOperator` field on `InfraAlertConfig`
  - Per-rule metric scoping and tag filtering with `MetricGroupBy` and `MetricTagFilterExpression` on `InfraAlertRule`
- **Threshold Rule Range Bounds**: Added `UpperBound` and `LowerBound` to `ThresholdRule` to support range-based operators (`BETWEEN`, `OUTSIDE`)

### Fixed
- **Custom Event Specifications**: Corrected a typo in the JSON tag for `RuleSpecification.TagFilter` from `jsom:"tagFilter"` to `json:"tagFilter"`


## [v1.6.1](https://github.com/instana/instana-go-client/releases/tag/v1.6.1) - 2026-10-06

### Added
- **Rate Limit Header Parsing**: The REST client now parses  `X-RateLimit-Reset` response headers on HTTP 429 responses to determine the exact backoff duration
  - `X-RateLimit-Reset` supports Unix epoch timestamps


## [v1.6.0](https://github.com/instana/instana-go-client/releases/tag/v1.6.0) - 2026-09-29

### Added
- **Alerting Configuration**: Added `MuteUntil` field to `AlertingConfiguration`

- **API Token Permissions**: Added 3 new limited scope fields (`LimitedSAPScope`, `LimitedGenAICapabilitiesScope`, `LimitedLoggingPerspectivesScope`) and 9 new permission fields (`CanConfigureNetworkIntegrations`, `CanConfigureLoggingPerspectives`, `CanConfigureEntityPayloadTransformationRules`, `CanConfigureGenAIEvaluations`, `CanConfigureGenAISmartAlerts`, `CanConfigureApplicationBusinessCriticality`, `CanConfigureWebsiteBusinessCriticality`, `CanConfigureMobileAppBusinessCriticality`, `CanPlaybackSessionReplay`)

### Fixed
- **API Token**: Corrected JSON key for `LimitedLinuxKvmHypervisorScope` from `limitedLinuxKvmHypervisorScope` to `limitedLinuxKVMHypervisorScope`


## [v1.5.0](https://github.com/instana/instana-go-client/releases/tag/v1.5.0) - 2026-09-24

### Added
- **IP Filtering Resource**: Added support for tenant unit IP filtering API (`/api/settings/ip-filtering`)

- **Alerting Channel Enhancements**:
  - Support for IBM Z ChatOps (`Z_CHATOPS`), Salesforce (`SALESFORCE`), and IBM NS1 Connect (`NS1`) alerting channel types


## [v1.4.1](https://github.com/instana/instana-go-client/releases/tag/v1.4.1) - 2026-09-04

### Added
- **Synthetic Test ICMP**: Added support for ICMP (Ping) synthetic tests, enabling network reachability, round-trip time (RTT), and packet loss monitoring across target hosts and customizable validation rules


## [v1.4.0](https://github.com/instana/instana-go-client/releases/tag/v1.4.0) - 2026-09-01

### Added
- **Release Markers**: Added support for managing release markers via the Instana Release Markers API


## [v1.3.0](https://github.com/instana/instana-go-client/releases/tag/v1.3.0) - 2026-08-17

### Added
- **Synthetic Credentials**: Added support for the Synthetic Credentials API (`/api/synthetics/settings/credentials`)
  - `SyntheticCredential` struct with `CredentialName`, `CredentialValue`, `Applications`, `MobileApps`, `Websites`, and `RbacTags` fields
  - Custom REST resource implementation that re-fetches the full object via `/associations` after create/update, working around the empty-body API responses from `POST`/`PUT`
  - `GetOne` reads from the `/associations` sub-path to return the full credential including scope associations
  - `SyntheticCredentials()` accessor added to the `InstanaAPI` interface and client with lazy initialisation


## [v1.2.0](https://github.com/instana/instana-go-client/releases/tag/v1.2.0) - 2026-08-17

### Added
- **Session Settings**: Added support for the Session Settings API (`/api/settings/session`)
  - `SessionSettings` struct with `TokenLifeTimeInMillis` and `IdleTimeInMillis` fields
  - Singleton REST resource client with get/update operations
  - Server-enforced constraints: token lifetime 10 min–7 days, idle time 10 min–8 hours


## [v1.1.4](https://github.com/instana/instana-go-client/releases/tag/v1.1.4) - 2026-07-28

### Added
- **Group Mapping (RBAC)**: Added support for the Group Mapping API (`/api/settings/rbac/mappings`)
  - `GroupMapping` struct mapping IdP (LDAP, OIDC, SAML) attribute key/value pairs to Instana groups
  - Optional `TeamID` field for team-scoped mappings


## [v1.1.3](https://github.com/instana/instana-go-client/releases/tag/v1.1.3) - 2026-07-13

### Added
- **Mobile SLO Support**: Extended SLO configuration with mobile entity support
  - `SloMobileEntity` struct with mobile app IDs and tag filter expression
  - `NewSloMobileEntity` constructor defaulting filter to an empty AND expression
  - `MobileIds` field added to `SloEntity`
  - Blueprint type constants: `latency`, `availability`, `traffic`, `saturation`, `custom`, `advanced-custom`
  - `SloIndicator` extended with `Metric`, `GoodEvents`, and `BadEvents` fields for advanced custom blueprints


## [v1.1.2](https://github.com/instana/instana-go-client/releases/tag/v1.1.2) - 2026-07-07

### Added
- **RBAC Tags**: Added `RbacTags` field to `AlertingChannel`, `CustomDashboard`, and `SyntheticTest` API structs
  - Enables team/RBAC tag assignment for these resources in terraform-provider-instana
  - `SyntheticTest.RbacTags` type updated from `[]ApiTag` to `[]RbacTag` to align with the `RbacTag` struct


## [v1.1.1](https://github.com/instana/instana-go-client/releases/tag/v1.1.1) - 2026-07-01

### Added
- **Grace Period**: Added `grace_period` field support to `InfraAlertConfig` and `WebsiteAlertConfig`
- **Apdex Smart Alerts**: Extended `SloAlertConfig` with Apdex smart alert support
  - `SloAlertRuleAlertTypeApdex` constant (`"APDEX"`)
  - `SloAlertMetricScore` constant (`"SCORE"`)
  - `ApdexIds` field on `SloAlertConfig` for linking Apdex configurations to SLO alerts


## [v1.1.0](https://github.com/instana/instana-go-client/releases/tag/v1.1.0) - 2026-06-29

### Added
- **Apdex V2 Configuration Support**: Complete implementation of Apdex configuration management
  - Support for Application Apdex configurations with boundary scope options
  - Support for Website Apdex configurations with beacon types


## [v1.0.2](https://github.com/instana/instana-go-client/releases/tag/v1.0.2) - 2026-06-12

### Added
- **API Token Permissions**: Added 7 missing permission fields to API Token resource
  - `CanCollectNetTraceLogs` - Permission to collect network trace logs
  - `CanConfigureCustomEntities` - Permission to configure custom entities
  - `CanConfigureWebsiteConversions` - Permission to configure website conversions
  - `CanConfigureIPFiltering` - Permission to configure IP filtering
  - `CanConfigureLlmModelPrice` - Permission to configure LLM model pricing
  - `CanConfigurePersonallyIdentifiableInformationMasking` - Permission to configure PII masking
  - `CanDownloadAgentConfiguration` - Permission to download agent configuration


## [v1.0.1](https://github.com/instana/instana-go-client/releases/tag/v1.0.1) - 2026-06-08

### Added
- Added missing permissions for Roles
- Enhanced SLO resource handling


## [v1.0.0](https://github.com/instana/instana-go-client/releases/tag/v1.0.0) - 2026-04-14

### Added

#### API Resource Support
- **Alerting Channels**: Email, Slack, PagerDuty, Webhook, and more
- **Alerting Configurations**: Alert rule management
- **API Tokens**: Token lifecycle management
- **Application Alerts**: Application-level alert configurations
- **Application Configs**: Application monitoring configuration
- **Automation Actions**: Automated response actions
- **Automation Policies**: Policy-based automation rules
- **Built-in Event Specs**: Pre-defined event specifications
- **Custom Dashboards**: Dashboard creation and management
- **Custom Event Specs**: Custom event definitions
- **Groups**: RBAC group management
- **Host Agents**: Agent discovery and management
- **Infrastructure Alerts**: Infrastructure monitoring alerts
- **Log Alerts**: Log-based alerting
- **Maintenance Windows**: Scheduled maintenance configuration
- **Mobile Alerts**: Mobile app alert configurations
- **Mobile App Configs**: Mobile application monitoring
- **Roles**: RBAC role management
- **SLI Configs**: Service Level Indicator configurations
- **SLO Alerts**: Service Level Objective alerting
- **SLO Configs**: SLO definition and management
- **SLO Corrections**: SLO correction windows
- **Synthetic Alerts**: Synthetic monitoring alerts
- **Synthetic Locations**: Synthetic test location management
- **Synthetic Tests**: Synthetic test configuration
- **Teams**: Team management for RBAC
- **Users**: User account management
- **Website Alerts**: Website monitoring alerts
- **Website Monitoring**: Website monitoring configuration

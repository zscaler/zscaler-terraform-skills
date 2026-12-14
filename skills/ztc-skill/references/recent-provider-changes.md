# ZTC — Recent Provider Changes

*Auto-generated from `terraform-provider-ztc/CHANGELOG.md` — last updated 2026-12-14.*

Curated subset of recent provider releases that affect HCL users. Internal SDK bumps, library upgrades, and pure refactors are filtered out. Always cross-reference the full upstream changelog at <https://github.com/zscaler/terraform-provider-ztc/blob/master/CHANGELOG.md>.

## v0.3.2 — December 8, 2026

### Bug Fixes

- [PR #62](https://github.com/zscaler/terraform-provider-ztc/pull/62) - `ztc_zero_trust_gateway`: creating a Zero Trust Gateway now finishes as soon as the gateway is ready. Creates on AWS and GCP took about 16 minutes even when the gateway was healthy after 6 to 8, because the wait after create didn't see the status change right away. It now checks the gateway's current status every time.
- [PR #62](https://github.com/zscaler/terraform-provider-ztc/pull/62) - `ztc_zero_trust_gateway`: the check for pending changes before each create, update or delete now uses the current activation status. It could miss pending changes, so the API rejected the write, or keep reporting an activation as in progress after it had finished, so the operation timed out.
- [PR #62](https://github.com/zscaler/terraform-provider-ztc/pull/62) - `ztc_zero_trust_gateway`: plan, refresh, import, create and update now always show the gateway's current state, so changes made outside Terraform, such as a change in health status, show up on the next run.

## v0.3.1 — December 7, 2026

### Enhancements

- [PR #61](https://github.com/zscaler/terraform-provider-ztc/pull/61) - After creating a Zero Trust Gateway, `ztc_zero_trust_gateway` now waits until the gateway is provisioned: its health status is `HEALTHY` and its connection details are assigned (`endpoint_service_name` on AWS, `intercept_deployment_group` on GCP). Resources that use these attributes, such as the cloud endpoints that send traffic to the gateway, now get a usable value instead of `NOT_AVAILABLE`. Applies that create a gateway take longer as a result. The wait is limited by the new `create` timeout (default 30 minutes), which you can change with a `timeouts` block. If the gateway isn't ready in time, the apply fails and the gateway is marked as tainted, so the next apply replaces it.
- [PR #61](https://github.com/zscaler/terraform-provider-ztc/pull/61) - Added the read-only attribute `health_status` to the `ztc_zero_trust_gateway` resource.

## v0.3.0 — December 3, 2026

### Features

- [PR #60](https://github.com/zscaler/terraform-provider-ztc/pull/60) - Added the resource and data source `ztc_zero_trust_gateway` for managing Zero Trust Gateways on AWS and GCP. The resource sets the gateway's name, platform, region and availability zones, and its provisioning details: the location template, account groups, allowed accounts and additional AWS accounts. It exports `endpoint_service_name` (AWS) and `intercept_deployment_group` (GCP). Gateways can be imported by ID or name.
- [PR #60](https://github.com/zscaler/terraform-provider-ztc/pull/60) - The API rejects changes to Zero Trust Gateways while the tenant has pending configuration changes. Before each create, update or delete, `ztc_zero_trust_gateway` activates any pending changes, including changes made by other administrators, and waits up to 5 minutes for the activation to finish. If the changes can't be activated, the operation stops with an error and the gateway isn't changed.

## v0.2.1 — November 20, 2026

### Features

- [PR #58](https://github.com/zscaler/terraform-provider-ztc/pull/58) - Added the provider attribute `skip_credentials_validation` (env var `ZSCALER_SKIP_CREDENTIALS_VALIDATION`). When enabled, the provider skips credential validation and API client initialization so that configurations where every `ztc_*` resource and data source is conditionally disabled (e.g., `count = 0`) can plan and apply without credentials — e.g., multi-environment deployments where Zscaler is not present in every environment. A warning is emitted at configure time, and any resource or data source that does attempt an API call fails with an explanatory error instead of a panic. See ([ZPA Issue #684](https://github.com/zscaler/terraform-provider-zpa/issues/684)) for the motivating use case.

### Bug Fixes

- [PR #58](https://github.com/zscaler/terraform-provider-ztc/pull/58) - The `ztc_network_services` and `ztc_network_service_groups` data sources, and import of the `ztc_network_services` and `ztc_network_service_groups` resources by name, no longer fail with `INVALID_INPUT_ARGUMENT` `Invalid Page Size 1,000`. The API now rejects a page size of 1,000, which the lookups requested. Both lookups now read the whole list, 127 items per page, so they also find services and groups beyond the first page.
- [PR #58](https://github.com/zscaler/terraform-provider-ztc/pull/58) - Creating, updating or deleting many objects of the same type no longer triggers waves of rejected requests or long waits. Requests now follow the rate limits documented for each method and resource (for most resources, 2 reads and 1 create, update or delete per second, and 1,000 reads and 400 writes per hour). Before, several requests to the same resource were sent at once, the API rejected most of them, and the rejected requests counted toward the hourly limit. Requests that the API rejects no longer count toward that limit.

### Documentation

- [PR #58](https://github.com/zscaler/terraform-provider-ztc/pull/58) - Corrected the provider argument reference for `max_retries` (the default is `30`, not `5`) and `request_timeout` (the default is `0`, which selects the SDK's built-in 60-second timeout rather than disabling the timeout), and added a note explaining that rate limiting requires no configuration, that these are the only supported tuning attributes, that neither affects request throughput, and that Zscaler Go SDK environment variables such as `ZSCALER_CLIENT_RATE_LIMIT_MAX_RETRIES` are not part of the provider's configuration and are ignored.

## v0.2.0 — June 29, 2026

### Enhancements

- [PR #45](https://github.com/zscaler/terraform-provider-ztc/pull/45) - Fixed `ztc_edge_connector_group` panic with attribute type `ec_instances.0.dns_ip`

## v0.1.9 — May 13, 2026

### Enhancements

- [PR #38](https://github.com/zscaler/terraform-provider-ztc/pull/38) - Fixed resource and datasource `ztc_account_groups` to allow for proper simplified configuration.

## v0.1.8 — February 27, 2026

### Enhancements

- [PR #27](https://github.com/zscaler/terraform-provider-ztc/pull/27) - Added new resource and data source `ztc_dns_gateway` for managing DNS Gateway configurations.

## v0.1.6 — February 9, 2026

### Bug Fixes

- [PR #23](https://github.com/zscaler/terraform-provider-ztc/pull/23) - Fixed `ztc_traffic_forwarding_rule` READ function to accomodate OneAPI vs Legacy API availability.

## v0.1.5 — February 5, 2026

### Bug Fixes

- [PR #22](https://github.com/zscaler/terraform-provider-ztc/pull/22) - Fixed `ztc_traffic_forwarding_rule` READ function to accomodate OneAPI vs Legacy API availability.

## v0.1.4 — February 3, 2026

### Bug Fixes

- [PR #21](https://github.com/zscaler/terraform-provider-ztc/pull/21) - Fixed `ztc_traffic_forwarding_dns_rule`,  `ztc_traffic_forwarding_rule` and `ztc_traffic_log_forwarding_rule` resource reorder logic due to recent API enforcement changes. Included safeguard to prevent unnecessary reordering when the order is already correct.

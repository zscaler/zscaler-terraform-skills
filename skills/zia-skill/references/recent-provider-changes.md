# ZIA — Recent Provider Changes

*Auto-generated from `terraform-provider-zia/CHANGELOG.md` — last updated 2026-12-14.*

Curated subset of recent provider releases that affect HCL users. Internal SDK bumps, library upgrades, and pure refactors are filtered out. Always cross-reference the full upstream changelog at <https://github.com/zscaler/terraform-provider-zia/blob/master/CHANGELOG.md>.

## v4.8.20 — November 23, 2026

### Bug Fixes

- [PR #624](https://github.com/zscaler/terraform-provider-zia/pull/624) - Refreshing many `zia_user_management` resources no longer fails with `429` `Rate Limit (1/SECOND) exceeded` or `context deadline exceeded`. Each refresh of a `zia_user_management` resource, each lookup of the `zia_user_management` data source and each import of `zia_user_management` by name sent its own request to ZIA's user list, which ZIA limits to 10 requests per minute and 40 per hour, so a configuration with 334 users could not be refreshed within the limit. After the first few lookups, the provider now reads the user list once and uses it for all of these lookups during a plan or apply, plus one request for every 10,000 users in the tenant. On a tenant with 249 users, refreshing all 249 users sent 1 request instead of 249, and 737 data source lookups sent 4 requests instead of 737. Configurations with only a few users still send one request per lookup, and the `zia_user_management` data source sends its own request when `search` is set, as before. Creating, updating or deleting a user reads the list again for later lookups.

## v4.8.19 — November 19, 2026

### Bug Fixes

- [PR #622](https://github.com/zscaler/terraform-provider-zia/pull/622) - The `zia_firewall_filtering_network_service_groups` data source, and import of `zia_firewall_filtering_network_service_groups` by name, no longer fail with `INVALID_INPUT_ARGUMENT` `Invalid Page Size 1,000`. ZIA now rejects a page size above the tenant's service group limit (127 by default), and the lookups requested 1,000 groups per page. The `zia_firewall_filtering_network_service` data source, and import of `zia_firewall_filtering_network_service` by name, now find network services beyond the first 127 returned by the API. Both lookups now read the whole list, 127 items per page.
- [PR #622](https://github.com/zscaler/terraform-provider-zia/pull/622) - Creating, updating or deleting many objects of the same type no longer stalls for up to an hour. Requests now follow the rate limits that ZIA documents for each method and resource (for most resources, 1 create, update or delete per second and 400 per hour). Before, several requests to the same resource were sent at once, ZIA rejected most of them, and the rejected requests counted toward the hourly limit. Creating 127 network service groups stopped after 76 groups and waited 53 minutes; it now completes in under 3 minutes. Resources with lower documented limits, such as `zia_endpoint_dlp_rules`, now wait between requests instead of being rejected by ZIA.

## v4.8.18 — November 6, 2026

### Bug Fixes

- [PR #621](https://github.com/zscaler/terraform-provider-zia/pull/621) - Destroying a resource no longer fails with `404 RESOURCE_NOT_FOUND` for an object that was deleted. When several objects were deleted at the same time, especially with configuration activation enabled, ZIA could delete an object but report a conflict; the provider tried the deletion again, which failed because the object no longer existed, and the destroy stopped. Such a deletion is now reported as successful. A delete of an object that never existed is still reported as an error. Applies to all resources. Fixes [issue #619](https://github.com/zscaler/terraform-provider-zia/issues/619).

## v4.8.17 — October 30, 2026

### Bug Fixes

- [PR #620](https://github.com/zscaler/terraform-provider-zia/pull/620) - `zia_url_categories`: adding or removing some of the `urls` no longer removes other entries of the category. Removing one URL from a category that also had `db_categorized_urls` or `ip_ranges` removed those entries as well, so the category in ZIA no longer matched the configuration and the next plan reported drift. Updates that change `urls` together with `db_categorized_urls` or `ip_ranges`, and updates of categories that use `keywords_retaining_parent_category`, `ip_ranges_retaining_parent_category`, `regex_patterns` or `regex_patterns_retaining_parent_category`, now update the category as a whole. Fixes [issue #615](https://github.com/zscaler/terraform-provider-zia/issues/615).

## v4.8.16 — October 29, 2026

### Bug Fixes

- [PR #618](https://github.com/zscaler/terraform-provider-zia/pull/618) - `zia_firewall_filtering_network_service`: the data source no longer fails with `INVALID_INPUT_ARGUMENT` `Invalid Page Size` when looking up a network service by `name`, `protocol` or `locale` on clouds that reject a page size for network services. The lookup now retrieves all network services in a single request. Importing a `zia_firewall_filtering_network_service` resource by name is fixed the same way. Fixes [issue #617](https://github.com/zscaler/terraform-provider-zia/issues/617).
- [PR #618](https://github.com/zscaler/terraform-provider-zia/pull/618) - `zia_url_categories`: removing every entry from `urls` no longer fails with `INVALID_INPUT_ARGUMENT` `At least 1 URL or keyword or IP range should be entered` when the category has other entries, such as `db_categorized_urls`. Replacing all `urls` with different ones failed the same way and is also fixed. In both cases the category is now updated as a whole, as in the ZIA Admin Portal. Removing the `urls` argument from the configuration was not detected as a change, so the URLs remained in ZIA without any reported drift. It is now planned as removing every URL. Adding, removing or reordering some of the `urls` is unchanged.

## v4.8.15 — October 26, 2026

### Bug Fixes

- Rule resources: the state written when a rule is created or updated now records the configured `order` and `rank`. Previously, during large deployments, rules were recorded at the interim position they held while the ordering of the remaining rules was still in progress, so the state file disagreed with both the configuration and the service even though `terraform plan` reported no changes (the plan compared against a refreshed view that was never written back). A plan now reports an `order` difference only when the rule order in the service actually differs from the configuration. Newly created `zia_traffic_capture_rules` are now ordered together with other traffic capture rules instead of with firewall filtering rules.

## v4.8.14 — October 21, 2026

### Bug Fixes

- [PR #614](https://github.com/zscaler/terraform-provider-zia/pull/614) - Rule resources: deleting a rule and renumbering the remaining rules in the same apply no longer fails with `INVALID_INPUT_ARGUMENT` `Rule is not allowed at order N`, so deleting the rule with `-target` first is no longer needed. Rules whose only change is `order` are no longer rewritten, and a write rejected because the rule list changed during the apply, including rules deleted outside Terraform, is retried. Applies to `zia_bandwidth_control_rule`, `zia_casb_dlp_rules`, `zia_casb_malware_rules`, `zia_cloud_app_control_rule`, `zia_dlp_web_rules`, `zia_endpoint_dlp_rules`, `zia_endpoint_dlp_sub_rules`, `zia_file_type_control_rules`, `zia_firewall_dns_rule`, `zia_firewall_filtering_rule`, `zia_firewall_ips_rule`, `zia_forwarding_control_rule`, `zia_nat_control_rules`, `zia_outbound_email_dlp`, `zia_sandbox_rules`, `zia_ssl_inspection_rules`, `zia_traffic_capture_rules` and `zia_url_filtering_rules`.

### Documentation

- [PR #614](https://github.com/zscaler/terraform-provider-zia/pull/614) - Updated the rule resource pages, the "Deleting a rule" section of the [Best Practices](https://registry.terraform.io/providers/zscaler/zia/latest/docs/guides/best-practices) guide and the troubleshooting guide: a rule can be deleted and the remaining rules renumbered in one apply.

## v4.8.13 — October 15, 2026

### Bug Fixes

- [PR #613](https://github.com/zscaler/terraform-provider-zia/pull/613) - Fixed deleting objects that are first detached from the rules that reference them (for example `zia_url_categories`, which is detached from URL filtering, SSL inspection, Sandbox, File Type Control, Bandwidth Classes, Firewall DNS, Firewall IPS, FTP control and DLP web rules) failing on tenants without a subscription to one of those rule types. When reading a rule type returns `403` (missing subscription such as `NOT_SUBSCRIBED`, or no access for the admin role), that rule type is now skipped, since nothing in it can reference the object. Other errors still fail the delete.
- [PR #613](https://github.com/zscaler/terraform-provider-zia/pull/613) - `zia_http_header_profile`: `user_agent` in `http_header_profile_criteria` accepted only the predefined browser values (`OPERA`, `FIREFOX`, ...), so a custom user agent string could not be set. It now accepts any string, for use with `user_agent_bitmap = "OTHER"`.

### Documentation

- [PR #613](https://github.com/zscaler/terraform-provider-zia/pull/613) - `zia_http_header_profile`: Added the missing arguments and attributes to the data source documentation, clarified that `user_agent` is the custom user agent string used with `user_agent_bitmap = "OTHER"`, and added a custom user agent example to the resource documentation.

## v4.8.12 — October 8, 2026

### Bug Fixes

- [PR #611](https://github.com/zscaler/terraform-provider-zia/pull/611) - `zia_dlp_web_rules`, `zia_endpoint_dlp_rules`, `zia_endpoint_dlp_sub_rules`, `zia_outbound_email_dlp`: Updates rejected by the API (for example `500 UNEXPECTED_ERROR` for an invalid `cloud_applications` value) now fail immediately with the API error. Previously every error was retried every 5 seconds until the update timeout, so an apply could run for 20 minutes or more and end with `context deadline exceeded` instead of the actual error. Updates now retry the same errors as creates.

## v4.8.11 — October 8, 2026

### Bug Fixes

- [PR #610](https://github.com/zscaler/terraform-provider-zia/pull/610) - `zia_dlp_web_rules`: Fixed `file_type_categories` drift on rules configured with `file_types`. The API returns the file type category derived from the configured file types, which the provider previously planned to remove on every run. `file_type_categories` is now computed when not configured, only the attribute set in the configuration is sent to the API, and setting both `file_types` and `file_type_categories` is rejected at plan time.
- [PR #610](https://github.com/zscaler/terraform-provider-zia/pull/610) - `zia_dlp_web_rules`: Fixed applies never finishing when the API stores a different rank for DLP rules than the one configured (observed with Admin Ranking disabled: rank `7` configured, rank `0` stored). Rule placement now uses the rank stored by the API, so DLP rules reach their declared order.
- [PR #610](https://github.com/zscaler/terraform-provider-zia/pull/610) - `zia_firewall_dns_rule`: Fixed rules with a redirect IP (for example `action = "REDIR_REQ"`) failing to be placed in their declared order with `Redirect IP address must be provided.`, and showing `redirect_ip` drift on every plan. After a rule has been updated, the API stops returning its redirect IP while still requiring it on updates; the provider now uses the configured `redirect_ip` in both cases.
- [PR #610](https://github.com/zscaler/terraform-provider-zia/pull/610) - `zia_url_filtering_rules`: `url_categories` is now required and must contain at least one value (use `["ANY"]` for all categories). The API rejects URL filtering rules without URL categories, so the error is now reported at plan time instead of during apply.
- [PR #610](https://github.com/zscaler/terraform-provider-zia/pull/610) - Fixed runs failing with `403 Resource Access Blocked` once the ZIA API session ends part-way through a long apply (API Session Timeout, 5 to 20 minutes). The provider now obtains a new session and retries the request automatically. Other `403` errors, such as missing permissions, still fail immediately.
- [PR #610](https://github.com/zscaler/terraform-provider-zia/pull/610) - Fixed a provider crash when updating rule-based resources (`zia_firewall_filtering_rule`, `zia_firewall_dns_rule`, `zia_firewall_ips_rule`, `zia_url_filtering_rules`, `zia_ssl_inspection_rules`, `zia_file_type_control_rules`, `zia_sandbox_rules`, `zia_forwarding_control_rule`, `zia_traffic_capture_rules`, `zia_cloud_app_control_rule`) if the list of existing rules could not be retrieved. The API error is now reported instead.

### Documentation

- [PR #610](https://github.com/zscaler/terraform-provider-zia/pull/610) - Added an "API Errors During Plan or Apply" section to the troubleshooting guide covering `403 Resource Access Blocked` (API client role or an ended API session), intermittent `401` errors with an empty code and message, activation hangs caused by `ZIA_ACTIVATION`, requests that stall until the operation timeout, and `Rule is not allowed at order N` after deleting a rule.
- [PR #610](https://github.com/zscaler/terraform-provider-zia/pull/610) - Added a recommendation to the provider documentation and the `zia_advanced_settings` resource to set the ZIA API Session Timeout to its maximum of 20 minutes before using the provider, since ZIA activates pending changes whenever an API session ends.

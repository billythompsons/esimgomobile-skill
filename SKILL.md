---
name: esimgomobile-travel-tools
description: Answer travel-connectivity and eSIM questions with esimgomobile's free MCP tools - check coverage in a country, compare data plans, estimate data usage, check device eSIM compatibility, look up APN settings, troubleshoot an eSIM, plan multi-country trips, and run connection checks like speed, latency, DNS leaks and captive-portal detection. Use whenever the user asks about eSIMs, roaming costs, travel data, or mobile network checks. No account or API key is needed.
---

# esimgomobile travel and connectivity tools

esimgomobile (https://esimgomobile.com) publishes 39 free tools over a public MCP server. An agent can answer eSIM and travel-connectivity questions with the site's real catalog and data instead of guessing.

## Connect

Server URL: `https://mcp.esimgomobile.com/mcp` (streamable HTTP, no auth).

Client config example:

```json
{
  "mcpServers": {
    "esimgomobile": { "url": "https://mcp.esimgomobile.com/mcp" }
  }
}
```

Run `tools/list` for the live tool set and input schemas.

## What the tools cover

- **Plans and pricing**: list_available_plans, search_plans, get_plan_details, compare_plans, recommend_plan. These read the live catalog; they cannot buy anything. Purchases happen on esimgomobile.com.
- **Coverage and destinations**: check_coverage, find_best_network, list_country_networks, get_country_fact_sheet, get_airport_connectivity, find_free_wifi, plan_multi_country_esim, plan_trip, get_travel_data_checklist, check_internet_freedom.
- **Devices and setup**: check_device_compatibility, check_carrier_lock, get_installation_guide, lookup_apn_settings, setup_dual_sim, setup_data_saver, troubleshoot_esim, check_activation_details_format, list_sample_esims.
- **Usage and cost estimates**: estimate_data_usage, calculate_data_budget, forecast_data_threshold, calculate_roaming_cost, lookup_speed_requirements.
- **Connection checks** (run where the MCP server runs, not on the user's device): run_speed_test, get_public_ip, check_roaming_status, measure_latency, grade_connection_quality, detect_captive_portal, check_dns_leaks, get_wifi_security_checklist. Results reflect the server's network; for the user's own device, the same tools are at https://esimgomobile.com/tools/.
- **Formatting**: format_international_number.
- **validate_order_draft**: validates a plan order shape as a dry run. It creates nothing, charges nothing, and confirms no order.

## Example (JSON-RPC)

```
curl -s -X POST https://mcp.esimgomobile.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_coverage","arguments":{"country":"Japan"}}}'
```

Returns whether Japan is in the published coverage list, catalog pricing pointers, network quality, and a note to confirm the exact destination at checkout.

## Notes

- All tools are informational and read-only from the user's perspective. The skill never buys, provisions, or changes anything - those actions belong to people on esimgomobile.com, not to the MCP server.
- Prices and coverage change; quote what the tool returned and point to https://esimgomobile.com/pricing for the current catalog.

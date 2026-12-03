# Defender for Cloud Estate workbook

[DefenderForCloudEstate.workbook](./DefenderForCloudEstate.workbook) brings posture, alert investigation, coverage, attack paths, remediation, findings, regulatory compliance, and cost estimation into one read-only workbook. The standalone source workbooks remain available. Native Azure Workbook controls inherit the portal theme, with a small original Ninja Cat-inspired shield and optional field-guide tips. Provider accents identify platforms, not security health.

Select subscriptions once at the top. Separate counts show accessible subscriptions in the current directory and selected subscriptions; **Reset scope** restores all accessible subscriptions. These scopes respect the signed-in account's access and do not enumerate other directories. Local searches and selections remain local to each task; resetting subscription scope does not reset local filters or cost assumptions.

| Workspace | Task tabs |
|---|---|
| **SOC & posture** | Security posture, Alerts, Attack paths, Findings, Remediation |
| **Coverage & compliance** | Connected estate, Provider plans, CSPM settings, DevOps evidence, Regulatory compliance |
| **Cost & labs** | Estimate summary, Cloud breakdown, Serverless, API planning lab, Pricing & assumptions |

Attack paths has **Hunt**, **Resources & alerts**, and **Graph** views that preserve the selected path. Remediation separates affected-resource investigation from governance matching. Provider coverage adds a workload selector to avoid rendering every Azure, AWS, and GCP detail table at once. Regulatory compliance retains its overview, workloads, controls, configuration, and opt-in history views. Larger source dashboards and cost estimation are explicitly loaded on demand.

**Additional information** is on by default and controls optional walkthroughs across all workspaces, including compliance setup tips and cost guidance. Headings, safety and pricing caveats, selection prompts, and no-data messages remain visible when optional information is off.

Secure Score is shown at its reported scope, not calculated for a connector. Plan settings and connector offerings are reported configuration, not proof of protection or scanning success. Recommendation and finding charts count records, not distinct resources. Missing data can reflect scope, access, unsupported fields, or reporting delays; it does not establish a healthy or disabled state.

For attack paths, select risk, type, and instance cards to investigate; use the instance search to narrow large result sets. The entity table links to a resource only when its Azure resource ID is reported. Search and select a path entity in the picker to see active alerts matched by exact resource ID, not name; that alert list is limited to 250 and local grid search filters only returned rows. The separate **Alerts** task supports server-side name/ID search, status and severity filters, and selected-alert evidence. Findings and other inventories also contain bounded lists and display scope and limit guidance in their respective sections. The workbook never makes assignments or changes Defender settings.

**Connected estate** includes Azure subscription rows and reported AWS, GCP, GitHub, Azure DevOps, GitLab, JFrog, Docker Hub, and other connector rows. A selectable provider chart filters the searchable 250-row inventory. Connector counts are not counts of every external account or repository. Scope links open exact reported Azure resource IDs; raw offerings remain inspectable. Secure Score stays at its reported scope rather than being fabricated per connector.

## Cost estimation and labs

The cost integration uses the subscription-scoped engine from [microsoft/Application-Insights-Workbooks#3255](https://github.com/microsoft/Application-Insights-Workbooks/pull/3255), with namespaced `Cost_` parameters. Its tenant-wide fallback is intentionally excluded so cost inventory cannot bypass the shared subscription selector. Select smaller subscription batches if Resource Graph limits prevent a full-estate estimate.

Plan, server plan, serverless, API, and discount inputs model a scenario; they are not an enabled-plan inventory. Known serverless amounts remain included in the CSPM and overall known subtotal and must not be added again. Unknown inputs remain explicitly unpriced. The API lab includes observed APIM requests and an entered-usage comparison; **Apply plan to overall estimate** changes workbook calculations only.

Prices are a pinned commercial-cloud USD retail snapshot, not automatically refreshed rates, actual billing, or a quote. The verification date, source links, hourly conversion, and exclusions are visible in the workbook. Review **Pricing & assumptions** before making financial decisions. Sovereign-cloud rates, negotiated rates (unless explicitly modeled), trials, overages, and excluded products can materially change actual charges.

Azure inventory aggregation replaces repeated resource self-joins from the source with a per-subscription aggregation, retaining the pricing and serverless expressions. AKS vCPU estimation infers cores from VM-size names and reported pool counts. Unrecognized or missing pool quantities are reported as **Unpriced AKS pools** in the summary and Azure breakdown; the known subtotal remains partial.

## Source snapshots

- Defender CSPM: [microsoft/Application-Insights-Workbooks#3258](https://github.com/microsoft/Application-Insights-Workbooks/pull/3258), baseline checkpoint `e73df3eed7c7d72d0d7077eb0b3ee1c941a8f38b` with subsequent investigation, findings, governance, and DevOps changes integrated through `7940bc2ab632220705d8d3813c19e3c6c04ecaf0`. The standalone PR remains separate.
- Coverage: [microsoft/Application-Insights-Workbooks#3254](https://github.com/microsoft/Application-Insights-Workbooks/pull/3254), revision `537b31dfbb87bc1a0fe9d76765921f1e7524b5d6`.
- Regulatory compliance: [Azure/Microsoft-Defender-for-Cloud#1069](https://github.com/Azure/Microsoft-Defender-for-Cloud/pull/1069), revision `0918273dafc17f79709678884adadde2016a8667`.
- Cost estimation: [microsoft/Application-Insights-Workbooks#3255](https://github.com/microsoft/Application-Insights-Workbooks/pull/3255), revision `e9c214ac395b3aa8c599f086201426974a461cbf`, subscription-scoped mode only.

The source repositories use the MIT license; the copyright and permission notice is in the repository [LICENSE](../../LICENSE). Source workbooks are snapshots, so later changes to their separate PRs are not automatically incorporated.

## Validation

This workbook is also proposed in [microsoft/Application-Insights-Workbooks#3270](https://github.com/microsoft/Application-Insights-Workbooks/pull/3270). Its focused tests can be run from that PR's repository checkout:

```shell
npm test -- test/defenderCloudEstate.test.js test/jsonValidationTest.js --grep "Defender for Cloud Estate|Validating Workbooks" --timeout 30000
```

Follow the [workbook import instructions](../README.md#how-to-create-a-workbook-file) and use Advanced Editor in a new unsaved workbook, preserving existing work. Test subscription changes and reset across all three workspaces, both subscription counts, on-demand loading, information toggles, risk and entity selection, alert search and evidence, resource/alert links, provider chart selection and search, coverage workloads, and compliance scope, controls, and history. For costs, compare summary and breakdown, change plan and discount inputs, check serverless unknowns, and apply an API lab choice without changing Azure configuration. Schema and Kusto parsing do not prove Azure execution, rendering, numeric accuracy, or responsiveness. Access, available data, and supported capabilities vary by tenant. Do not publish tenant findings or resource identifiers in screenshots.

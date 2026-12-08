# Deploy and tune in Microsoft Sentinel

## Scheduled rule configuration

Start with a custom scheduled analytics rule in a workspace that receives Microsoft Entra non-interactive user sign-ins and retains enough of them to establish the baseline. Confirm table plan and query compatibility for scheduled analytics, and inspect tenant coverage for ASN, country, session ID, token identifier, device data and Entra risk fields. The queries expect the successful result code to be the string `"0"` in the workspace table. [Sentinel data connectors](https://learn.microsoft.com/en-us/azure/sentinel/data-connectors-reference) · [Table schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadnoninteractiveusersigninlogs).

| Setting | Recommended starting value |
| --- | --- |
| Query | [Refresh token theft detection](../detections/refresh-token-theft.kql) |
| Run query every | 30 minutes |
| Look up data from the last | 14 days total, including the most recent 30 minutes |
| Baseline eligibility | Seven distinct UTC days of earlier eligible history |
| Alert threshold | Greater than 0 results |
| Severity | Medium |
| Event grouping | Trigger an alert for each event, meaning each session result |
| Account mapping | `AadUserId` → `UserId`, `AadTenantId` → `AADTenantId` |
| IP mapping | `Address` → `IPAddress` on the latest qualifying row |
| Useful custom details | `DetectionReasons`, `SuspiciousIPs`, `SuspiciousEvents`, `BaselineDays` and the relevant network counts |
| Dependencies | No required watchlist or hardcoded network or application exclusions |

Verify these settings in the custom rule wizard before enabling. Sentinel runs scheduled rules after a built-in delay and caps alerts per scheduled run. If the rule returns more than 150 results, the documented per-event mode can summarize excess workload rather than giving each session its own alert. Alert grouping and incident grouping are separate controls. `SuspiciousIPs` retains the set of observed qualifying addresses for triage while the IP entity represents one row. [Create scheduled analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/detect-threats-custom) · [Scheduled rules and event grouping](https://learn.microsoft.com/en-us/azure/sentinel/scheduled-rules-overview) · [Entity identifiers](https://learn.microsoft.com/en-us/azure/sentinel/entities-reference).

## Validate and roll back

1. Run the candidate in Logs with the recommended time range and a short, approved test cohort. Check data volume and enrichment coverage. Confirm the query completes without partial failures and that `TimeGenerated` represents the latest qualifying record.
2. Pin historical evaluation times during backtests. Compare the original and revised outputs across identical 30-minute observation windows. Retain baseline context for each window and annotate the different account and session units when counting. Compare the UTC boundary behaviour and field-level baseline coverage.
3. Use the analytics rule simulation or a controlled monitoring period in an approved workspace. Review candidate grouping, entity mappings, time-to-investigate and adjudicated outcomes. Measure ingestion latency and workspace query performance. The platform's built-in delay does not guarantee coverage for late data beyond the internal 30-minute lookback. [Ingestion delay guidance](https://learn.microsoft.com/en-us/azure/sentinel/ingestion-delay).
4. Pilot the rule with an agreed owner, test procedure and review period. If results or performance are outside expectations, disable the scheduled rule in **Analytics**, preserve the query and revert to the prior approved configuration if one exists. Keep the [original IP-count threshold](../detections/original-detection.kql) available as a complementary low-severity hunting lead.

Use the [72-hour hunt](../hunting/extended-hunting.kql) from Logs on the required authorized range, subject to retention and query constraints. Its 30-day total range exceeds the supported maximum lookback for a scheduled rule. Scope heavier comparisons to repeatable cohorts or windows. [Local validation results](validation-results.md).

## Choose thresholds for the environment

| Environment | Suggested starting approach |
| --- | --- |
| Small organization with predictable network usage | Session correlation and ASN or country diversity may be sufficient to start. Sample the resulting queue. |
| Geographically restricted organization | Give more weight to uncommon countries or changes in allowed network paths. Check remote access and VPN egress beforehand. |
| Remote-first organization | Prioritize session correlation and per-user history. Expect travel, carriers and parallel device sessions. |
| Multinational enterprise | Combine network diversity, session boundaries, user baselines and same-record corroboration. |
| High-security or privileged accounts | Test more sensitive thresholds and an independent risk-driven path. Confirm who will triage it. |
| Threat hunting | Use a longer window or test fewer required corroborators. Investigate over narrower cohorts when needed. |

Tune the recent window and total lookback together so enough prior history remains. Adjust the minimum baseline days for the workforce's activity cadence. Review the two ASN and country thresholds independently and decide whether to require fewer or stronger corroborators. Relaxing a gate can improve sensitivity and increase review workload. Stronger corroboration can improve specificity and miss quieter activity. Validate each variant against local telemetry, the threat model and investigation capacity before promoting it.

Known-network replay can fail the novelty gate. Missing keys, source-IP semantics, immature or contaminated history, and absent device enrichment can also suppress a lead. A session reusing familiar applications, resources and devices may provide no corroborator. Complement the rule with independent Entra risk detections, interactive sign-in analysis, device and Conditional Access context, and workload or resource audit signals that can surface unauthorized activity without a new sign-in. [Microsoft Entra risk detections](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-risks).

## MITRE ATT&CK mapping

| Technique | Relationship to the hypothesis |
| --- | --- |
| [T1550.001 — Application Access Token](https://attack.mitre.org/techniques/T1550/001/) | Primary behavioural mapping for suspected use of stolen application authentication material. This rule observes anomalous identity activity that may follow replay. |
| [T1528 — Steal Application Access Token](https://attack.mitre.org/techniques/T1528/) | Upstream credential-access context. MITRE includes theft of refresh tokens. The sign-in pattern cannot establish the acquisition event. |

Browser-cookie theft and reuse are tracked separately by ATT&CK. Apply those mappings when corroborating browser or workload evidence supports them. [T1539](https://attack.mitre.org/techniques/T1539/) · [T1550.004](https://attack.mitre.org/techniques/T1550/004/).

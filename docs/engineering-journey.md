# Engineering journey

## Start with a useful question

The [original query](../detections/original-detection.kql) asks which accounts generated a burst of successful background authentication across several IPs. That can be a useful lead when egress is predictable. In a distributed workforce, investigate a second question first. Did the observations come from the same authentication session?

| What stands out in the original output | What an analyst checks | Change to the detection |
| --- | --- | --- |
| Many addresses in a short period | Are they rotating addresses in the same provider or egress network? | Count distinct ASNs and countries. Keep addresses for investigation. |
| One busy user | Are a laptop and a phone participating in different sessions? | Correlate by tenant, user and session. |
| A country or ASN change | Is this a familiar provider, travel destination or VPN route for this user? | Compare each candidate signal with a per-user baseline. |
| A truly unfamiliar network | Did the same sign-in also introduce other identity or access context? | Require a new application, resource, device or qualifying risk. |

ASN identifies the network that announces routing information. A carrier can rotate a user's public IP while the ASN remains stable, and a shared cloud ASN can serve many unrelated users. Country provides another observation when an ASN spans borders. Country is geolocation context and can reflect egress or provider metadata. Evaluate the two diversity paths independently. [Microsoft table schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadnoninteractiveusersigninlogs) · [Non-interactive sign-in limitations](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-noninteractive-sign-ins).

## Make the correlation explicit

`SessionId` is the preferred join key. When the field is missing, `UniqueTokenIdentifier` correlates only records carrying the same token identifier. A `SID:` prefix and a `UTI:` prefix prevent the two kinds of identifiers from joining together. A session where one row has only a token identifier and another has a session identifier can be split by this policy. The tenant and user boundaries prevent unrelated records with matching key strings from combining. Correlation organizes observations, and an analyst still needs to assess whether the session was used legitimately.

The baseline uses eligible successful records before the recent window, even if those earlier records have no session identifier. It needs seven distinct UTC calendar days, which may be nonconsecutive. The query normalizes case for country and device values and removes blank values and placeholder ASN `0` from sets. When a baseline contains no previous observations for a particular field, that field supplies no novelty signal. `AppId` identifies the client, while `ResourceIdentity` identifies what it accessed. Display names are used for triage context.

The recent rows are tested individually after the session and user joins. A risk indicator on a different row cannot corroborate the novel network. Entra Boolean risk, medium or high risk levels, and `atRisk` or `confirmedCompromised` state are alternative risk indicators. A qualifying row can also surface novel facts from both network fields in `DetectionReasons`, even if only one network path established diversity. Set fields summarize the session, while the newest qualifying row provides the representative IP and displayed device or application. [Entra activity details](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details).

## Investigate before classifying

Consider a synthetic shared-egress transition. A session appears first on its usual network and later on a new ASN while accessing a new resource. The later record qualifies. In a desk-check, the analyst finds continuity in the session and device, managed and compliant device context, successful Conditional Access, and evidence that other authorized users had used the same egress. Together, those observations support a likely legitimate transition. Shared infrastructure and healthy device context are pieces of evidence. Preserve the distinction between likely legitimate and confirmed benign, and leave other candidates open when evidence is inconclusive.

This is why the query avoids fixed IP allowlists, blanket ASN exceptions, Microsoft application exclusions and watchlist dependencies. An approved provider can carry risky activity and an unfamiliar one can be legitimate. Routing, geography and resource novelty are reasons to investigate in context.

## Work within query memory limits

High-volume authentication logs grow both the historical per-user sets and the recent session cache. A broad comparison can encounter `E_LOW_MEMORY_CONDITION`. A query that ends with a memory error or returns partial results cannot support a valid candidate comparison. Start with a fixed evaluation time and a small cohort or a few 30-minute windows. For each batch, retain the full historical context preceding that window, verify that the query completed, and document which windows contributed to the reported counts. If needed, compare query diagnostics and resource usage before changing the detection. `materialize()` caches the projected recent rows reused by the query and has its own resource limits. [Kusto query limits](https://learn.microsoft.com/en-us/kusto/concepts/query-limits) · [Materialize reference](https://learn.microsoft.com/en-us/kusto/query/materialize-function?view=microsoft-fabric).

The repository records local synthetic comparison results. A full 30-day enterprise comparison remains unverified. The [extended hunt](../hunting/extended-hunting.kql) is a starting point for scoped analysis under the workspace's runtime and retention limits.

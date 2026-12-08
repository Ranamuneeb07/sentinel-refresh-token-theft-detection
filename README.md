# Beyond IP Counts: Engineering an Environment-Aware Refresh Token Theft Detection in Microsoft Sentinel

A busy account can produce more than twenty background sign-in records in half an hour. If those records span a home router, a mobile carrier and a corporate VPN, a rule that counts IP addresses sees an abrupt network change. An analyst needs to know whether any *one session* changed networks, whether that network was unusual for the user, and what else changed on the same sign-in.

This case study builds that distinction into a Microsoft Sentinel detection. It uses independently authored KQL, a representative enterprise scenario and synthetic validation. [Engineering notes](docs/engineering-journey.md) · [Validation results](docs/validation-results.md) · [Deployment and tuning](docs/deployment-and-tuning.md).

## Understanding the threat

An **access token** lets an application call a protected resource, such as a mailbox API, for a limited time. A **refresh token** lets an eligible client request fresh access tokens as the user continues working. **Token theft** is the unauthorized acquisition of one of those credentials. **Replay** is its subsequent unauthorized use. **Session hijacking** is the resulting use of an existing authenticated session as someone else.

An identity provider can accept a request made with valid authentication material while the person making the request is unauthorized. MFA claims may carry forward from earlier authentication, so a successful result or an already satisfied MFA requirement provides context and still needs corroboration. Entra non-interactive logs capture background activity performed on behalf of a user, including token refresh. The table also contains other background sign-ins, and for some confidential clients the logged IP reflects the original token issuance rather than the current refresh request. [Microsoft refresh tokens](https://learn.microsoft.com/en-us/entra/identity-platform/refresh-tokens) · [Non-interactive sign-ins](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-noninteractive-sign-ins) · [Sign-in activity details](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details).

## Understanding the environment

In a geographically distributed workforce, home, office and mobile access can span countries and providers. Corporate VPNs and shared cloud egress can shift the observed network. Dynamic IPv4 and IPv6 addresses, parallel laptop and phone sessions, and Microsoft 365 background activity all increase the number of sign-in records. A threshold calibrated to a workforce with stable office egress will often produce a different investigation workload in this setting.

## Identifying the problem and investigating it

The [original threshold](detections/original-detection.kql) looks for at least **three unique IP addresses and twenty successful non-interactive records** for a user in 30 minutes. In an environment with consistent access patterns, that combination is a reasonable lead. Reviewing representative patterns explains where the threshold loses specificity. Several addresses can belong to one provider, one user can have different sessions, and a familiar VPN exit is treated the same way as an unfamiliar network.

The investigation starts with the user timeline and then splits it by session. Compare source ASN and country with the user's history. Check application, resource, device and risk on the row where the new network appears. For a shared egress candidate, investigate device compliance, Conditional Access, earlier activity in the session and approved, scoped evidence of wider organizational use. The [engineering journey](docs/engineering-journey.md) walks through a synthetic example.

## Engineering decisions

```mermaid
flowchart TD
    A[Successful Entra non-interactive records] --> B[Split recent records and earlier history]
    B --> C[Group recent records by tenant, user and session]
    B --> D[Build a per-user baseline from seven or more UTC days]
    C --> E{At least two ASNs or two countries?}
    E -->|Yes| F[Check each record for novelty on the matching path]
    D --> F
    F --> G{New app, resource, device or identity risk on that record?}
    G -->|Yes| H[Return one candidate per qualifying session]
```

| Requirement | KQL implementation | Why it exists |
| --- | --- | --- |
| Use a recent window and earlier history | `recentPeriod`, `totalPeriod`, `recentFrom` | Keep the last 30 minutes outside the baseline and read at most 14 days in total. |
| Correlate one session | `AADTenantId`, `UserId`, `SessionKey` | Use `SID:` plus `SessionId`, or `UTI:` plus `UniqueTokenIdentifier` when the session ID is absent. A token identifier is a narrower fallback. |
| Find meaningful network diversity | `diverseSessions` and `UniqueASNs` / `UniqueCountries` | An ASN identifies a routing network. Several IPs may share an ASN. Require at least two ASNs or two countries within one session. |
| Establish the user's prior behaviour | `priorBehaviour`, `BaselineDays`, `Known*` | Compare with at least seven distinct historical UTC days and use previous observations of network, apps, resources and devices. |
| Require an unfamiliar value on the qualifying path | `NewASN` with ASN diversity or `NewCountry` with country diversity | Give familiar providers, travel patterns and VPN exits context. Missing observations do not create novelty. |
| Corroborate the same record | `NewApp`, `NewResource`, `DeviceIsNew`, `RiskDetected` | Require one additional change or Entra risk indicator on the same record, rather than borrowing it from another record. |
| Return one analyst lead per session | Final `summarize` and `arg_max` | Keep counts and reasons across qualifying rows and use the newest qualifying record for the representative IP and account details. |

The [revised candidate](detections/refresh-token-theft.kql) uses behaviour in context. It has no hardcoded IP, ASN or application exclusions and requires no watchlists. The [extended hunt](hunting/extended-hunting.kql) changes the two time settings to 72 hours and 30 days.

| Dimension | Original threshold | Revised candidate |
| --- | --- | --- |
| Aggregation | User principal name | Tenant, user and session key |
| Network pattern | At least three IPs | At least two ASNs or countries, with a new value on that path |
| Volume | At least twenty records | Enough records to establish session diversity |
| Prior context | None | A per-user baseline covering at least seven active days |
| Corroboration | None | New app, resource, device, or Entra risk on the qualifying record |
| Intended use | Broad, low-severity hunting lead | Medium-severity scheduled candidate for this environment |

## Validation and results

Three 30-minute evaluation windows on separate synthetic days returned **6 original candidates**, **3 with only the revised ASN path**, and **4 with both revised network paths**. The outputs measure different units, so the counts describe investigation workload in these fixtures. The country path added a same-ASN case with a previously unseen country and resource. The fixtures also show why a lead may remain legitimate after it meets every rule condition.

All three KQL files passed local parsing and schema binding. A separate synthetic policy check exercised 19 scenarios and a longer-window comparison. It returned zero candidates in one 30-minute scenario and one candidate when the same synthetic records were evaluated over 72 hours. Attack simulation, a full 30-day historical comparison and deployment are pending. These tests establish candidate behaviour under the selected fixtures. Confirmed false-positive reduction and detection sensitivity require adjudicated data. [Observed synthetic results](docs/validation-results.md).

## Adaptability

Start with the network and session characteristics of your own users. A small, stable organization might start with session correlation and network diversity alone. A multinational enterprise may benefit from user history and corroboration. Privileged identities may need an additional risk-driven path, and hunters may prefer a wider window. Known-network replay, missing session fields and familiar app use remain coverage limits. The [tuning guide](docs/deployment-and-tuning.md) includes environment-specific choices, Sentinel settings, ATT&CK mappings and rollback.

## Key Lessons from Detection Engineering

- Understand how users, devices and applications authenticate before setting thresholds.
- Use meaningful observation boundaries and context to interpret event counts.
- Compare candidate populations and investigate examples before attributing improvements to a rule change.
- Treat sensitivity, specificity and analyst workload as related decisions.
- Tune for each environment and prefer logic an analyst can explain, test and maintain.

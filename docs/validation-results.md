# Validation results

This case study uses synthetic sign-in patterns. Local syntax and schema binding used Microsoft's Kusto Language service 12.4.1 and a local schema derived from the documented `AADNonInteractiveUserSignInLogs` columns. All three files returned **zero diagnostics**. Independent Node.js 24 checks evaluated the same gating rules over generated records, including 19 named pattern checks and two comparison checks. They exercised the detection methodology outside the Kusto runtime. [Table reference](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadnoninteractiveusersigninlogs) · [Microsoft Kusto Language package](https://www.nuget.org/packages/Microsoft.Azure.Kusto.Language/12.4.1).

## Initial comparison

The synthetic harness selected one 30-minute window on each of three consecutive synthetic days. Each fixture got a dedicated synthetic user and earlier history unless its scenario intentionally tested sparse history. The original measures account results per window. The revised variants measure session results per window. The ASN-only variant applies the same baseline and corroboration gates while using just the ASN path.

| Comparison | Synthetic candidates observed |
| --- | ---: |
| Original IP-count threshold | 6 |
| Revised with ASN path only | 3 |
| Revised with ASN and country paths | 4 |

The four revised fixtures represented a new ASN with a new application, a new country with a new resource, an exact token-ID fallback with new ASN and risk, and a new ASN with two corroborated records in one session. The last produced one session result and retained the most recent qualifying row. The six original threshold matches represented heavy background traffic, including IP rotation, two independent device sessions, familiar egress, network novelty alone, short history and missing session identifiers.

## Expected and observed outcomes

| Synthetic case | Expected | Observed |
| --- | --- | --- |
| Three rotating IPs, one ASN and country | Original only | Original candidate; revised excluded |
| Laptop and mobile sessions with different networks | Original may combine them | Original candidate; revised kept sessions separate |
| Familiar VPN and travel egress | Baseline recognizes known networks | Original candidate; no revised candidate |
| Novel network with familiar app, resource and device | Corroboration required | No revised candidate |
| New ASN and app, or new country and resource, on the same row | Qualify after adequate history | One revised result in each fixture |
| No `SessionId`, identical token identifier, novel ASN and risk | Use exact fallback correlation | One revised result |
| Novel network row and a different risky row | Keep same-record requirement | No revised candidate |
| Six successful days, or an empty history for the only corroborating field | Require seven days and a field baseline | No revised candidate in either fixture |
| Matching raw key across tenants or key types | Keep tenant and identifiers separate | No join across tenants or key types |
| Reuse of a known ASN and country despite risk | Independent risk rule may cover it | No revised candidate |
| Two corroborated rows in one session | Count both and select the latest | One session row, two qualifying records, latest as representative |
| Placeholder ASN, failed sign-in, absent keys or a novelty-path mismatch | Avoid manufacturing diversity or corroboration | No revised candidate in each applicable fixture |

In a separate synthetic comparison, the scheduled 30-minute window returned **0** and the 72-hour window returned **1**. The older and newer events fell roughly 26 and 8 hours before evaluation, under the same session. The later sign-in had a new ASN and resource. It met the criteria without a reported risk indicator. The 30-day hunt period includes the full 72-hour detection window, leaving the earlier portion available to build the baseline.

## What the results support

The fixtures confirm the intended candidate-selection differences. The country path restores a same-ASN lead, while session boundary and historical context avoid several broad volume leads. A reduced candidate count alone cannot establish a lower false-positive rate. Comparing confirmed outcomes requires adjudicated labels, a common unit of analysis and independently collected coverage evidence. The [investigation example](engineering-journey.md#investigate-before-classifying) describes how a qualifying lead can still represent likely legitimate activity.

Live Sentinel execution, workspace runtime characteristics, attack simulation and the full 30-day enterprise comparison remain unverified. Before enablement, use the [deployment checks](deployment-and-tuning.md#validate-and-roll-back) on authorized data. Preserve the distinction between an empty successful evaluation, a partial failure and a candidate an analyst has reviewed.

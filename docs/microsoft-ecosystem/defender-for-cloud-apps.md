# Microsoft Defender for Cloud Apps Overview

Last updated: 2026-12-06

<details markdown>
<summary>References</summary>

- [Defender for Cloud Apps overview](https://learn.microsoft.com/en-us/defender-cloud-apps/what-is-defender-for-cloud-apps)
- [Deployment guide](https://learn.microsoft.com/en-us/defender-cloud-apps/general-setup)
- [Connect apps](https://learn.microsoft.com/en-us/defender-cloud-apps/enable-instant-visibility-protection-and-governance-actions-for-your-apps)
- [Conditional Access App Control](https://learn.microsoft.com/en-us/defender-cloud-apps/proxy-intro-aad)

</details>

[Back to the documentation hub](../index.md)

Defender for Cloud Apps is a cross-SaaS security solution for discovering cloud
use, assessing application risk, protecting connected applications, and applying
session and access controls with Microsoft Entra Conditional Access.

![Microsoft Defender for Cloud Apps pillars: CASB, SSPM, XDR, and app governance](https://learn.microsoft.com/en-us/defender-cloud-apps/media/overview/defender-for-cloud-apps-pillars.png)

*Source: [Microsoft Defender for Cloud Apps overview](https://learn.microsoft.com/en-us/defender-cloud-apps/what-is-defender-for-cloud-apps).* 

## Why enable it

Employees adopt software as a service (SaaS) apps faster than security can review them, and sensitive data
quietly spreads across tools nobody sanctioned. Defender for Cloud Apps reveals
that shadow IT, scores each app's risk, and can control risky sessions and Open Authorization (OAuth)
grants in real time.

| Without Defender for Cloud Apps | With it enabled |
| --- | --- |
| Shadow IT usage is unknown | Cloud Discovery reveals apps in use and their risk |
| Risky OAuth grants persist unnoticed | App Governance flags and controls OAuth apps |
| SaaS activity has no unified audit | Connectors provide activity logs and anomaly detection |
| Access is all-or-nothing | Conditional Access App Control governs sessions live |

**Value in one line:** it turns invisible SaaS sprawl into a governed, monitored
estate with real-time control over risky access and data movement.

## How it works

Defender for Cloud Apps operates as a cloud access security broker. Cloud Discovery
analyzes traffic logs, often from Defender for Endpoint, to reveal which SaaS
apps are in use and score each app's risk, exposing shadow IT. App connectors then
use the APIs of sanctioned apps to pull activity logs, detect anomalies, and apply
file and governance policies.

For real-time control, Conditional Access App Control can inspect and block
actions such as downloads in supported browser sessions. Microsoft Edge supports
in-browser protection; other supported browsers use a reverse proxy. App
Governance monitors OAuth applications for risky permissions and behavior.
Signals also flow into Defender XDR.

## Capability map

| Need | Capability |
| --- | --- |
| Discover shadow IT | Cloud Discovery from network or endpoint signals |
| Investigate SaaS activity | App connectors, activity logs, and anomaly detection |
| Govern OAuth applications | App Governance and OAuth app controls |
| Control sessions in real time | Conditional Access App Control |
| Protect files and data | File policies and Microsoft Purview integrations |

## Configure

1. Confirm licensing, supported apps, privacy, and administrator roles.
2. Integrate Defender for Endpoint or upload supported traffic logs for discovery.
3. Connect sanctioned SaaS apps with least-privilege connectors.
4. Define app risk, activity, anomaly, OAuth, and file policies.
5. Pilot Conditional Access App Control with report-only policies first.
6. Assign owners for unsanctioned apps and risky OAuth grants.

## Verify and operate

- Confirm discovery data and connector status are current.
- Review false positives before enabling automated governance actions.
- Test session controls with emergency access accounts excluded appropriately.
- Reauthorize expiring connectors and remove abandoned integrations.

## Operational decisions

- Maintain an approved-app catalog with business owner, data classification, and
  review cadence; Cloud Discovery alone does not decide whether an app is allowed.
- Validate session controls with the application owner and emergency-access users
  before blocking downloads or applying real-time reverse-proxy controls.
- Retain application ID, user, session action, file or activity reference, policy
  result, exception expiry, and business-owner decision with the alert.

## Business example

> Cloud Discovery identifies an unsanctioned file-sharing service used by a product
> team. Security reviews its risk score and replaces it with an approved connector.
> For a sanctioned SaaS app, a Conditional Access App Control session policy blocks
> downloads to unmanaged devices while allowing browser-only access, reducing data
> exposure without stopping the team's workflow.

## Architecture and prerequisites

- **Cloud Discovery:** analyzes traffic logs from Defender for Endpoint or logs uploaded from proxies and firewalls to reveal and risk-score SaaS apps.
- **App connectors:** API-based connectors to sanctioned apps pull activity, files, and configuration for anomaly detection and governance.
- **Conditional Access App Control:** uses in-browser protection in supported Edge scenarios or a reverse proxy in other supported browsers, integrated with Entra Conditional Access. Session controls apply to browser sessions, not the Teams desktop application; review [client support and bypass considerations](https://learn.microsoft.com/en-us/defender-cloud-apps/proxy-intro-aad).
- **App Governance:** monitors OAuth apps for risky permissions and behavior.

## Advanced hunting example

Investigate high-volume SaaS downloads in the unified schema:

```kusto
CloudAppEvents
| where Timestamp > ago(24h)
| where ActionType == "FileDownloaded"
| summarize downloads = count() by AccountId, Application, bin(Timestamp, 1h)
| where downloads > 100
```

Find activity from a specific source address across connected applications:

```kusto
CloudAppEvents
| where Timestamp > ago(24h)
| where IPAddress == "203.0.113.10"
| summarize actions = count(), applications = make_set(Application, 20)
  by AccountId, IPAddress, bin(Timestamp, 1h)
| order by actions desc
```

`AccountId` can be a UPN or another identifier depending on the source; see the
[CloudAppEvents schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-cloudappevents-table).

Pilot session policies in report-only mode with emergency-access accounts excluded, and reauthorize expiring connectors on a schedule.

# Microsoft Defender CSPM Overview

Last updated: 2026-12-06

<details markdown>
<summary>References</summary>

- [CSPM in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management)
- [Enable Defender CSPM](https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-cspm-plan)
- [Security recommendations](https://learn.microsoft.com/en-us/azure/defender-for-cloud/review-security-recommendations)
- [Attack path analysis](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-attack-path)
- [Configuration, plans, and pricing](../operations/configuration-plans-and-pricing.md)

</details>

[Back to the documentation hub](../index.md)

Cloud Security Posture Management (CSPM) discovers resources, evaluates their
configuration, and prioritizes security risk across Azure, AWS, and GCP. It
answers three questions continuously: what do I have, how is it exposed, and
what should I fix first. Foundational CSPM is free; enable and connect each environment as required.
Defender CSPM adds the context that separates a long list
of findings from an actionable, risk-ranked plan.

![Defender for Cloud security posture and secure score dashboard](https://learn.microsoft.com/en-us/azure/defender-for-cloud/media/secure-score-security-controls/security-posture-page.png)

*Source: [Secure score in Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/secure-score-security-controls).*

## Why enable it

Most cloud incidents begin with a preventable misconfiguration: a public storage
container, an over-permissioned identity, or an internet-exposed management port.
CSPM finds that risk before an attacker does and shows the shortest path to fix it.

| Without CSPM | With Defender CSPM enabled |
| --- | --- |
| Misconfigurations surface manually or during an incident | Continuous assessment flags risky configurations automatically |
| Findings are a flat list with no clear starting point | Attack paths and risk prioritization rank the exposures that matter |
| Multicloud posture is scattered across consoles | Azure, AWS, and GCP posture is unified in one secure score |
| Progress is hard to prove to leadership | Secure score trends quantify risk reduction over time |

**Value in one line:** CSPM converts thousands of raw findings into a ranked,
measurable remediation plan that shrinks the attack surface before it is exploited.

## How it works

CSPM does not need agents to start. When you connect an Azure subscription, an AWS
account, or a GCP project, Defender for Cloud reads the cloud provider's own APIs
to build an inventory and assess supported resources against the
Microsoft Cloud Security Benchmark and any regulatory standards you assign.
Findings can produce recommendations; secure score is based on some benchmark
recommendations, not every finding.

Defender CSPM adds a graph on top of that inventory. Agentless scanning takes a
point-in-time snapshots of supported machine disks without installing an in-guest
agent, and the cloud security graph links those findings with other context. Cloud Security
Explorer lets you query the graph, for example, "internet-exposed VMs with a
known vulnerability and a path to sensitive data," and attack path analysis walks
the graph automatically to show the chained steps an attacker could take from
exposure to impact.

## Plans

| Plan | Main capabilities |
| --- | --- |
| [Foundational CSPM](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management) | Asset inventory, security recommendations, secure score, and Microsoft Cloud Security Benchmark |
| [Defender CSPM](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management) | Attack paths, cloud security explorer, governance, risk prioritization, agentless scanning, and data or AI context where supported |

## Enable

1. In Defender for Cloud, open [Environment settings](https://portal.azure.com/#view/Microsoft_Azure_Security/SecurityMenuBlade/~/1).
2. Select the Azure subscription, AWS account, or GCP project hierarchy.
3. Turn on **Defender CSPM** when advanced capabilities are required.
4. Open **Settings & monitoring** and review each extension and its dependencies.
5. Assign standards and regulatory initiatives at the correct management scope.
6. Exempt resources only with an owner, justification, and expiration date.

## Verify and operate

- Confirm inventory is complete and recommendations have populated.
- Review secure score by control, but prioritize findings by exploitable risk.
- Validate agentless scanning coverage, permissions, [region support](https://learn.microsoft.com/en-us/azure/defender-for-cloud/support-matrix-defender-for-cloud), and freshness.
- Assign governance owners and remediation due dates.
- Use Cloud Security Explorer and attack paths to investigate exposure chains.

![Attack path analysis linking an exposed resource to sensitive data](https://learn.microsoft.com/en-us/azure/defender-for-cloud/media/concept-cloud-map/attack-path.png)

*Source: [Attack path analysis](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-attack-path).*

## Architecture and prerequisites

- **Onboarding model:** foundational CSPM activates automatically for connected Azure subscriptions; Defender CSPM is a paid plan enabled per subscription, AWS account, or GCP project in Environment settings.
- **Agentless scanning:** scans supported cloud-machine disks from snapshots without an in-guest agent. Check [coverage, permissions, and limitations](https://learn.microsoft.com/en-us/azure/defender-for-cloud/enable-agentless-scanning-vms); enabling the setting alone does not guarantee every machine is scanned.
- **Permissions:** check the [plan prerequisites](https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-cspm-plan) and cloud-specific connector requirements. For Azure, a Subscription Owner must enable the plan for agentless scanning to be enabled by default.
- **Standards engine:** assessments run as Azure Policy definitions against the Microsoft Cloud Security Benchmark and any assigned regulatory initiatives (for example ISO 27001, PCI DSS, NIST SP 800-53).
- **Export:** secure score and recommendations can stream to Log Analytics or Event Hubs through continuous export for Microsoft Sentinel or a data lake.

## Query the cloud security graph

Cloud Security Explorer runs graph queries over discovered assets, network exposure, identities, and data. High-signal examples include:

- Internet-exposed virtual machines that contain a high-severity vulnerability.
- Managed identities whose permissions create a path to a storage account holding sensitive data.
- Publicly reachable databases accessible from a workload with a known CVE.

Attack path analysis pre-computes these chains and scores each path by exploitability and blast radius, so remediation can target the single choke point that breaks the most paths.

## Scale with governance

- Manage rollout across subscriptions with appropriate Azure Policy and verify
  the paid plan and components on each subscription. The standard
  [management-group onboarding policy](https://learn.microsoft.com/en-us/azure/defender-for-cloud/onboard-management-group)
  enables basic functionality, not paid plans by default.
- Use governance rules to auto-assign an owner and remediation due date to recommendations by tag or scope.
- Drive remediation through Azure Policy DeployIfNotExists and infrastructure-as-code rather than manual portal fixes.
- Track secure score over time as a program KPI and alert on regressions through continuous export.

!!! note
    CSPM identifies risk; workload plans add threat detection. Enabling Defender
    CSPM does not automatically enable every Defender workload protection plan.

## Operational decisions

- Define a risk owner and remediation deadline for every internet-exposed or
    attack-path finding; do not use secure score as the only success measure.
- Use policy in audit mode to prove the proposed control will not block a valid
    deployment before moving it to deny or deploy-if-not-exists.
- Retain the affected resource, identity path, business owner, exception expiry,
    and remediation evidence with the recommendation record.

## Business example

> A platform team connects its Azure subscriptions and discovers a public virtual
> machine with an exposed management port. Attack path analysis also shows that the
> VM's managed identity can read a storage account tagged `data-classification: pii`.
> Instead of remediating dozens of unrelated recommendations, the team closes the
> internet exposure, removes the excessive storage role, and records the secure-score
> improvement as evidence that it broke the highest-risk path.

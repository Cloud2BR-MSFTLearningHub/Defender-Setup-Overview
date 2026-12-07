# Microsoft Defender for Key Vault Overview

Last updated: 2026-12-06

<details markdown>
<summary>References</summary>

- [Defender for Key Vault overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-key-vault-introduction)
- [Enable Defender for Key Vault](https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-key-vault-plan)
- [Azure Key Vault security](https://learn.microsoft.com/en-us/azure/key-vault/general/security-features)

</details>

[Back to the documentation hub](../index.md)

Defender for Key Vault detects unusual and potentially harmful attempts to
access or exploit Azure Key Vault vaults by analyzing control-plane and
data-plane activity with Microsoft threat intelligence. Because vaults store the
secrets, keys, and certificates that unlock everything else, a compromised vault
often means a compromised environment.

![Defender for Cloud Key Vault security alerts page](https://learn.microsoft.com/en-us/azure/defender-for-cloud/media/defender-for-key-vault-intro/key-vault-security-page.png)

*Source: [Overview of Defender for Key Vault](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-key-vault-introduction).*

## Why enable it

Secret theft is a favored escalation step: one leaked application credential can
be used to pull every secret a vault holds. Defender for Key Vault baselines
normal access and alerts when an unfamiliar identity, location, or access volume
suggests abuse.

| Without Defender for Key Vault | With the plan enabled |
| --- | --- |
| Vault access is only reviewable in diagnostic logs | Threat intelligence flags suspicious access in near real time |
| A compromised app can drain secrets unnoticed | Unusual bulk or first-time access triggers alerts |
| Anomalies require manual baselining | Behavioral analytics learn the normal access pattern |
| Response is reactive after damage | Early alerts enable rotation before secrets are misused |

**Value in one line:** it adds threat detection for suspicious vault activity,
complementing preventive access controls and incident response.

## How it works

Defender for Key Vault evaluates both control-plane operations, such as creating or
modifying a vault, and data-plane operations, such as reading secrets, keys, and
certificates, against Microsoft threat intelligence and a learned baseline of
normal access. Depending on the detection, suspicious activity can generate an
alert with investigation context. Available fields vary by alert and caller.

Defender alerts do not replace preventive controls or guarantee detection before
credentials are used. Investigate promptly and coordinate rotation with owners.

## Enable

1. Inventory vaults, managed HSM resources, applications, identities, and owners.
2. Confirm current protection scope and regional availability for each resource.
3. In Defender for Cloud **Environment settings**, select the subscription.
4. Enable the **Key Vault** plan and save.
5. Review network access, RBAC, purge protection, logging, and secret rotation.
6. Route alerts to both the security team and vault owner.

## Verify and operate

- Confirm intended vaults appear as protected in inventory.
- Establish baselines for service principals, source networks, and operation rates.
- Investigate anomalous access with identity, application, and audit evidence.
- Predefine secret or certificate rotation and application recovery procedures.
- Monitor vaults outside the centrally managed subscription hierarchy.

## Architecture and prerequisites

- **Telemetry:** analyzes Key Vault control-plane and data-plane operations; enable diagnostic logging to Log Analytics for investigation depth.
- **Scope:** a per-subscription plan covering vaults in scope, with new vaults inheriting protection.
- **No data-path impact:** analysis is asynchronous on the vault's logs and never blocks access.
- **Permissions:** Security Admin / Owner to enable.

## Detections and response

Review the [current Key Vault alert reference](https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-azure-key-vault) for supported detections. Build a response workflow that notifies the owner and coordinates containment and rotation; automatic rotation without dependency checks can interrupt applications. Use RBAC, private endpoints, purge protection, and short secret lifetimes as preventive controls.

!!! warning "Important"
    Defender detects suspicious access; it does not replace least privilege,
    private endpoints, soft-delete and purge protection, or rotation processes.

## Operational decisions

- Pre-approve a rotation path for each secret type; disabling an identity before
    dependent workloads are updated can create a production outage.
- Make privileged vault access time-bound and review it alongside private-network
    exceptions and break-glass access regularly.
- Retain vault URI, object name, caller identity, source network, access pattern,
    rotation ticket, and secret owner for every incident.

## Business example

> An application service principal normally reads two secrets per deployment, but
> Defender alerts when it enumerates every secret in the vault from a new IP range.
> The on-call workflow disables the principal's role assignment, rotates the secrets
> it accessed, and asks the application team to restore access using a managed
> identity and private endpoint.

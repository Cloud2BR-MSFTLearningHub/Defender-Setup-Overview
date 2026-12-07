# Microsoft Defender for Databases Overview

Last updated: 2026-12-06

<details markdown>
<summary>References</summary>

- [Protect databases with Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-databases-plan)
- [Defender for Azure SQL](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-sql-introduction)
- [Defender for SQL servers on machines](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-sql-usage)
- [Defender for open-source databases](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-databases-introduction)
- [Defender for Cosmos DB](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-defender-for-cosmos)

</details>

[Back to the documentation hub](../index.md)

Defender for Databases is a family of data-workload protections. Enable the
subplan that matches the database engine and hosting model. Databases hold the
most sensitive data in most environments, so they are a primary target for
injection, brute force, privilege abuse, and exfiltration.

![Defender for Cloud database threat alerts](https://learn.microsoft.com/en-us/azure/defender-for-cloud/media/defender-for-databases-introduction/defender-alerts.png)

*Source: [Overview of Defender for Databases](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-databases-introduction).*

## Why enable it

Attackers who reach a database rarely trigger platform alarms; they use valid
queries and stolen credentials. Defender for Databases applies behavioral
analytics and threat intelligence to flag anomalous access and known attack
patterns against the exact engine you run.

| Without Defender for Databases | With the matching subplan enabled |
| --- | --- |
| SQL injection and brute force are found in raw audit logs | Behavioral detections raise prioritized alerts |
| Anomalous access looks like normal query traffic | Unusual locations, principals, and volumes are highlighted |
| Vulnerability posture is assessed ad hoc | Built-in vulnerability assessment reports drift (where supported) |
| Each engine is monitored differently | Consistent coverage across Azure SQL, open-source, and Cosmos DB |

**Value in one line:** it adds database-specific threat detection to complement
infrastructure monitoring; coverage and detections vary by engine.

## How it works

Depending on the subplan and hosting model, Defender for Databases uses service
telemetry or extensions on the host. For supported engines it applies behavioral
analytics and threat intelligence to
query and login telemetry, learning what normal access looks like and alerting on
deviations such as a brute-force login, a SQL injection pattern, or access from an
unfamiliar principal or location. Where the engine supports it, vulnerability
assessment also scans the database configuration and schema for weaknesses.

Because it is a family of subplans, coverage is engine-specific: Azure SQL, SQL
Server on machines, open-source relational databases, and Azure Cosmos DB each
have their own subplan and meter. Alerts flow into Defender for Cloud and the
Defender portal, so a database alert can be correlated with the identity and
application evidence around it.

## Workload map

| Workload | Protection family |
| --- | --- |
| Azure SQL Database and Azure SQL Managed Instance | Defender for Azure SQL |
| SQL Server on Azure VM or Arc-enabled machine | Defender for SQL servers on machines |
| Azure Database for PostgreSQL or MySQL Flexible Server; supported Amazon RDS engines including MariaDB | Defender for open-source relational databases |
| Azure Cosmos DB | Defender for Azure Cosmos DB |

## Enable

1. Inventory database engines, hosting models, subscriptions, and data owners.
2. Open **Environment settings**, select the subscription, and choose Databases.
3. Enable only the required subplans and inspect resource-level overrides.
4. Configure auditing and vulnerability assessment prerequisites where applicable.
5. Restrict network paths, use managed identities, and minimize database privileges.
6. Route alerts to database and incident-response teams.

## Verify and operate

- Confirm each database maps to the intended enabled subplan.
- Review alert and recommendation availability for that exact engine.
- Establish an approved test method; never run attack simulations on production.
- Correlate database alerts with identity, application, and network evidence.
- Track unprotected instances and stale vulnerability findings.

## Architecture and prerequisites

- **Azure SQL / Managed Instance:** protection is built into the service with no agent; pair with SQL vulnerability assessment and auditing to Log Analytics.
- **SQL Server on machines:** check the [current prerequisites](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-sql-usage), including SQL IaaS or Arc registration, the Defender for SQL extension, supported platforms, and network access. The plan is transitioning to a new agent architecture; Azure Monitor Agent can be a fallback rather than a universal requirement.
- **Open-source relational:** supported Azure PostgreSQL and MySQL Flexible Server and Amazon RDS engines differ; review the [availability list](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-databases-introduction).
- **Azure Cosmos DB:** agentless control-plane and data-plane analysis.
- **Permissions:** follow the requirements for each subplan and hosting model. Enabling SQL servers on machines on a subscription, including Azure Policy, requires Subscription Owner permissions and has SQL Server service-account prerequisites.

## Detections and MITRE ATT&CK

| Example detection | ATT&CK tactic |
| --- | --- |
| SQL injection payload pattern | Initial Access / Execution |
| Brute-force or spray of database logins | Credential Access |
| Access from an unfamiliar principal or geography | Defense Evasion |
| Anomalous data-extraction volume | Exfiltration |

Detections are per-engine; validate only with an approved, non-production test. Export alerts to Sentinel (`SecurityAlert`) and correlate with `AzureDiagnostics` audit records for full query context.

!!! warning "Important"
    A generic Databases toggle can expose separate subplans and charges. Review
    the current plan configuration and pricing before broad enablement.

## Operational decisions

- Agree which team owns database containment, credential rotation, and recovery;
    a security alert must not cause uncoordinated production data loss.
- Correlate alerts with audit logs and application releases before blocking a
    principal, then document the approved emergency access path.
- Retain database name, server, principal, client IP, query or audit reference,
    containment action, and validation result.

## Business example

> A production Azure SQL Database raises an alert for repeated failed logins from a
> new internet address followed by a successful privileged login. The database
> owner compares the alert with SQL auditing and Entra sign-in evidence, rotates the
> application credential, and restricts the firewall to the approved private
> endpoint. The incident remains linked to the application and identity evidence in
> Defender XDR.

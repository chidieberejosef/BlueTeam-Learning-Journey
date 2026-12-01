# Active Directory Security Investigation — Suspicious Privileged Group Modification

## 1. Incident Overview

| Field | Details |
|---|---|
| Investigation | Active Directory Privilege Escalation |
| Organisation | ACME (Simulated Environment) |
| Severity | High — Pending validation |
| Status | Open — Further investigation required |
| Primary Event ID | 4728 |
| Affected Account | `ACME\temp-admin` |
| Initiating Account | `ACME\svc-deploy` |
| Target Group | Domain Admins |
| MITRE ATT&CK | T1098 — Account Manipulation (potentially relevant) |

**Exercise classification:** Scenario-based investigation. The observations below are simulated and do not represent telemetry collected from a live domain.

## 2. Executive Summary

A sequence of potentially suspicious Active Directory activities was identified involving the service account `ACME\svc-deploy` and the account `ACME\temp-admin`.

At 02:09, a successful logon was recorded for the deployment service account. At 02:12, the `temp-admin` account was reportedly enabled. Subsequently, at 02:14, Event ID 4728 recorded the addition of `temp-admin` to the highly privileged Domain Admins group.

An unusual outbound network connection was also reported at 02:17.

The sequence raises concerns about possible unauthorised privilege escalation and potential follow-on malicious activity. However, the available information does not establish that the actions were malicious or that the outbound connection was related to the account changes.

Further investigation is required to establish authorisation, determine the source of the activity and assess whether the environment was compromised.

## 3. Timeline of Events

| Time | Observation | Event / Source |
|---|---|---|
| 02:09 | Successful logon by `ACME\svc-deploy` | Event ID 4624 |
| 02:12 | `ACME\temp-admin` reportedly enabled | Event ID 4722 |
| 02:14 | `ACME\temp-admin` added to Domain Admins | Event ID 4728 |
| 02:17 | Unusual outbound connection from a workstation | Network / EDR telemetry |

## 4. Initial Findings

### Finding 1: Successful Authentication

A successful logon was recorded for `ACME\svc-deploy` at 02:09.

**Investigation requirements:**
- Review Event ID 4624.
- Identify the logon type and source network address, where available.
- Determine whether the source workstation is authorised for deployment activities.
- Compare the activity with the service account's normal behaviour.
- Review preceding and subsequent Event ID 4625 records for suspicious failed authentication attempts.

### Finding 2: Account Enablement

The `ACME\temp-admin` account was reportedly enabled at 02:12.

**Investigation requirements:**
- Examine Event ID 4722.
- Identify the account or administrator responsible for enabling the account.
- Determine when the account was created and its intended purpose.
- Verify whether the account enablement was part of an approved administrative or deployment activity.

### Finding 3: Privileged Group Modification

At 02:14, Event ID 4728 recorded the addition of `ACME\temp-admin` to the Domain Admins group.

This is the most significant observation because Domain Admins membership grants extensive administrative privileges within an Active Directory domain.

**Investigation requirements:**
- Review the complete Event ID 4728 record.
- Verify the initiating account and target account.
- Confirm whether the change was authorised.
- Examine other group-membership changes around the same period.
- Determine whether the account subsequently accessed sensitive systems or services.

### Finding 4: Unusual Outbound Network Connection

An unusual outbound connection was reported from a workstation at 02:17.

**Investigation requirements:**
- Identify the destination IP address and domain.
- Examine DNS queries associated with the workstation.
- Review proxy and firewall logs.
- Identify the process responsible for initiating the connection using EDR or endpoint telemetry.
- Investigate unusual traffic volume, frequency and destination reputation.
- Assess whether the traffic could indicate command and control, data exfiltration or DNS tunnelling.

The existence of an external connection alone does not confirm malicious communication.

## 5. Evidence Correlation Strategy

The following telemetry should be correlated to establish the sequence and potential relationship between the events.

| Event ID / Source | Investigation Purpose |
|---|---|
| 4624 | Investigate successful authentication and logon context. |
| 4625 | Identify failed authentication attempts. |
| 4688 | Investigate process creation on Windows endpoints where auditing is enabled. |
| Sysmon Event ID 1 | Examine process creation and parent-child relationships. |
| 4720 | Determine whether the account was newly created. |
| 4722 | Investigate account enablement. |
| 4728 | Investigate addition to a security-enabled global group. |
| 4732 | Investigate addition to a security-enabled local group. |
| DNS telemetry | Identify queried domains and possible suspicious DNS patterns. |
| Firewall / Proxy logs | Investigate outbound connections and destinations. |
| EDR telemetry | Correlate user activity, process execution and network connections. |

## 6. Recommended Response Actions

If the privileged-group modification is confirmed to be unauthorised:

1. Escalate the incident to the appropriate security and Active Directory administrators.
2. Determine whether the `svc-deploy` account or its credentials have been compromised.
3. Remove unauthorised Domain Admins membership through approved administrative procedures.
4. Disable or restrict compromised accounts where justified and authorised.
5. Revoke affected sessions or credentials where appropriate.
6. Investigate the source workstation for suspicious processes, persistence mechanisms and network activity.
7. Consider EDR isolation of the affected workstation if evidence indicates compromise.
8. Preserve relevant authentication, endpoint and network logs.
9. Investigate possible lateral movement and access to sensitive systems.
10. Document all containment and remediation actions.

## 7. Preliminary Analyst Assessment

**Assessment:** Suspicious Active Directory activity requiring further investigation.

**Severity:** High priority due to the potential unauthorised modification of a highly privileged security group.

**Confidence:** Preliminary. The available scenario evidence is insufficient to confirm malicious activity or account compromise.

The successful logon by `ACME\svc-deploy`, subsequent account enablement, privileged group modification and unusual outbound connection warrant further investigation.

Particular attention should be given to validating the service account's activity, confirming the authorisation of the group modification and establishing whether the outbound connection can be linked to suspicious endpoint activity.

Potential privilege escalation, lateral movement and data exfiltration remain investigative hypotheses rather than confirmed findings.

## 8. Conclusion

The investigation demonstrates the importance of correlating authentication, account-management, endpoint and network telemetry when investigating potential Active Directory compromise.

Event ID 4728 is a significant indicator of privileged group modification, but the legitimacy of the action must be established through supporting evidence and administrative authorisation.

The incident should remain open until the relevant evidence has been reviewed and a defensible conclusion can be reached.

---

## 9. Key Learning Outcomes

- Understood the significance of Event IDs 4624, 4625, 4722 and 4728.
- Learned to distinguish successful authentication from failed authentication.
- Practised investigating privileged Active Directory group modifications.
- Applied timeline-based evidence correlation.
- Distinguished account containment from endpoint isolation.
- Recognised that an external connection is not automatically malicious.
- Practised writing an evidence-based preliminary SOC assessment.

**Lab status:** Completed — Scenario investigation and preliminary incident report documented.

# Wazuh SIEM: Installation, Agent Deployment & Endpoint Monitoring

## Overview

This section documents a foundational Wazuh SIEM lab covering central deployment, endpoint agent enrollment, and basic Windows/Linux security-event monitoring.

The goal is to demonstrate how an infrastructure administrator can centralize endpoint security telemetry and review relevant events from a single monitoring platform.

**Scope:** Wazuh installation, agent deployment, Windows event monitoring, Linux log monitoring, basic alert review, and operational troubleshooting.

This is a technical lab reference. It is not a claim of a production SOC deployment or a complete security operations programme.

## Lab architecture

```text
                  +-----------------------------+
                  |       Wazuh Server          |
                  | Manager / Indexer / UI      |
                  | Central event visibility    |
                  +--------------+--------------+
                                 |
                 +---------------+----------------+
                 |                                |
       +---------+----------+           +---------+----------+
       | Windows Endpoint   |           | Linux Endpoint      |
       | Wazuh Agent        |           | Wazuh Agent        |
       | Security/System    |           | Authentication /   |
       | Event Logs         |           | system logs        |
       +--------------------+           +--------------------+
```

Agents collect configured endpoint data and forward it to the Wazuh server for analysis and visualization.

## Lab components

| Component | Purpose |
|---|---|
| Wazuh server | Central management, analysis, indexing, and dashboard |
| Windows endpoint | Windows event and endpoint telemetry collection |
| Linux endpoint | Linux authentication and system log collection |
| Wazuh agent | Endpoint-side collection and secure communication |

## 1. Wazuh server installation

1. Prepare a supported Linux server with a static address, working name resolution, synchronized system time, and adequate CPU, memory, and storage for the expected endpoint and event volume.
2. Review the official Wazuh installation requirements for the selected release.
3. For a small lab, use the official all-in-one deployment method to install the Wazuh server components on one host.
4. Keep the dashboard and management interfaces restricted to trusted administration networks.
5. Store generated credentials and certificates securely. Do not commit secrets, private keys, or credential files to source control.
6. Sign in to the dashboard and verify that the Wazuh services are healthy.

**Official installation guide:** https://documentation.wazuh.com/current/quickstart.html

> Installation commands, supported operating systems, sizing, and network ports can change between Wazuh releases. Follow the documentation for the exact release deployed in the lab rather than copying commands from an older version.

## 2. Windows agent deployment

1. Open the Wazuh dashboard and use the agent deployment workflow.
2. Select the Windows endpoint platform and provide the Wazuh server address and a meaningful agent name.
3. Install the generated agent package using the documented procedure for the selected Wazuh release.
4. Start the Wazuh agent service.
5. Confirm that the endpoint appears as active in the dashboard.
6. Review the configured Windows event channels and confirm that expected security and system events are being received.

Typical Windows monitoring areas include:

- Account sign-in and authentication events
- Account and group changes
- System and service events
- Relevant application events

**Official agent guide:** https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html

## 3. Linux agent deployment

1. Select the correct Linux distribution and package instructions from the Wazuh agent deployment guide.
2. Configure the Wazuh server address and a descriptive agent name.
3. Install and register the agent using the release-specific instructions.
4. Enable and start the agent service.
5. Confirm that the agent is active in the dashboard.
6. Verify collection of the intended authentication and system log sources.

Typical Linux monitoring areas include:

- SSH authentication events
- User authentication and session activity
- Privileged command and sudo activity, where configured
- System and service logs

**Official log collection guide:** https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/index.html

## 4. Basic monitoring and validation

Use only endpoints and accounts that you own or are authorized to administer.

| Test | What to verify |
|---|---|
| Windows sign-in activity | Relevant Windows security events arrive in Wazuh |
| Windows account change | The event is visible with the correct endpoint and timestamp |
| Linux SSH authentication | Authentication records are collected |
| Linux user/session activity | Relevant events can be located and reviewed |
| Agent health | Both endpoints remain connected and report current status |

For a controlled authentication test, use a dedicated lab account and a small number of intentional failed sign-in attempts. Review the resulting event details, including endpoint, username, source information when available, timestamp, and rule description. Do not generate noisy or disruptive test traffic on production systems.

An alert is an investigation lead, not proof of malicious activity. Validate the surrounding context before classifying an event as an incident.

## 5. Basic troubleshooting

| Symptom | Checks |
|---|---|
| Agent does not appear | Verify server address, enrollment settings, connectivity, and agent service status |
| Agent is disconnected | Check service health, firewall policy, routing, and the configured communication port for the deployed release |
| No expected Windows events | Confirm event-channel configuration and the endpoint's event records |
| No expected Linux events | Confirm the log source exists, permissions are correct, and collection is configured |
| Event timestamps do not align | Verify time synchronization and timezone settings on the server and endpoints |
| Dashboard is unavailable | Check Wazuh service health, certificates, and server resource utilization |

## Security and publication notes

- Use sanitized lab examples only.
- Never publish real organization hostnames, internal IP addressing, usernames, customer or employee data, credentials, API keys, certificates, or private configuration files.
- Do not upload agent keys, server backups, or unredacted event exports.
- Restrict dashboard and management access; do not expose internal management services directly to the public Internet.
- Confirm the Wazuh release and documentation before applying commands or configuration changes.

## Learning outcome

This foundational lab demonstrates the ability to:

- Deploy a centralized Wazuh SIEM environment.
- Enroll and monitor Windows and Linux endpoints.
- Identify and review basic authentication and system events.
- Verify agent health and troubleshoot common collection issues.
- Use centralized security telemetry as an input to incident review and operational reporting.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/current/)
- [Quickstart installation](https://documentation.wazuh.com/current/quickstart.html)
- [Wazuh agent installation](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html)
- [Log data collection](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/index.html)

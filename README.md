# Linux-Endpoint-Monitoring-and-Threat-Detection-using-Wazuh-and-Sysmon

# Linux Endpoint Monitoring and Threat Detection using Wazuh and Sysmon

## Project Overview

This project demonstrates a practical Security Operations Center (SOC) monitoring environment using Wazuh and Sysmon for Linux.

The objective is to monitor a Linux endpoint, detect suspicious activities, investigate security alerts, and document findings from a SOC analyst perspective.

## Lab Architecture

- **Kali Linux:** Controlled security testing.
- **Ubuntu Linux 26.04 LTS:** Monitored endpoint.
- **Wazuh Agent 4.14.6-1:** Endpoint monitoring.
- **Sysmon for Linux 1.6.0:** System activity monitoring.
- **Wazuh Manager 4.14.6:** Centralized security monitoring.
- **Windows 11:** Wazuh Dashboard access.

## Activities Performed

1. Installed and configured Wazuh Agent.
2. Installed and configured Sysmon for Linux.
3. Connected Ubuntu endpoint to Wazuh Manager.
4. Performed controlled SSH authentication tests.
5. Investigated successful and failed SSH login events.
6. Performed authorized sudo privilege testing.
7. Investigated available security events in Wazuh.

## Detection and Investigation

Security activities investigated:

- SSH authentication failures.
- Successful SSH authentication.
- Sudo command execution.
- Linux process activity through Sysmon, subject to verified event collection.

## Tools Used

- Wazuh
- Sysmon for Linux
- Kali Linux
- Ubuntu Linux
- VirtualBox
- Linux CLI

## Evidence

Screenshots of the lab setup, agent connection, Sysmon configuration, authentication events and Wazuh investigations are available in the `screenshots` folder.

## Skills Demonstrated

- SIEM monitoring
- Linux log analysis
- Alert investigation
- Endpoint monitoring
- Authentication monitoring
- Privilege-use investigation
- Security incident documentation

## Conclusion

This project provided hands-on experience with Linux endpoint monitoring, centralized security event collection and investigation of authentication and privilege-related activities using Wazuh.

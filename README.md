# endpoint-security-monitoring
Endpoint security monitoring and automated incident response using Wazuh SIEM, Docker, Sysmon, and Linux auditd.


# Endpoint Security Monitoring and Automated Incident Response

## Overview

This project demonstrates the design and implementation of an endpoint security monitoring and automated incident response solution using **Wazuh SIEM**, **Sysmon**, **Docker**, and **Linux auditd** within a controlled virtual lab environment.

The project simulates common cybersecurity threats, including suspicious PowerShell execution, Linux privilege escalation, unauthorized account creation, and suspicious file activity. Custom detection rules were developed to identify these events, while automated remediation workflows were designed to reduce response time and improve endpoint visibility.

This project demonstrates how centralized logging, detection engineering, and automated response can strengthen an organization's security posture.

---

## Project Objectives

- Design a secure endpoint monitoring lab environment.
- Deploy and configure a centralized Wazuh SIEM server.
- Configure endpoint logging on Windows and Linux systems.
- Collect and analyze endpoint telemetry.
- Develop custom detection rules for suspicious activities.
- Map detections to the MITRE ATT&CK Framework.
- Simulate common attacker techniques in a safe environment.
- Validate automated remediation workflows.
- Demonstrate an end-to-end detection and incident response process.

---

## Technologies Used

- Wazuh SIEM
- Sysmon
- Docker
- VirtualBox
- Windows 11
- Ubuntu Linux
- Linux auditd
- PowerShell
- Bash
- MITRE ATT&CK Framework
- Endpoint Security
- Security Monitoring
- Incident Response

---

## System Architecture

```text
                    +----------------------+
                    |    Wazuh SIEM Server |
                    | Monitoring & Alerts  |
                    +----------+-----------+
                               |
          ---------------------------------------------
          |                                           |
          |                                           |
+----------------------+                  +----------------------+
|   Windows 11 VM      |                  |    Ubuntu Linux VM   |
|                      |                  |                      |
| • Sysmon             |                  | • auditd             |
| • PowerShell Logs    |                  | • Authentication Logs|
| • Event Logs         |                  | • Docker             |
+----------------------+                  +----------------------+
```

---

## Project Structure

```text
endpoint-security-monitoring/
│
├── documentation/
│   └── Endpoint_Security_Monitoring_Report.pdf
│
├── LICENSE
└── README.md
```

---

## Key Features

- Centralized security monitoring using Wazuh SIEM
- Windows endpoint monitoring with Sysmon
- Linux endpoint monitoring with auditd
- Custom detection rules for attacker behavior
- MITRE ATT&CK aligned detections
- Automated incident response using Docker
- Endpoint telemetry collection and analysis
- Detection of privilege escalation attempts
- Detection of suspicious PowerShell activity
- Detection of unauthorized account creation
- Automated remediation and validation

---

## Threat Detection Scenarios

The solution was configured to detect multiple simulated attacker techniques, including:

- Suspicious PowerShell execution
- Linux privilege escalation using `sudo`
- Temporary administrator account creation
- New local user creation
- Suspicious file creation
- Abnormal command execution

Each detection rule was validated through controlled testing in an isolated lab environment.

---

## Security Workflow

1. Endpoint activity is captured on Windows and Linux systems.
2. Logs are forwarded to the Wazuh SIEM server.
3. Custom detection rules analyze incoming events.
4. Security alerts are generated for suspicious activities.
5. Automated remediation workflows are triggered.
6. Verification checks confirm successful remediation.
7. Security events are logged for auditing and analysis.

---

## Results

The project successfully demonstrated:

- Centralized endpoint visibility
- Reliable log collection from Windows and Linux endpoints
- Successful detection of simulated attacker behavior
- Automated incident response
- Reduced manual response effort
- Improved incident detection and remediation workflow
- Secure implementation of automated containment within an isolated environment

---

## Skills Demonstrated

- Endpoint Security
- Security Monitoring
- SIEM Administration
- Wazuh
- Detection Engineering
- Incident Response
- Threat Detection
- Log Analysis
- Windows Security
- Linux Security
- Sysmon
- auditd
- Docker
- Virtualization
- MITRE ATT&CK Framework
- Security Automation
- Cybersecurity Operations

---

## Future Improvements

- Deploy the solution in a larger enterprise environment.
- Integrate Endpoint Detection and Response (EDR) solutions.
- Expand detection coverage using additional MITRE ATT&CK techniques.
- Implement advanced security dashboards.
- Add automated email or Slack notifications.
- Integrate threat intelligence feeds.
- Develop additional automated response playbooks.
- Enhance reporting and visualization capabilities.

---

## Documentation

The complete project documentation includes:

- Lab environment design
- System architecture
- Endpoint configuration
- Wazuh SIEM deployment
- Detection engineering
- MITRE ATT&CK mapping
- Automated remediation
- Testing methodology
- Validation results
- Security recommendations

The complete report is available in the **documentation** folder.

---

## Project Demonstration

A video demonstration of the project is available below, showcasing the lab environment, Wazuh SIEM configuration, endpoint monitoring, detection rules, automated remediation workflow, and validation of simulated security incidents.

**Watch the Project Demo**

https://youtu.be/DTtDIzdedHI?si=mAtJSFtsUA8ZySv9

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Security Information and Event Management (SIEM)
- Endpoint monitoring and telemetry collection
- Windows and Linux security
- Detection engineering
- Incident response
- Threat detection and analysis
- Automated security remediation
- Enterprise security monitoring
- Security operations workflows

---

## Author

**Sakshi Teli**


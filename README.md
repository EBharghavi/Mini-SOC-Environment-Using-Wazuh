# Mini SOC Environment Using Wazuh

**A Hands-on Security Operations Center (SOC) Lab for Windows Endpoint Monitoring**

## Project Overview

This project demonstrates the implementation of a Mini Security Operations Center (SOC) using **Wazuh SIEM**. It focuses on monitoring a Windows endpoint, detecting security events, identifying vulnerabilities, and monitoring file integrity.

The lab was deployed using Ubuntu Server as the Wazuh server and Windows 11 as the monitored endpoint.

## Objectives

- Set up a functional Mini SOC environment using Wazuh.
- Monitor Windows endpoint security events.
- Detect file creation, modification, and deletion activity where monitored.
- Identify software vulnerabilities and verify remediation.
- Analyse successful and failed Windows login events.
- Understand basic security monitoring and alert investigation.

## Technology Stack

| Component | Technology |
|---|---|
| SIEM Platform | Wazuh 4.14.11 |
| Server OS | Ubuntu Server 24.04.5 LTS |
| Endpoint OS | Windows 11 |
| Virtualization | Oracle VirtualBox 7.2.22 |
| Monitoring | Wazuh Agent |
| Security Monitoring | Vulnerability Detection, FIM, Windows Event Monitoring |

## Lab Architecture

```text
       Windows 11 Endpoint
          Wazuh Agent
               |
               | Security Events
               |
               v
       Ubuntu Server 24.04
          Wazuh Manager
               |
        +------+------+
        |             |
        v             v
   Wazuh Indexer   Filebeat
        |
        v
   Wazuh Dashboard
        |
        v
   Security Alerts
   and Monitoring
```

## Implemented Features

### 1. Endpoint Monitoring

- Installed and configured the Wazuh agent on Windows 11.
- Connected the Windows endpoint to the Wazuh server.
- Verified that the endpoint appeared as Active in the dashboard.

### 2. Vulnerability Detection and Remediation

- Used Wazuh vulnerability detection to identify vulnerable software.
- Identified AnyIO-related vulnerabilities in the monitored software inventory.
- Upgraded AnyIO from version 4.13.0 to 4.16.0.
- Verified the updated version and subsequent vulnerability inventory.

### 3. File Integrity Monitoring (FIM)

- Configured real-time monitoring for `C:\SOC-Lab\FIM-Test`.
- Modified and deleted test files to generate security events.
- Observed file modification and deletion alerts.
- Analysed the corresponding Wazuh alert rule IDs.

### 4. Windows Security Event Monitoring

- Monitored successful Windows login events (Event ID 4624).
- Monitored failed Windows login events (Event ID 4625).
- Analysed the associated Wazuh alerts.
- Generated a controlled failed-login test for validation.

## Test Results

| Test | Observation | Result |
|---|---|---|
| Agent Connection | Windows endpoint Active | Successful |
| Vulnerability Remediation | AnyIO upgraded to 4.16.0 | Verified |
| File Modification | Wazuh Rule 550 | Detected |
| File Deletion | Wazuh Rule 553 | Detected |
| Successful Login | Event ID 4624 | Detected |
| Failed Login | Event ID 4625 | Detected |

## Repository Structure

```text
Mini-SOC-Environment-Using-Wazuh/
│
├── Documentation/
│   └── Mini_SOC_Project_Report.pdf
│
├── Screenshots/
│   ├── 01_Wazuh_Agent_Status.png
│   ├── 02_Vulnerability_Remediation.png
│   ├── 03_File_Integrity_Monitoring.png
│   ├── 04_Successful_Login_Detection.png
│   ├── 05_Failed_Login_Detection.png
│   └── 06_AnyIO_Remediated_Version.png
│
└── README.md
```

## Limitations

- This project uses one monitored Windows endpoint.
- The environment is designed for educational and testing purposes.
- Automated incident response and endpoint isolation are not implemented.
- A custom repeated-login failure correlation rule has not been validated.
- The Security Configuration Assessment results require further hardening.

## Future Enhancements

- Integrate additional Windows and Linux endpoints.
- Develop custom detection and correlation rules.
- Configure automated incident response.
- Integrate threat intelligence sources.
- Improve security configuration compliance.
- Expand monitoring and alert investigation capabilities.

## Learning Outcomes

- Practical understanding of SIEM and SOC operations.
- Hands-on experience with Wazuh deployment and configuration.
- Windows endpoint security monitoring.
- Vulnerability identification and remediation.
- File integrity monitoring and alert analysis.
- Basic security event investigation.

## Author

**Ezhil Bharghavi K.**  
B.Tech – Information Technology  
St. Peter's College of Engineering and Technology, Chennai

GitHub: [EBharghavi](https://github.com/EBharghavi)

## Disclaimer

This project was developed as an educational cybersecurity lab. All testing was performed in a controlled environment on systems used for the project. It is intended for learning and defensive security monitoring.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/current/)
- [Wazuh Installation Guide](https://documentation.wazuh.com/current/installation-guide/index.html)
- [Wazuh Vulnerability Detection](https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/index.html)
- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)

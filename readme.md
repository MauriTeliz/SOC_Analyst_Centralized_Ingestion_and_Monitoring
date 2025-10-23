Centralized Ingestion and Monitoring – SOC Analyst Lab (Phase One)

Overview

This lab demonstrates the implementation of a centralized monitoring environment using Wazuh and the Elastic Stack, ingesting logs from Linux and Windows endpoints. The goal is to configure dashboards, alerts, and enable initial threat detection and analysis within a SOC.

Objectives

- Deploy a functional SIEM environment with Wazuh and Elastic Stack.

- Ingest and normalize logs from Linux and Windows endpoints.

- Configure alerts and dashboards for failed logins and privilege escalation events.

- Enable SOC analysts to monitor and respond to security incidents in real time.

Environment

- SIEM Server: Ubuntu 22.04 with Wazuh Manager and Elastic Stack

- Endpoints: Linux (Kali), Windows 10

- Tools: Wazuh agents, Filebeat/Winlogbeat

Key Features

- Real-time log collection and alerting.

- Custom dashboards for critical security events.

- Initial SOC functionality for threat detection and incident analysis.

Getting Started

- Deploy Ubuntu 22.04 server with Wazuh and Elastic Stack.

- Configure Linux and Windows agents to send logs to Wazuh Manager.

- Access Wazuh Dashboard to visualize alerts and logs.

Conclusion

This lab confirms that Wazuh and Elastic Stack can provide a functional centralized monitoring environment, capable of detecting and visualizing security incidents in real time.

## Reference

For a detailed step-by-step guide, configuration commands, and lab screenshots, please refer to the PDF version of this lab: [Centralized Ingestion and Monitoring – SOC Analyst Lab (Phase One)](./Centralized_Ingestion_and_Monitoring_SOC_Analyst_Phase_One.pdf)

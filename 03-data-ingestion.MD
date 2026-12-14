# Discovering and Ingesting Data into Dynatrace
## OneAgent: All-in-One Monitoring Solution
- A sole agent to monitor all components, collecting on-premise, cloud and container data without upfront configuration
- Installed on the host to be monitored, running whatever applications to be analyzed in Dynatrace
- Once installed, scans the host to automatically identify all running processes; for those processes supported, it injects the appropriate code modules
- Operates in **full-stack mode** (default; gives performance data for applications and infrastructure) or **infrastructure mode** (performance data centered around infrastructure, with a smaller cost)
- Requires process restart after installation; then, data starts flowing back to Dynatrace over a secure port 443 connection on one-way only (OneAgent to Dynatrace)
    - Data includes system and application processes for monitoring
    - Injects JavaScript tag allowing to do RUM for DEM
    - Collects log files for troubleshooting

## ActiveGate
- Acts like a secure proxy between organization and Dynatrace environments
    - Collects, pre-processes, compresses and forwards data coming from OneAgent (or elsewhere) over to the Dynatrace cluster
- Centralizes all monitoring data on a single point, allowing easier troubleshooting, apart from reducing roundtrips between OneAgents and Dynatrace
- Performs monitoring that OneAgent can't (or isn't set to) do, like using APIs to query cloud and data center services
- Can be set to run private synthetic monitoring tests

## Custom Data Collecting with Dynatrace API
- Two kinds of Dynatrace API available:
    - **Environment API**: monitors environment data
    - **Configuration API**: for configuration data
- Communication is done using a JSON-formatted message sent to the appropriate API endpoint

## Log data collection
- Dynatrace uses agents and APIs together for log monitoring
- OneAgent automatically collects log data; manually log addition is done by providing the path to log files
- The Log Monitoring API (an Environment API) is used for direct data transmission for SaaS with no ActiveGates
    - Supports JSON for cloud technologies and open source products (Amazon CloudWatch, Logstash or Fluentd, for instance)
- Use Dynatrace Query Language (DQL) to query data on Grail-based Log Management and Analytics feature; Log Monitoring Classic uses indexed schema-on-write, therefore queries are ran in Log Viewer and patterns can be created using Dynatrace Pattern Language (DPL)

## Integrations
- Cloud platforms: AWS, Azure, GCP
- Alerts: Jira, PagerDuty, ServiceNow
    - Utilizes webhook features to create custom notifications
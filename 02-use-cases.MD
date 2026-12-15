# Examining Dynatrace Use Cases
## Application Performance Monitoring (APM)
- Monitor web, mobile or database (errors, slow queries, bottlenecks) applications
    - Collects database availabilty and query response time and failure rate metrics
    - Understand database's impact on overall application performance
- Monitor different programming languages and frameworks (code-level monitoring on Java, PHP, Node.js, .NET)
    - Provides application code monitoring
    - Identifies and fixes code errors and memory problems
    - PurePath distributed tracing helps in identifying every call made
    - Set up notifications
- Service monitoring to make microservice monitoring easier with Smartscape topology
    - Identify app dependencies for service troubleshooting

## Infrastructure
### Monitoring
- Importance of monitoring physical and virtual machines
- Identifies CPU usage spikes and disk failures
- Automatically collects and reports host metrics
- Understand performance impact of running processes
### Network
- Network monitoring helps identify errors and slow traffic
- Identifies incoming and outgoing traffic to other network hosts
### Logs
- Dynatrace has different versions for log monitoring:
    - Log Monitoring Classic
    - Log Management and Analytics (Grail)
- Both help identifying log errors and warnings
- Integrates with other cloud provider log tools

## Digital Experience Monitoring (DEM)
- Process of ensuring that applications are available and performant in every channel (web, mobile, APIs), to ensure positive user experience
    - **Real User Monitoring (RUM)** identifies user experience issues to be quickly fixed
        - Finds request errors, tracks users' feature adoption and behavior across browsers, devices and locations, apart from identifying page slowness and performance issues with a UX score
    - **Third-party API Monitoring** uses the Dynatrace RUM to collect API performance data
        - There is also a synthetic monitoring feature to test third-party APIs
    - **Mobile User Session Replay** allows capturing, visually watching and reproducing user issues based on their actions

## Vulnerability Analysis
- Dynatrace has a runtime vulnerability analysis feature to protect applications from cyberattacks
    - Uses OneAgent and Davis AI to discover and monitor first and third-party code
    - Checks against SNYK and NIST vulnerability databases
    - Helps prioritizing vulnerability resolution based on risk level

## Business Impact Analysis
- Dynatrace allows data analysis on how performance issues impacts business outcomes
- Performance metrics can be mapped to relevant business metrics

## Service-level Objectives (SLO) Monitoring
- Dynatrace allows defining SLO metrics and tracking its performance (like error budgets)
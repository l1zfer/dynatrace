# Troubleshooting Performance Problems with Dynatrace
## Detecting Anomalies with Dynatrace AI (Davis)
- Uses machine learning algorithms for data analysis
- Causation engine - identifies performance problems and root causes
- Needs time to collect data and create a performance baseline
- Capable of predicting performance issues, for proactive intervention

## Finding Problems Using Dashboards
- Customizable dashboards can aid troubleshooting, apart from allowing deep-dive into details for specific components
- Visualizing data helps identifying patterns in performance and anomalies
- Sharing and collaboration are easier, with visualization tiles

## Finding Problems with Service-Level Objectives (SLOs)
- SLOs specify performance targets and metrics (a desired value that must be met); Service-level indicators (SLIs) are those values (response time, error rate, throughtput, availability...)
    - Based on principles from Google's SRE book
- Dynatrace has a feature that provides methods for configuring and tracking SLOs
    - Set performance targets to monitor application health, preventing and resolving issues proactively

## Alerts
- Too may alerts can lead to fatigue; instead of static thresholds, Davis uses dynamic thresholds that are updated based on observed performance
- No configuration required - multiple channels (email, webhook, integration with Slack or Teams) are available for alert notifications
- Custom alerting is also available, if static thresholds are necessary
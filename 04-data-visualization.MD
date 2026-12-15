# Visualizing Data in Dynatrace
## Dashboards - Tiles and Charts
- Dashboards show all KPI metrics in one view
- Many different tiles (widgets) that can be customized and added to dashboards, for different purposes:
    - **Visualization**: displays data in various ways:
        - Graphs for performance trend identification
        - Tables for metrics comparison across dimensions
        - Single values for trending analysis
    - **Context and organization**: help explain and organize information
        - Header tiles label other tiles on the dashboard
        - Markdown tiles add text and formatting
        - Image tiles add graphics (logos, icons)
    - **Infrastructure**: monitor health and performance of host and network components
        - Allow drill down for further details

## Data Analysis
- Apart from customized dashboards, there are built-in preset dashboards with commonly used metrics
    - Key metrics: **response time** (amount of time the application takes to respond to its user requests), **error rate** (percentage of requests returning error), **throughput** (number of requests the application processes over a period of time), **resource utilization** (CPU and RAM being used), **user satisfaction** (Apdex score, conversion rates)
- Analyzing trends helps identifying patterns, behavior and anomalies

## Querying Data with Dynatrace User Sessions Query Language (USQL)
- Legacy SQL-like syntax to query user session data, replaced by Dynatrace Query Language (DQL)
    - User actions, duration, errors
- Allows filtering data based on conditions, to understand user experience
- Results can be displayed in table, chart or single value formats
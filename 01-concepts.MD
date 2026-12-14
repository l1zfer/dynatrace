# Dynatrace concepts
## Introduction
- Dynatrace was founded in 2005 in Linz, Austria
- Differently from New Relic, provides a service with mitigated security and regulation concerns, with SaaS-like on-promise solution

## Software Intelligence Platform
- Moved from multiple solution software (a market trend) to a single software intelligence platform
    - No different products to serve different purposes: Dynatrace is the company and the product
- Provides monitoring for applications, infrastructure, security, digital experience and business analytics
- Uses a causation-based AI engine to help find identify causes of problems more quickly

## Platform Architecture
- **Data collector**: collects data in three different ways
    - OneAgent (recommended)
    - APIs
    - Integrations (OpenTelemetry, Kubernetes, cloud providers)
- **Proxy**: ActiveGate
    - Sits between OneAgent and server cluster
    - Streamlines communication between the two for collected data
- **Server cluster**
    - Can sit in Dynatrace or on-prem environments for monitoring

## Deployment Scenarios
- **Dynatrace SaaS**
    - Default; ActiveGate proxy component is optional, OneAgent is required
    - OneAgent sends data collected to the server cluster for analysis
- **Dynatrace Managed**
    - Deployment for on-prem requirements
    - Requires OneAgent to collect data from on-prem hosts and an own server cluster
    - ActiveGate is recommended for cluster communication
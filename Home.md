# Junos Network Monitoring & Automation Package
This Python package is designed exclusively for Junos environments, providing advanced capabilities for monitoring, automation, and predictive analytics in network operations.

## Key Features:
* Internet Prefix Count Prediction – Predict prefix count variations in the DFZ (Default-Free Zone).
* Bogon Filtering Automation – Automate bogon filtering for ISP gateways to enhance security.
* State Monitoring – Continuously monitor Juniper hardware device status.
* BGP Peer State Monitoring – Track and analyze BGP peer state changes in real-time.
* Seamless Time-Series Integration – Easily store retrieved data in time-series databases like InfluxDB for visualization in Grafana.
* Comprehensive BGP Metrics Retrieval – Extract BGP metrics using Juniper-specific MIBs, OpenConfig YANG models, IETF YANG models, and Juniper native YANG models.
* Automated Alerting – Generate alerts for BGP state changes with built-in BetterStack integration.
* BGP Next-Hop Encoding Support – Enables efficient encoding and analysis of BGP next-hop attributes.
* IPv4 & IPv6 Compatibility – Fully supports dual-stack environments.
* MIB-Free Operation – No need for external MIB files; all parsing is handled within the code.
* DDoS Detection & Anomaly Analysis – Detect anomalies and predict potential DDoS attacks based on actual and predicted prefix counts.
* AI & ML Integration – Structured row data is readily available for feeding into AI/ML platforms for advanced analytics.
* Nornir Framework Integration – Easily integrates with the Nornir automation framework for streamlined network operations.
* Access to Raw Data – Provides direct access to raw data for custom analysis and integrations.
* This package is a powerful tool for ISPs, data centers, and network engineers seeking automation, monitoring, and predictive capabilities for Junos-based environments.
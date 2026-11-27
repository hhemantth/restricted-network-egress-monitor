# Detection Logic

## Objective

The objective of this detection is to identify potential Internet connectivity from systems located within a restricted network.

Instead of attempting to classify every possible external destination in proxy telemetry, the detection uses predictable browser startup traffic as a passive Internet-connectivity indicator.

## Detection Concept

The detection follows this general flow:

Restricted Network  
→ Browser startup or new-tab activity  
→ Known external browser resource  
→ Proxy observation  
→ Potential Internet connectivity

A source system is flagged when proxy telemetry shows that a system belonging to the monitored network generated traffic to the selected external resource.

## Why Monitor Browser Startup Traffic?

Modern browsers can generate network requests automatically when they are opened.

These requests may support functions such as:

- New-tab or home-page content
- News and content feeds
- Browser services
- Configuration or supporting resources

This behavior can provide a useful passive signal when monitoring environments where Internet connectivity is expected to be restricted.

An analyst does not need to wait for a user to manually browse to a particular website. Opening the browser itself may generate observable external traffic.

## Microsoft Edge Indicator

The current implementation focuses on Microsoft Edge.

During testing, `assets.msn.com` was selected as an observable external resource associated with Edge home-page or new-tab content.

The monitoring logic therefore searches proxy Syslog telemetry for connections to:

`assets.msn.com`

When this activity originates from a source inside the monitored restricted network, it is treated as an indicator of potential Internet connectivity.

The domain is not considered malicious. It is used specifically because its appearance in the monitored scenario provides a recognizable external connectivity signal.

## Extending the Detection to Other Browsers

The methodology is not limited to Microsoft Edge.

The same approach can be extended to browsers such as:

- Google Chrome
- Mozilla Firefox
- Other browsers used within the monitored environment

For each browser, predictable startup, new-tab, or supporting network connections can be identified through controlled testing.

Before adding a destination as a detection indicator, it should be validated to determine:

1. Whether the connection occurs consistently during browser startup or new-tab activity.
2. Whether the destination is externally hosted.
3. Whether the traffic can be reliably identified in the available proxy or network telemetry.
4. Whether the destination is contacted by unrelated applications or operating-system services.
5. Whether network controls explicitly allow the destination regardless of general Internet access.

Only sufficiently reliable indicators should be incorporated into the monitoring logic.

## Detection Workflow

The KQL detection performs the following operations:

1. Queries proxy Syslog telemetry.
2. Extracts the source IPv4 address from the proxy message.
3. Limits the results to the monitored restricted network.
4. Searches for the selected browser connectivity indicator.
5. Filters for the relevant proxy observation.
6. Aggregates matching source systems and connection counts by day.

This provides analysts with a concise view of systems that may require further investigation.

## Investigation

A detection should trigger additional validation rather than immediately being considered proof of unrestricted Internet access.

An analyst can investigate by:

1. Confirming that the source system belongs to the restricted network.
2. Reviewing proxy activity surrounding the detection timestamp.
3. Determining whether other external destinations were contacted.
4. Checking whether the connection was allowed, blocked, or otherwise observed by the proxy.
5. Correlating the event with endpoint telemetry where available.
6. Determining which application or process generated the activity.
7. Validating whether the connectivity is expected.
8. Monitoring the source following remediation or network-control changes.

## Limitations

An observed connection to the selected domain does not necessarily prove that unrestricted Internet access is available.

Possible explanations include:

- Destination-specific firewall or proxy allowlisting
- Proxy behavior
- Cached content
- Browser configuration
- Background application activity
- Operating-system generated traffic
- Differences in browser versions or configurations

For this reason, the detection deliberately reports **potential Internet connectivity** and should be used as an investigation signal rather than definitive proof of unrestricted Internet access.

## Privacy and Sanitization

This public project is based on a security monitoring methodology rather than production data.

Network ranges, infrastructure names, hostnames, source systems, and example events used within the repository are synthetic or documentation-only values.

No production logs, organizational identifiers, user information, employee information, internal network architecture, or other organization-specific information is included.

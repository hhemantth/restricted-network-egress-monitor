# Restricted Network Egress Monitor

A KQL-based detection engineering project for identifying potential Internet connectivity from restricted network segments using proxy Syslog telemetry.

## Overview

Restricted networks may contain systems that are not expected to have general Internet connectivity. This project demonstrates a monitoring approach for identifying systems that may have obtained an Internet communication path by using predictable browser-generated network activity as a passive indicator.

The current detection focuses on Microsoft Edge and uses `assets.msn.com` as an observable external connectivity indicator.

## Detection Approach

Microsoft Edge can generate requests to Internet-hosted resources when its home-page or new-tab experience is loaded.

Instead of waiting for a user to manually browse to a particular website, this detection monitors for predictable browser-generated traffic originating from a restricted network.

The monitoring concept is:

**Restricted Network → Browser Activity → External Resource → Proxy Observation → Potential Internet Connectivity**

When proxy telemetry shows a restricted source communicating with the selected external resource, the activity is surfaced for investigation.

## Why `assets.msn.com`?

The domain itself is not considered suspicious or malicious.

It is used as a detection indicator because Microsoft Edge may access Internet-hosted MSN resources while loading home-page or new-tab content.

In a network where Internet connectivity is expected to be restricted, observing this request from a monitored source can provide an indication that an Internet communication path may be available.

This should not be interpreted as definitive proof of unrestricted Internet access. Proxy policies, destination-specific allowlisting, caching, and other browser or network behavior can influence the observation.

## Browser Extensibility

The current implementation concentrates on Microsoft Edge, but the detection methodology can be extended to other browsers.

For example, startup and new-tab behavior from:

- Microsoft Edge
- Google Chrome
- Mozilla Firefox
- Other browsers

can be analyzed to identify reliable external connectivity indicators.

Any additional destination should first be validated through controlled testing before being incorporated into detection logic.

## KQL Detection

The sanitized detection query is available here:

[`detections/restricted-network-egress.kql`](detections/restricted-network-egress.kql)

The query:

1. Filters proxy Syslog telemetry.
2. Extracts the source IPv4 address.
3. Limits analysis to the monitored restricted network.
4. Identifies the selected external connectivity indicator.
5. Filters for the relevant proxy observation.
6. Aggregates affected source systems and connection counts by day.

## Investigation and Validation

A detection should be treated as an investigation signal rather than immediate proof that unrestricted Internet access exists.

An analyst can validate the activity by:

- Reviewing surrounding proxy activity.
- Checking whether additional external destinations were contacted.
- Determining whether the connection was allowed or blocked.
- Correlating the activity with endpoint telemetry.
- Identifying the responsible application or process.
- Reviewing applicable firewall or proxy policies.
- Monitoring the system following remediation or network-control changes.

## Technologies & Skills

- Microsoft Sentinel
- Kusto Query Language (KQL)
- Syslog
- Proxy telemetry analysis
- Network security monitoring
- Detection engineering
- Threat hunting
- Security investigation

## Repository Structure

- `detections/` - Sanitized KQL detection logic
- `docs/` - Detection methodology, assumptions, investigation guidance, and limitations

## Security & Privacy

This repository intentionally contains no production telemetry or organization-specific information.

Infrastructure identifiers and network ranges have been replaced with generic or documentation-only values.

The repository does not contain:

- Organization names
- Production IP ranges
- Internal hostnames
- User or employee information
- Email addresses
- Incident or ticket identifiers
- Internal URLs
- Production logs
- Tenant, subscription, or workspace identifiers
- Internal architecture information

## Disclaimer

This project demonstrates a detection engineering methodology. Browser and network behavior may differ depending on browser version, configuration, proxy architecture, firewall policy, and environment.

Detection indicators should therefore be validated within the environment where the methodology is deployed.

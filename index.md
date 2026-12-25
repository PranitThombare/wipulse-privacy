---
title: WiPulse Privacy Policy
---

# WiPulse Privacy Policy

Effective date: December 25, 2026

WiPulse is an Android WiFi monitoring and internet speed testing app. It is published by Pranit Nitin Thombare. This policy explains the information the app accesses, how it is used, and your choices.

## Network information and permissions

WiPulse reads WiFi connection details, such as the network name (SSID), local IP address, gateway, DNS servers, signal strength and link speed, and device network traffic counters where available. These are used to display connection information and estimate download and upload activity. WiPulse does not capture packet contents, messages or browsing history.

Android may require precise location permission to reveal the WiFi name. This permission is optional and used for that feature, not to track your geographic movements. You can decline or revoke it in Android settings. WiPulse does not request background location permission.

If you grant usage access, WiPulse reads Android's WiFi usage statistics by application, including visible application identities, labels and icons. These are displayed locally, and icons may be cached in memory. The app does not upload this information. You can revoke usage access in Android settings.

## Local history and settings

WiPulse stores timestamped WiFi traffic totals, observation duration and completed speed test results in a private SQLite database on your device. This database is stored in Android's no-backup directory. The app does not send this database to a server. History is retained until you clear it or remove the app's data; the History screen displays selected date ranges and recent speed tests. Sound preferences are saved locally; Android may back up eligible settings according to your device's backup configuration.

To delete saved WiPulse history, open History and choose Clear history. Monitoring can create new records afterwards. Clearing WiPulse history does not erase Android's own network usage statistics. You can also clear the app's storage through Android settings or uninstall it.

## Internet speed tests and external services

A speed test runs only when you start it. It connects over HTTPS to a LibreSpeed-compatible test server to measure download speed, upload speed, latency and jitter. The default servers in this version are librespeed.a573.net (A573, Tokyo, Japan) and lon.speedtest.clouvider.net (Clouvider, London, United Kingdom). The app may try the fallback server when necessary.

The test server receives the public IP address associated with your connection, ordinary HTTP request information (such as request timing and headers), and generated test data. The upload payload is random test bytes, not your files, messages or application usage records. WiPulse does not send saved speed test results or its local history database to the test server. A test uses up to approximately 101 MB of test payload, plus network overhead. You may stop a test or choose not to start one.

These servers are operated by third parties and may process or retain connection information according to their own practices. WiPulse does not control their logs or retention periods. Contact the respective operator for requests concerning their records. The app's local history deletion cannot delete external server records.

## Background monitoring

Background monitoring is optional and starts only when you enable it. Android notification access is required by WiPulse for this feature. An ongoing notification displays monitoring status and a stop control. The service reads network counters and records local usage history; it does not run speed tests or transmit usage history in the background. You can stop it from Settings or the notification. Android may limit monitoring in some device states.

## Accounts, advertising and security

This version has no WiPulse account system, advertising SDK or analytics SDK. WiPulse does not sell the local usage history or application usage information. Local records are kept in Android app-private storage and speed test requests use HTTPS. No storage or communication method can be guaranteed completely secure.

## Contact and changes

For privacy questions or requests concerning WiPulse, contact pranitthombare21@gmail.com . If you voluntarily contact the developer, your message and contact details are used to respond to your request and retained as needed to handle it or meet legal obligations.

This policy may be updated when app features or data practices change. The current version will be available from the WiPulse Settings screen and the Google Play listing.

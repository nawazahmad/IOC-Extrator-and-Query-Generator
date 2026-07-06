# IOC Extractor & Query Generator

A lightweight, client-side threat hunting utility that extracts Indicators of Compromise (IOCs) from threat intelligence reports, incident response notes, vendor advisories, and malware analyses, then automatically generates ready-to-use hunting queries for multiple security platforms.

The application is designed for Security Operations Center (SOC) analysts, incident responders, threat hunters, DFIR professionals, and security engineers who want to rapidly operationalize threat intelligence.

---

## Features

### Automatic IOC Extraction

Paste any threat report or incident notes and automatically extract:

* IPv4 Addresses
* IPv6 Addresses
* Domains
* URLs
* Email Addresses
* MD5 Hashes
* SHA1 Hashes
* SHA256 Hashes
* CVEs
* MITRE ATT&CK Technique IDs

The parser also automatically refangs common threat intelligence formats such as:

```text
hxxp://
hxxps://
[.]
(dot)
[at]
```

making it compatible with reports from most security vendors.

---

## Generated Hunting Queries

The tool automatically generates hunting queries for:

### Splunk SPL

* Network IOC searches
* File hash searches
* Vulnerability exposure searches
* ATT&CK detection coverage
* Asset correlation examples

### Microsoft Defender XDR (KQL)

* DeviceNetworkEvents
* DeviceFileEvents
* DeviceTvmSoftwareVulnerabilities
* EmailEvents

### Tenable

* CVE filtering examples

### Tanium

* Asset exposure questions
* File hash searches
* Vulnerability lookups

---

## MITRE ATT&CK Support

The application extracts MITRE ATT&CK technique IDs (for example `T1059.001`) and:

* Displays friendly technique names
* Links directly to the official MITRE ATT&CK documentation
* Associates nearby ATT&CK techniques with referenced CVEs (textual proximity only)
* Generates ATT&CK coverage queries for Splunk

---

## CISA KEV Integration

Optionally performs a live lookup against the CISA Known Exploited Vulnerabilities (KEV) Catalog.

Features include:

* Flags known exploited CVEs
* Indicates actively exploited vulnerabilities
* Runs only when enabled
* Uses the official CISA KEV JSON hosted on GitHub

No other report data is transmitted.

---

## External Threat Intelligence Links

Each extracted IOC includes quick links to common threat intelligence resources such as:

* VirusTotal
* AbuseIPDB
* Shodan
* urlscan.io
* NVD
* CVE.org
* MITRE ATT&CK

This allows analysts to pivot directly into additional intelligence.

---

## Export Features

The application supports:

* Copy individual hunting queries
* Copy all extracted IOCs
* Export a Markdown IOC summary
* Clipboard integration

---

## Privacy

This application runs entirely inside your browser.

No pasted threat reports or incident data leave your machine.

The only optional network request is:

* CISA Known Exploited Vulnerabilities Catalog

If KEV checking is disabled, the application operates completely offline.

---

## Typical Workflow

1. Paste a threat intelligence report.
2. Click **Extract Indicators**.
3. Review extracted IOCs.
4. Validate indicators using external intelligence links.
5. Copy generated Splunk or Defender hunting queries.
6. Hunt across enterprise telemetry.
7. Export the IOC summary for documentation or sharing.

---

## Example Input

```text
Observed communication to:

hxxps://malicious-update[.]net

185[.]220[.]101[.]45

SHA256:
275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0

CVE-2024-21887

T1059.001
```

The tool automatically extracts the indicators, normalizes defanged values, generates hunting queries, and highlights any known exploited vulnerabilities.

---

## Technologies Used

* HTML5
* CSS3
* Vanilla JavaScript
* Clipboard API
* Fetch API
* Client-side Regular Expressions

No frameworks or build tools are required.

---

## Why This Project Exists

Threat intelligence reports often require analysts to manually:

* Identify indicators
* Normalize defanged values
* Build SIEM queries
* Research CVEs
* Map MITRE ATT&CK techniques
* Check enterprise exposure

This tool automates those repetitive tasks, allowing analysts to move from intelligence to threat hunting in seconds.

---

---

## License

MIT License

Feel free to use, modify, and distribute this project in accordance with the license.

---

## Author

**Nawaz Ahmad**

Cybersecurity Enthusiast | CISSP | CCSP | CEH

Focused on Security Operations, Threat Hunting, Incident Response, Cloud Security, Vulnerability Management, and Security Engineering.

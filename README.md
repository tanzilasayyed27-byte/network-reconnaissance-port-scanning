# Network Reconnaissance & Port Scanning Audit

## Overview

This project demonstrates ethical network reconnaissance and port scanning against an authorized, simulated target environment using Nmap and Wireshark.

## Objective

* Perform TCP SYN scanning
* Perform UDP port scanning
* Detect running services and versions
* Perform OS detection
* Analyze network packets using Wireshark
* Document security observations and potential attack vectors

## Lab Environment

* **Operating System:** Kali Linux
* **Target:** OWASP Juice Shop
* **Target Environment:** Docker
* **Target IP:** 172.17.0.2
* **Tools:** Nmap, Wireshark, Docker

## Nmap Scans

The following scans were performed:

```bash
sudo nmap -sS 172.17.0.2
```

```bash
sudo nmap -sV 172.17.0.2
```

```bash
sudo nmap -O 172.17.0.2
```

```bash
sudo nmap -sU --top-ports 20 172.17.0.2
```

## Wireshark Analysis

Wireshark was used to capture and analyze traffic generated during the authorized reconnaissance activity.

The target-specific filter used was:

```text
ip.addr == 172.17.0.2
```

Protocol traffic was reviewed for potentially unencrypted communication and unusual network activity.

## Findings

The assessment identified network services exposed by the simulated target. Open ports and service information were documented from the Nmap results.

Potential security concerns include:

* Unnecessary exposed services
* Service/version information disclosure
* Unencrypted communication where applicable
* Unnecessary UDP exposure
* Excessive container port exposure

An open port alone does not prove that a service is vulnerable; further authorized security testing is required to confirm vulnerabilities.

## Evidence

Screenshots of the lab setup, Nmap scans, and Wireshark analysis are available in the `screenshots` directory.

Nmap output files are available in the `nmap-results` directory.

The complete findings report is available in the `report` directory.

## Ethical Scope

All testing was performed against an intentionally deployed local laboratory target. No unauthorized external systems or networks were scanned.

## Conclusion

This project demonstrates a basic ethical network reconnaissance workflow using Nmap and Wireshark. The exercise highlights the importance of identifying unnecessary exposed services, reviewing service configurations, protecting network communications, and reducing the attack surface of systems.

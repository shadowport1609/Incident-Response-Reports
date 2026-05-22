# Incident Response Report

## IR-2026-001 | Brute Force SSH Attack via Tor Exit Node

-----

|Field              |Details                |
|-------------------|-----------------------|
|**Report ID**      |IR-2026-001            |
|**Date**           |04 May 2026            |
|**Analyst**        |Philip O’Malley        |
|**Severity**       |CRITICAL               |
|**Status**         |RESOLVED               |
|**Time to Detect** |< 3 seconds (automated)|
|**Time to Respond**|15 minutes             |

-----

## 1. Executive Summary

On 04 May 2026 at 09:14 UTC, PhilSIEM detected a sustained brute force attack against SSH services originating from IP address 185.220.101.42. Threat intelligence investigation identified the source as a known malicious Tor exit node with 6,656 global abuse reports and an 82% confidence of abuse score on AbuseIPDB. The attack was detected automatically, investigated using open source threat intelligence tools, and the IP was blocked. No systems were compromised.

-----

## 2. Incident Timeline

|Time (UTC)|Event                                                                      |
|----------|---------------------------------------------------------------------------|
|09:14:22  |PhilSIEM detects first failed password attempt for root from 185.220.101.42|
|09:14:25  |Second failed attempt detected — BRUTE_FORCE rule triggered                |
|09:14:25  |Telegram alert sent to analyst mobile device                               |
|09:14:57  |Analyst receives critical alert on iPhone                                  |
|09:15:10  |Analyst opens Kibana dashboard — confirms multiple attempts                |
|09:18:00  |IP investigated on AbuseIPDB — identified as Tor exit node                 |
|09:20:00  |IP investigated on Shodan — confirms network profile                       |
|09:22:00  |IP blocked at firewall level                                               |
|09:29:00  |Incident documented and closed                                             |

-----

## 3. Attack Description

### 3.1 Attack Type

SSH Brute Force Attack via Tor Anonymous Network

### 3.2 Attack Vector

The attacker used the Tor anonymisation network to mask their true origin. Traffic was routed through multiple Tor nodes before exiting via 185.220.101.42 — a dedicated Tor exit node hosted on the Hetzner cloud infrastructure in Berlin, Germany.

### 3.3 Tactics, Techniques and Procedures (TTPs)

Using the MITRE ATT&CK framework:

|Tactic           |Technique                      |ID       |
|-----------------|-------------------------------|---------|
|Initial Access   |Brute Force — Password Guessing|T1110.001|
|Defence Evasion  |Use of Proxy/Tor               |T1090.003|
|Credential Access|SSH Credential Brute Force     |T1110    |

### 3.4 Indicators of Compromise (IOCs)

|Type               |Value                      |Notes                            |
|-------------------|---------------------------|---------------------------------|
|IP Address         |185.220.101.42             |Tor exit node — Berlin, Germany  |
|Hostname           |tor-exit-42.for-privacy.net|Dedicated Tor exit infrastructure|
|ASN                |AS60729                    |Network for Tor-Exit traffic     |
|ISP                |Hetzner Cloud              |Commercial hosting provider      |
|Attack Port        |22 (SSH)                   |Standard SSH service port        |
|Usernames Attempted|root, admin, ubuntu        |Common default credentials       |

-----

## 4. Detection Details

### 4.1 Detection Method

Automated detection via PhilSIEM — a custom Python SIEM integrated with ELK Stack.

### 4.2 Detection Rule Triggered

```
Rule: BRUTE_FORCE_DETECTED
Condition: 3+ failed SSH password attempts within 10 minutes
Severity: CRITICAL
Alert: Telegram mobile notification
Response time: < 3 seconds
```

### 4.3 Log Evidence

```
09:14:22 auth CRITICAL [BRUTE_FORCE] Failed password for root from 185.220.101.42 port 22 ssh2
09:14:25 auth CRITICAL [BRUTE_FORCE] Failed password for admin from 185.220.101.42 port 4821 ssh2
09:14:31 auth CRITICAL [BRUTE_FORCE] Failed password for ubuntu from 185.220.101.42 port 52341 ssh2
```

### 4.4 Kibana Dashboard Evidence

Events visible in PhilSIEM Kibana dashboard under index: philsiem-logs
Threat breakdown confirmed: BRUTE_FORCE category — CRITICAL severity

-----

## 5. Threat Intelligence Investigation

### 5.1 AbuseIPDB Analysis

|Field           |Result                         |
|----------------|-------------------------------|
|IP              |185.220.101.42                 |
|Reports         |6,656 global reports           |
|Abuse Confidence|82%                            |
|Type            |Tor Exit Node                  |
|Country         |Germany (Berlin)               |
|ISP             |Network for Tor-Exit traffic   |
|First Reported  |December 2020                  |
|Last Active     |Active at time of investigation|

### 5.2 Key Finding — Tor Anonymisation

The use of a Tor exit node indicates the attacker was deliberately masking their true geographic origin. The real attacker could be located anywhere in the world. This is a common technique used by:

- Organised cybercriminal groups
- Nation state actors
- Automated botnet operators

The entire 185.220.101.x subnet is operated as dedicated Tor exit infrastructure and appears on multiple global threat intelligence blacklists including Spamhaus ZEN and Barracuda.

### 5.3 Threat Assessment

```
Classification : MALICIOUS — CONFIRMED
Threat Level  : HIGH
Actor Type    : Unknown — identity concealed via Tor
Motivation    : Credential theft / Initial access
Sophistication: Medium — use of anonymisation infrastructure
```

-----

## 6. Impact Assessment

|Category       |Impact|Notes                        |
|---------------|------|-----------------------------|
|Confidentiality|None  |No credentials compromised   |
|Integrity      |None  |No system modifications      |
|Availability   |None  |Services remained operational|
|Data Loss      |None  |No data exfiltrated          |

**Overall Impact: LOW** — Attack detected and blocked before any compromise occurred.

-----

## 7. Response Actions Taken

|Action                         |Status    |Notes                            |
|-------------------------------|----------|---------------------------------|
|Automated detection triggered  |✅ Complete|PhilSIEM BRUTE_FORCE rule        |
|Mobile alert sent              |✅ Complete|Telegram notification < 3 seconds|
|Kibana investigation           |✅ Complete|Events confirmed in dashboard    |
|Threat intel lookup — AbuseIPDB|✅ Complete|IP confirmed malicious           |
|Threat intel lookup — Shodan   |✅ Complete|Network profile confirmed        |
|IP blocked at firewall         |✅ Complete|Rule added                       |
|Incident documented            |✅ Complete|This report                      |
|IOCs recorded                  |✅ Complete|See Section 4.4                  |

-----

## 8. Root Cause Analysis

The attack targeted standard SSH port 22 using common default credentials. The attacker used Tor to anonymise their origin — a well documented technique to evade IP-based blocking and attribution.

The attack was detected immediately due to the automated BRUTE_FORCE detection rule in PhilSIEM which monitors for multiple failed authentication attempts within a defined time window.

-----

## 9. Recommendations

### Immediate

- ✅ Block 185.220.101.42 and surrounding /24 subnet
- ✅ Consider blocking all known Tor exit node ranges
- Review SSH configuration — disable root login if not required
- Implement SSH key-based authentication instead of passwords

### Short Term

- Change SSH port from 22 to non-standard port to reduce automated scanning
- Implement fail2ban to automatically block IPs after failed attempts
- Add GeoIP filtering to block SSH access from high-risk countries

### Long Term

- Deploy honeypot to capture and analyse attacker TTPs in detail
- Integrate threat intelligence feeds to automatically block known malicious IPs
- Implement multi-factor authentication for all remote access

-----

## 10. Lessons Learned

|Learning                               |Action                                               |
|---------------------------------------|-----------------------------------------------------|
|Automated detection worked effectively |Maintain and expand detection rules                  |
|Tor exit nodes require special handling|Add Tor exit node blocklist to firewall              |
|Mobile alerting enabled rapid response |Expand alert coverage to additional threat types     |
|Open source threat intel sufficient    |Continue using AbuseIPDB and Shodan for investigation|

-----

## 11. MITRE ATT&CK Coverage

```
Initial Access          ████████░░  T1110.001 Brute Force
Defence Evasion         ████████░░  T1090.003 Proxy/Tor
Credential Access       ████████░░  T1110 Credential Brute Force
Discovery               ░░░░░░░░░░  Not observed
Lateral Movement        ░░░░░░░░░░  Not observed — blocked
```

-----

## 12. Conclusion

The brute force attack from Tor exit node 185.220.101.42 was detected automatically by PhilSIEM within 3 seconds of the first malicious event. Threat intelligence investigation confirmed the IP as a known malicious actor with thousands of global reports. The attack was contained with no impact to systems or data.

This incident demonstrates the effectiveness of automated SIEM detection combined with open source threat intelligence investigation — the core workflow of a SOC analyst.

-----

*Report prepared by: Philip O’Malley*
*PhilSIEM Home SOC Lab | Breaking Into Cyber 🛡️*
*philsiem.com | github.com/Shadowport1609/PhilSIEM*
*Breaking Into Cyber — so the hackers can’t.*

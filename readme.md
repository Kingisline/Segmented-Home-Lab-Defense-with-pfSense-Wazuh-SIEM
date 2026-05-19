# Enterprise Edge Security: Segmented Home Lab Defense with pfSense & Wazuh SIEM

[![Platform: pfSense](https://img.shields.io/badge/Firewall-pfSense%20CE-orange.svg)](https://www.pfsense.org/)
[![SIEM: Wazuh](https://img.shields.io/badge/SIEM-Wazuh%20v4.x-blueviolet.svg)](https://wazuh.com/)
[![Network Security](https://img.shields.io/badge/Security-VLAN%20Segmentation-green.svg)]()

A production-ready implementation of an enterprise-grade edge routing and defense architecture. This project details the deployment of a dedicated **pfSense** firewall to isolate untrusted IoT endpoints (such as ESP8266/ESP32 microcontrollers) from high-value infrastructure (Ubuntu servers, production workstations) using strict **802.1Q VLAN segmentation** and firewall state tracking. 

To complete the security lifecycle, perimeter and internal firewall logs are streamed natively via **Syslog** into a centralized **Wazuh SIEM** instance for real-time threat detection and anomaly monitoring.

---

## 🏗️ Architecture & Traffic Flow

The network topology leverages physical boundary controls and logical subnets to enforce a Zero-Trust stance within the local environment.



```text
       [ Internet / ISP Modem ]
                  │
                  ▼ (WAN Interface)
         ┌─────────────────┐
         │  pfSense Edge   │ ──(Remote Syslog / Port 514)──> [ Wazuh SIEM Server ]
         │    Firewall     │                                   (Ubuntu Core Node)
         └─────────────────┘
           │             │
           ▼ (LAN)       ▼ (VLAN 20)
     [ Trusted Zone ]   [ Untrusted IoT Zone ]
     ├── Windows Workstation   ├── ESP8266 Smart Relays
     └── Ubuntu Home Server    └── Commodity Smart Devices
```

## 🚀 Key Implementation Features
- Hardware-Level Perimeter Control: Deployment of FreeBSD-based pfSense software acting as the primary gateway router, replacing insecure ISP consumer hardware.

- Network Micro-Segmentation: Separation of the network topology into cryptographically distinct zones using 802.1Q VLAN tagging (Trusted LAN vs. Untrusted IoT Subnet).

- Zero-Trust Firewall Matrix: Top-down firewall rulesets implementing default-deny postures for IoT infrastructure, strictly limiting inter-VLAN lateral traversal.

- Centralized Telemetry Pipeline: Configuration of a remote Syslog pipeline transferring firewall block logs over local/overlay interfaces directly into the SIEM layer for behavioral monitoring.

## 🛠️ Network Engineering Specifications
1. VLAN Subnet Mapping
| Zone Name|Interface / VLAN ID|Subnet Range|Security|Posture|Target Devices|
|LAN|Physical (Native)|192.168.1.1/24|Trusted|Workstations, Wazuh Node, Servers|
|IoT_Network|VLAN 20|192.168.20.1/24|Untrusted / Isolated|ESP8266 Node|

2. Firewall Rule Matrix (IoT_Network Interface)
Rules are parsed sequentially from top to bottom. Lateral traffic to the secure LAN is strictly dropped before internet access is authorized.

    1. Rule 1 (Pass): Source: IoT_Network Net ──> Destination: Ubuntu_Server_IP (Ports: 8123 Home Assistant / 6052 ESPHome)

    - Purpose: Allows microcontrollers to securely report state metrics and ingest OTA updates via explicit paths.

    2. Rule 2 (Deny): Source: IoT_Network Net ──> Destination: LAN Net (Any Port)

    - Purpose: Stops lateral movement. If an IoT node is compromised, the attacker cannot pivot to production assets or storage arrays.

    3. Rule 3 (Pass): Source: IoT_Network Net ──> Destination: Any (Any Port)

    - Purpose: Permits localized internet routing for NTP time synchronization and necessary cloud infrastructure handshakes.


## 📦 Deployment & Integration Manual
Phase 1: Edge Router Deployment
    1. Download the pfSense Community Edition Architecture (AMD64) installer image.

    2. Flash the bare-metal image onto target storage utilizing an imaging utility (e.g., Rufus / BalenaEtcher).

    3. Boot the appliance, run through the hardware setup interface, and assign explicit physical NIC allocations to the WAN and LAN interfaces.

    4. Access the administrative web application dashboard at https://192.168.1.1 to execute downstream configuration profiles.

Phase 2: VLAN Setup & Interface Assignment
    1. Navigate to Interfaces ──> Assignments ──> VLANs.

    2. Create a new tag matching VLAN ID 20, mapped against your physical LAN network adapter parent interface.

    3. Under Interfaces ──> Assignments, enable the newly initialized interface, name it IoT_Network, and configure a Static IPv4 address configuration of 192.168.20.1/24.

    4. Spin up the integrated DHCP Server component for the newly targeted zone to lease dynamic allocations within the 192.168.20.100 - 192.168.20.200 scope.

Phase 3: SIEM Log Forwarding
    1. Within the pfSense configuration dashboard, access Status ──> System Logs ──> Settings.

    2. Scroll to the Remote Log Options panel and verify the Enable Remote Logging toggle is checked.

    3. Assign the destination server parameter to point directly towards your secure SIEM node IP addresses utilizing port 514:
```
    [YOUR_WAZUH_SERVER_IP]:514
```
    4. Confirm operational parity on your Wazuh dashboard by filtering events matching the pfSense program/process tags (filter: programName: filterlog).


## 📊 Security Validation & Threat Mockups
Threat Scenario: Lateral Network Scanning
    - Simulation: Compromised an ESP8266 controller on the IoT subnet and ran a network reconnaissance routine (nmap -sS 192.168.1.0/24) targeting the internal servers.

    - Defensive Action: The traffic matches Rule 2 of the IoT_Network firewall ruleset. pfSense blocks the ingress connection attempts.

    - SIEM Alert: The dropping actions generate a storm of firewall log entries forwarded to the Wazuh core. Wazuh matches the signatures against active network-scan rulesets, raising a high-severity alert on the centralized operations dashboard.

## 📜 License
This architecture blueprint and configuration repository is open-source software licensed under the MIT License.

### 💡 Portfolio Tweaks Before Staging Live
1. **Sanitize Data:** If you choose to display screenshot examples of your real dashboards later on, obscure your public ISP IP ranges or precise Tailscale credentials. 

2. **Add a Directory structure:** If you keep backup configuration files of your pfSense rules (like an exported `.xml` config) or custom script components, organize them inside a `/config` folder in the root directory to complement this documentation.
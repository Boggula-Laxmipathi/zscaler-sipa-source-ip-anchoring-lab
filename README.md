# zscaler-sipa-source-ip-anchoring-lab

# Securing SaaS & Legacy Access via Zscaler Source IP Anchoring (SIPA) & App Connector

A hands-on implementation where I configured **Source IP Anchoring (SIPA)** using **Zscaler Internet Access (ZIA)**, **Zscaler Private Access (ZPA)**, and dedicated **ZPA App Connectors** deployed on an isolated AWS VPC to route specific SaaS and cloud-hosted application traffic through a fixed corporate egress IP.

---

## 📌 Architecture & Traffic Flow

```text
+---------------------------------------------------------------------------------------------------------+
|                                              SIPA WORKFLOW                                              |
|                                                                                                         |
|  [ User / Endpoint ]                                                                                    |
|          |                                                                                              |
|          v (Zscaler Client Connector)                                                                   |
|  +-------------------------------+                                                                      |
|  |     Zscaler ZIA Cloud         | ---> Evaluates URL / Cloud App Policy (SIPA Forwarding Triggered)     |
|  +---------------+---------------+                                                                      |
|                  |                                                                                      |
|                  v (Internal Broker Forwarding)                                                         |
|  +-------------------------------+                                                                      |
|  |     Zscaler ZPA Cloud         | ---> Micro-tunnels traffic to dedicated App Connector Group          |
|  +---------------+---------------+                                                                      |
|                  | (TLS 443 Outbound Stream)                                                            |
|                  v                                                                                      |
|  +---------------------------------------------------------------------------------------------------+  |
|  |                                            AMAZON VPC                                             |  |
|  |                                                                                                   |  |
|  |  +---------------------------------------------------------------------------------------------+  |  |
|  |  |                                 Private Subnet (Connector Tier)                             |  |  |
|  |  |                                                                                             |  |  |
|  |  |   +------------------------------------+           +-------------------------------------+  |  |  |
|  |  |   |       EC2: ZPA App Connector       | --------> |       AWS NAT Gateway / EIP         |  |  |  |
|  |  |   |    (Dedicated to SIPA Workloads)   |           |    • Fixed Public IP: 203.0.113.50  |  |  |  |
|  |  |   +------------------------------------+           +------------------+------------------+  |  |  |
|  |  +-----------------------------------------------------------------------|---------------------+  |  |
|  +--------------------------------------------------------------------------|------------------------+  |
|                                                                             |                           |
|                                                                             v                           |
|                                                           +-----------------------------------+         |
|                                                           | External / Vendor Hosted Service  |         |
|                                                           | (IP Allowlist: 203.0.113.50 Only) |         |
|                                                           +-----------------------------------+         |
+---------------------------------------------------------------------------------------------------------+

```
### Core Architecture Logic

Deterministic Source Egress: Traffic to sensitive cloud services (e.g., banking portals, vendor platforms, restricted partner consoles) egresses strictly from the trusted corporate Elastic IP (203.0.113.50).
Cross-Cloud Chaining (ZIA to ZPA): Forwarding Control policies in ZIA redirect matching web categories to a dedicated ZPA Server Group / App Connector Group.
No Direct Internet Bypass: Users accessing anchored applications cannot bypass location/IP restrictions, even when roaming or working off-network.
 What I Built & Configured
AWS VPC Infrastructure: Configured an isolated AWS VPC hosting the ZPA App Connector in a private subnet with outbound routing mapped through a dedicated AWS Elastic IP (EIP) via NAT Gateway.
App Connector Provisioning: Deployed the ZPA App Connector service on Linux using signed provisioning keys and assigned it to a dedicated SIPA App Connector Group.
ZPA Configuration for SIPA:
Defined an Application Segment targeting the anchored external domain (e.g., secure.vendor-portal.corp on ports 80, 443).
Created a dedicated Server Group with Dynamic Discovery enabled to allow the App Connector to resolve and route traffic to the external destination.
ZIA Forwarding & Policy Setup:
Configured Source IP Anchoring Forwarding Control in the ZIA Admin Portal, chaining matching traffic to the mapped ZPA Application Segment.
Applied granular URL Filtering & Cloud App Policies ensuring inspection before anchoring.
Identity & Access Verification: Ensured user SAML authentication checks were satisfied prior to initiating SIPA tunnel creation.
### Practical Implementation Steps
1. Dedicated SIPA App Connector Deployment (AWS Private Subnet)
# Install App Connector on Linux instance
sudo yum install -y zpa-connector

# Stop service before setting up the provisioning key
sudo systemctl stop zpa-connector

# Apply SIPA-specific provisioning key from Zscaler Admin Console
sudo touch /opt/zscaler/var/provision_key
sudo chmod 600 /opt/zscaler/var/provision_key
echo "PASTE_SIPA_PROVISIONING_KEY_HERE" | sudo tee /opt/zscaler/var/provision_key

# Enable and start the App Connector
sudo systemctl daemon-reload
sudo systemctl enable --now zpa-connector

# Check active service status and outbound tunnel connection
sudo systemctl status zpa-connector
tail -f /opt/zscaler/var/log/zpa-connector/zpa-connector.log

### 2. Zscaler Configuration Matrix

ComponentConfiguration ObjectApplied Parameters / Logic
ZPA Connector GroupAWS-SIPA-Connector-GroupDedicated connector pool bound to AWS VPC NAT Gateway
ZPA Server GroupSIPA-External-Dest-GroupDynamic Discovery: Enabled, mapped to SIPA App Connectors
ZPA Application SegmentSIPA-Anchored-Vendor-AppDomain: secure.vendor-portal.corp, Ports: TCP 80, 443, Source IP Anchoring: Enabled
ZIA Forwarding RuleSIPA-Egress-Forwarding-RuleMatch: Destination Domain/Category | Forward to: SIPA-Anchored-Vendor-App
ZIA Cloud PolicySecure-Vendor-Access-PolicyRequire SAML Auth, apply SSL Inspection, enforce allowlist

### Testing & Verification

Test 1: Source IP Verification via Anchored Route
# Execute curl through Zscaler Client Connector session to verify egress IP matches AWS Elastic IP
curl -s [https://ifconfig.me](https://ifconfig.me)
# Expected Output: 203.0.113.50 (Corporate AWS NAT EIP, not local ISP or ZIA Public Node)
Test 2: Anchored Target Connectivity (Expected: HTTP 200 via SIPA Tunnel)
curl -I [https://secure.vendor-portal.corp](https://secure.vendor-portal.corp)
Test 3: Connector NAT Gateway Connection State
# Verify live outbound proxy connections on the App Connector
ss -antp | grep ':443\|:80'

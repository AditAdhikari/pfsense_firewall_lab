# pfSense Home Lab: Network Segmentation and Firewall Rule Configuration

Virtual lab built with Oracle VirtualBox and pfSense, separating a trusted admin (LAN) network from an untrusted guest network[cite: 1].

## 1. Objective

This lab documents the design, configuration, and testing of a segmented home network using pfSense as a virtual firewall/router inside Oracle VirtualBox[cite: 1]. The goal was to:
* Separate an administrative (trusted) network from a guest (untrusted) network[cite: 1].
* Allow both networks to reach the internet[cite: 1].
* Enforce firewall rules so guest devices can browse the internet but cannot reach the pfSense management interface or devices on the admin (LAN) network[cite: 1].

## 2. Environment and Tools Used

* **Hypervisor:** Oracle VM VirtualBox[cite: 1]
* **Firewall / Router:** pfSense 2.8.1-RELEASE (FreeBSD, amd64), hostname `pfSense.home.arpa`[cite: 1]
* **Admin / LAN client:** Linux Mint (Ubuntu-based)[cite: 1]
* **Guest client:** Kali Linux[cite: 1]
* *Note:* An additional VM (Metasploit) is present in the VirtualBox inventory but was not used in this segment of the lab[cite: 1].

## 3. Network Topology

pfSense was configured with three virtual network adapters, each attached to a different VirtualBox network type, giving it three legs: WAN, LAN, and GUEST[cite: 1].

| Interface | VirtualBox Network | Network Name | IP Address / Subnet | Connected VM |
| :--- | :--- | :--- | :--- | :--- |
| **WAN (em0)**[cite: 1] | NAT Network[cite: 1] | NatNetwork[cite: 1] | 10.0.2.8/24 (DHCP)[cite: 1] | pfSense only[cite: 1] |
| **LAN (em1)**[cite: 1] | Internal Network[cite: 1] | intnet[cite: 1] | 10.0.0.1/24 (static)[cite: 1] | linux-mint[cite: 1] |
| **GUEST (em2 / opt1)**[cite: 1] | Internal Network[cite: 1] | guest[cite: 1] | 192.168.50.1/24 (static)[cite: 1] | kali_linux[cite: 1] |

Because "intnet" and "guest" are VirtualBox Internal Networks, the Linux Mint and Kali VMs can only communicate with pfSense (or other VMs on the same internal network) — never directly with each other or the host[cite: 1]. This forces all traffic between the two client VMs to pass through pfSense, where it can be inspected and filtered[cite: 1].

## 4. Virtual Machine Configuration

| VM Name | Role | Memory / CPUs | Disk | Network Adapter(s) |
| :--- | :--- | :--- | :--- | :--- |
| **pfsense**[cite: 1] | Firewall / Router[cite: 1] | 2048 MB / 2 vCPU[cite: 1] | 20.84 GB (IDE)[cite: 1] | NAT Network + Internal "intnet" + Internal "guest"[cite: 1] |
| **linux-mint**[cite: 1] | Admin / LAN client[cite: 1] | 3091 MB / 3 vCPU[cite: 1] | 25.00 GB (SATA)[cite: 1] | Internal "intnet"[cite: 1] |
| **kali_linux**[cite: 1] | Guest client[cite: 1] | 4096 MB / 4 vCPU[cite: 1] | 40.08 GB (SATA)[cite: 1] | Internal "guest"[cite: 1] |

## 5. pfSense Interface Assignment

On first boot, the pfSense console menu was used to assign and confirm the three interfaces[cite: 1]:
* **WAN** -> `em0` -> v4/DHCP4: `10.0.2.8/24`[cite: 1]
* **LAN** -> `em1` -> v4: `10.0.0.1/24`[cite: 1]
* **GUEST (opt1)** -> `em2` -> v4: `192.168.50.1/24`[cite: 1]

## 6. NAT Configuration (Internet Access)

Path: **Firewall > NAT > Outbound**[cite: 1]. The Outbound NAT mode was left on "Automatic outbound NAT rule generation"[cite: 1]. pfSense automatically created rules that translate traffic from both internal subnets — `10.0.0.0/24` (LAN) and `192.168.50.0/24` (GUEST) — to the WAN address before it leaves through `em0`[cite: 1]. This single NAT configuration is what lets both the admin and guest networks reach the public internet through one WAN connection[cite: 1].

## 7. Firewall Rules on the GUEST Interface (Segmentation Logic)

Path: **Firewall > Rules > GUEST**[cite: 1]. Four rules were added, evaluated top to bottom[cite: 1]:

| # | Action | Source -> Destination | Purpose |
| :---: | :--- | :--- | :--- |
| **1**[cite: 1] | Pass (TCP/UDP, port 53)[cite: 1] | GUEST subnets -> This Firewall[cite: 1] | Allow guests to use pfSense DNS[cite: 1] |
| **2**[cite: 1] | Pass (any)[cite: 1] | GUEST subnets -> any[cite: 1] | Allow guest internet browsing[cite: 1] |
| **3**[cite: 1] | Block[cite: 1] | GUEST subnets -> This Firewall[cite: 1] | Prevent guests from opening the pfSense dashboard[cite: 1] |
| **4**[cite: 1] | Block[cite: 1] | GUEST subnets -> LAN subnets[cite: 1] | Prevent guests from accessing the admin LAN[cite: 1] |

pfSense evaluates rules on an interface in order, top to bottom[cite: 1]. Because the DNS pass rule and general browsing pass rule sit above the block rules, guest devices keep DNS resolution and internet access while still being denied access to the firewall's own web interface and to the LAN subnet[cite: 1].

## 8. Validation and Testing

### 8.1 Admin (LAN) access
From `linux-mint`, the pfSense web GUI was reached at `http://10.0.0.1` over the LAN interface, confirming the admin machine has management access to the firewall[cite: 1]. A ping test from `linux-mint`'s terminal to `google.com` completed with 0% packet loss, confirming full internet connectivity for the admin network through pfSense's WAN/NAT[cite: 1]. 

The pfSense console log also recorded a successful admin GUI login from `10.0.0.52`, which is `linux-mint`'s DHCP-leased LAN address — corroborating that management access originates from the LAN side[cite: 1].

### 8.2 Guest (Kali) access and isolation
From `kali_linux`, three tests were run[cite: 1]:
* `ping google.com` -> 0% packet loss -> confirms the guest internet browsing rule is working[cite: 1].
* `ping 10.0.0.52` (`linux-mint`'s LAN address) -> 100% packet loss -> confirms the "block GUEST -> LAN" rule is working; the guest machine cannot reach the admin machine[cite: 1].
* `ping 10.0.0.1` (pfSense's LAN interface) -> 100% packet loss -> confirms the "block GUEST -> This Firewall" rule is working; the guest machine cannot reach the firewall or its dashboard[cite: 1].

## 9. Summary of Access Control

| From | To | Result | Enforced by |
| :--- | :--- | :--- | :--- |
| **GUEST (Kali)**[cite: 1] | Internet[cite: 1] | Allowed[cite: 1] | GUEST rule 2 + automatic outbound NAT[cite: 1] |
| **GUEST (Kali)**[cite: 1] | pfSense DNS (port 53)[cite: 1] | Allowed[cite: 1] | GUEST rule 1[cite: 1] |
| **GUEST (Kali)**[cite: 1] | pfSense web GUI / firewall itself[cite: 1] | Blocked[cite: 1] | GUEST rule 3[cite: 1] |
| **GUEST (Kali)**[cite: 1] | LAN (`linux-mint`)[cite: 1] | Blocked[cite: 1] | GUEST rule 4[cite: 1] |
| **LAN (`linux-mint`)**[cite: 1] | Internet[cite: 1] | Allowed[cite: 1] | Default LAN rules + automatic outbound NAT[cite: 1] |
| **LAN (`linux-mint`)**[cite: 1] | pfSense web GUI[cite: 1] | Allowed[cite: 1] | Default LAN rules (management access)[cite: 1] |

## 10. Conclusion

This lab set up a three-legged pfSense firewall in VirtualBox: a WAN leg on a VirtualBox NAT Network for internet access, a trusted LAN leg (Internal Network "intnet") for administration, and an untrusted GUEST leg (Internal Network "guest") for an isolated client[cite: 1]. Automatic outbound NAT gave both internal networks internet access, while explicit firewall rules on the GUEST interface restricted guest traffic to DNS and general internet access only — blocking access to the pfSense management interface and to devices on the LAN[cite: 1]. Ping tests from both the admin (Linux Mint) and guest (Kali) machines confirmed the rules behaved as intended[cite: 1].

# DOWNLOAD THE DOCX FILE FOR FULL REPORT WITH IMAGES.
   pfsense_lab_report.docx

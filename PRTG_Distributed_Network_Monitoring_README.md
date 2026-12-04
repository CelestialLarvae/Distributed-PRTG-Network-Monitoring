# Distributed Network Monitoring Across Segmented VLANs Using PRTG, SNMPv2c, and WireGuard

![Networking](https://img.shields.io/badge/Networking-VLAN%20%7C%20TCP%2FIP-blue)
![Monitoring](https://img.shields.io/badge/Monitoring-PRTG-orange)
![Linux](https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Raspberry%20Pi-green)
![Security](https://img.shields.io/badge/Security-iptables%20%7C%20WireGuard-red)
![SNMP](https://img.shields.io/badge/Protocol-SNMPv2c-purple)
![Status](https://img.shields.io/badge/Status-Integration%20Testing-yellow)

## 1. Project Overview

This project focuses on designing, implementing, and troubleshooting a distributed network monitoring infrastructure within a segmented residential network using enterprise networking and systems administration principles.

The primary objective was to deploy a Paessler PRTG Core Server within a dedicated server network, configure SNMPv2c monitoring of a Raspberry Pi running Pi-hole, and implement a remote monitoring probe within a virtual machine to provide visibility into the primary home network.

The existing network architecture incorporated multiple IPv4 subnets, VLAN segmentation, an ASUS router, and a WireGuard VPN. These components introduced routing, firewall, and application-layer challenges that required systematic troubleshooting to establish communication between the monitoring infrastructure and monitored devices.

Rather than removing network segmentation or broadly disabling firewall protections, this project focused on establishing controlled communication through destination-specific routing, granular firewall rules, and persistent network configurations.

### Project Objectives

- Deploy a centralized PRTG Core Server on a Windows server.
- Implement SNMPv2c monitoring of a Linux-based Pi-hole device.
- Deploy a remote monitoring probe within a virtual machine.
- Monitor devices on a separate residential network segment.
- Maintain network isolation while permitting authorized monitoring traffic.
- Diagnose inter-subnet connectivity and routing failures.
- Identify and resolve WireGuard-related routing conflicts.
- Implement least-privilege firewall rules using iptables.
- Automate the restoration of custom routing and firewall configurations.
- Troubleshoot application-layer connectivity after establishing TCP reachability.
- Document infrastructure configuration and troubleshooting procedures.

---

## 2. Technical Skills Demonstrated

| Category | Technologies and Skills |
|---|---|
| Network Engineering | IPv4 addressing, subnetting, VLAN segmentation, inter-subnet routing |
| Routing | Static routes, policy-based routing, longest prefix matching, routing tables |
| Network Security | Stateful firewalls, ACL concepts, least-privilege access, iptables |
| VPN Technologies | WireGuard, VPN routing, split tunneling, tunnel interfaces |
| Network Monitoring | PRTG Network Monitor, distributed monitoring, SNMP polling |
| Networking Protocols | TCP/IP, UDP, ICMP, SNMPv2c, DNS |
| Linux Administration | Ubuntu, Raspberry Pi OS, APT, systemd, Bash |
| Windows Administration | PRTG Core Server, PowerShell, Windows Defender Firewall |
| Virtualization | Virtual machine deployment, virtual network interfaces |
| Automation | Persistent firewall rules, startup scripts, configuration management |
| Troubleshooting | OSI model methodology, route inspection, port testing, log analysis |
| Documentation | Network topology, traffic flow analysis, technical runbooks |

---

## 3. Network Architecture

The network was designed to maintain separation between the primary residential network and the server infrastructure while allowing authorized monitoring traffic to traverse network boundaries.

### Network Addressing

| Device or Network | IP Address / Subnet | Purpose |
|---|---|---|
| Primary residential network | 192.168.50.0/24 | Primary home devices |
| ASUS router | 192.168.50.1 | Routing and firewall management |
| Server network | 192.168.52.0/24 | Segmented server infrastructure |
| PRTG Core Server | 192.168.52.57 | Centralized network monitoring |
| Remote probe VM | 192.168.100.203 | Distributed monitoring |
| WireGuard interface | wgc1 | VPN tunnel interface |
| WireGuard-related address | 100.64.0.7 | Observed in VPN routing table |
| Raspberry Pi / Pi-hole | Address omitted | DNS filtering and SNMP monitoring |

The remote probe VM was observed using an address within the 192.168.100.0/24 address range. Its precise virtual networking mode and relationship to the primary residential network should be documented separately.

### Logical Network Topology

```mermaid
flowchart TB
    subgraph HOME["Primary Home Network - 192.168.50.0/24"]
        CLIENTS["Residential Network Devices"]
        PI["Raspberry Pi / Pi-hole"]
    end

    subgraph PROBE["Remote Monitoring Environment"]
        VM["Remote Probe VM\n192.168.100.203"]
    end

    ROUTER["ASUS Router\n192.168.50.1\nRouting / Firewall"]

    WG["WireGuard VPN\nInterface: wgc1"]

    subgraph SERVER["Server Network - 192.168.52.0/24"]
        CORE["Windows PRTG Core Server\n192.168.52.57"]
    end

    CLIENTS --- ROUTER
    PI --- ROUTER
    VM --- ROUTER
    ROUTER --- CORE
    ROUTER --- WG

    CORE -. "SNMPv2c Polling - UDP 161" .-> PI
    VM -. "Remote Probe Communication" .-> CORE
    VM -. "Network Monitoring" .-> CLIENTS
```

*Logical topology illustrating the intended monitoring architecture. Physical interfaces, VLAN IDs, hypervisor networking, and intermediate gateways are omitted.*


> **Implementation note:** The addressing values and configuration snippets in this README are retained from the project notes or presented as illustrative examples. Before reproducing the design, confirm the live interface addresses, VLAN gateways, route tables, firewall backend, and actual source IP observed by each SNMP agent. The final Windows Classic Probe deployment and the earlier Linux Multi-Platform Probe evaluation are separate deployment paths; do not combine their authentication or broker settings.

### Architectural Design Principles

The monitoring architecture was designed around several enterprise networking concepts:

- Centralized monitoring and alert management.
- Distributed data collection.
- Separation of network security zones.
- Controlled communication between subnets.
- Minimization of unnecessary firewall exposure.
- Resilience through persistent configuration.
- Independent verification of network and application connectivity.

---

## 4. Monitoring Communication and Protocols

The deployment required an understanding of how different monitoring protocols operate and how traffic traverses a segmented network.

| Protocol | Port | Transport | Purpose |
|---|---:|---|---|
| SNMPv2c | 161 | UDP | Polling monitored devices |
| SNMP Traps | 162 | UDP | Optional unsolicited notifications |
| PRTG Classic Remote Probe | 23560 | TCP | Probe-to-core communication |
| MQTT over TLS | 8883, commonly | TCP | Multi-platform probe broker communication |
| HTTPS | 443 | TCP | Secure web administration |
| DNS | 53 | TCP/UDP | DNS resolution and Pi-hole services |
| ICMP | N/A | IP protocol | Reachability and latency testing |
| WireGuard | Configurable | UDP | Encrypted VPN transport |

The distinction between the PRTG Classic Remote Probe and the Multi-Platform Probe is important. TCP port 23560 applies to classic probe communication, while Linux multi-platform probe deployments use a message broker architecture with additional configuration requirements.

The exact probe type determines the necessary firewall rules, authentication mechanism, and connectivity tests.

---

## 5. PRTG Core Server Deployment

The PRTG Core Server was deployed on a Windows-based system located within the segmented server network.

**Core Server IP:** `192.168.52.57`

The Core Server acts as the centralized management platform responsible for:

- Managing monitored devices and sensors.
- Receiving monitoring results from remote probes.
- Storing historical performance data.
- Generating alerts and notifications.
- Providing centralized network visibility.
- Presenting infrastructure health and availability dashboards.

### Centralized Monitoring Architecture

A distributed monitoring architecture reduces the need for the Core Server to directly initiate every monitoring connection across network boundaries.

Instead, remote probes can perform monitoring operations within their accessible network segments and forward collected results to the centralized monitoring infrastructure.

This design is applicable to enterprise environments containing branch offices, remote facilities, geographically distributed infrastructure, and segmented security zones.

---

## 6. Raspberry Pi and Pi-hole SNMPv2c Monitoring

A Raspberry Pi running Pi-hole was incorporated into the monitoring environment to provide visibility into the availability and performance of a critical network service.

Pi-hole provides network-wide DNS filtering and is an important infrastructure dependency for devices using it as their DNS resolver.

Monitoring the underlying operating system allows administrators to identify resource utilization issues, connectivity failures, and potential service degradation.

### SNMP Architecture

SNMP uses a manager-agent communication model.

- The PRTG monitoring system acts as the SNMP manager.
- The Raspberry Pi runs an SNMP agent.
- The manager sends SNMP requests to UDP port 161.
- The agent returns requested management information.
- Object Identifiers (OIDs) identify individual monitoring metrics.

SNMP polling is initiated by the monitoring system rather than continuously pushed by the Raspberry Pi.

### Installing the SNMP Agent

The following represents a reproducible Net-SNMP configuration for a Debian-based Raspberry Pi operating system.

```bash
sudo apt update
sudo apt install snmp snmpd -y
```

The SNMP daemon provides access to system management information through the SNMP protocol.

The SNMP configuration file can be edited using:

```bash
sudo nano /etc/snmp/snmpd.conf
```

Example configuration:

```conf
agentAddress udp:161

rocommunity REPLACE_WITH_COMMUNITY 192.168.52.57/32

sysLocation Home Network
sysContact Network Administrator
```

This configuration illustrates restricting SNMP read-only access to the authorized monitoring server.

If SNMP polling is performed by a remote probe instead, the authorized source address must correspond to the probe's actual source IP.

The service can then be restarted and enabled:

```bash
sudo systemctl restart snmpd
sudo systemctl enable snmpd
sudo systemctl status snmpd
```

Verify that the SNMP agent is listening:

```bash
sudo ss -lunp | grep ':161'
```

### SNMP Connectivity Validation

An SNMP walk provides application-layer verification that the agent is responding to authorized requests.

```bash
snmpwalk -v2c \
  -c REPLACE_WITH_COMMUNITY \
  PIHOLE_IP \
  1.3.6.1.2.1.1
```

This queries the standard SNMP system information subtree.

Successful SNMP responses validate several components simultaneously:

1. IP reachability.
2. UDP communication.
3. Firewall permissions.
4. SNMP agent availability.
5. Community string authentication.
6. SNMP application-layer functionality.

### Potential PRTG Sensors

| Sensor | Monitoring Purpose |
|---|---|
| Ping | Device availability and latency |
| SNMP System Uptime | Operating system availability |
| SNMP CPU Load | Processor utilization |
| SNMP Memory | Memory consumption |
| SNMP Disk Free | Storage capacity |
| SNMP Traffic | Network interface utilization |
| DNS | DNS resolution availability |
| HTTP Advanced | Pi-hole web interface availability |

Pi-hole-specific statistics, such as blocked queries and DNS query volume, may require additional API integration or custom sensors.

### SNMP Security Considerations

SNMPv2c uses community strings without encryption.

To mitigate this limitation, the monitoring design incorporates:

- Read-only community access.
- Source IP restrictions.
- Internal network segmentation.
- Restricted UDP port 161 access.
- Avoidance of public Internet exposure.
- Removal of credentials from public documentation.

A future improvement would be migrating to SNMPv3 with authentication and encryption.



### 6.1 Troubleshooting Raspberry Pi CPU and Performance Metrics

During sensor configuration, basic SNMP connectivity was working: an SNMP walk returned data from the Raspberry Pi, but the expected CPU metric was not available in PRTG. This distinction matters because a successful walk of the standard system subtree does not prove that every performance OID is implemented, exposed by the agent, or permitted by its access configuration.

The investigation focused on three separate layers:

1. **MIB translation:** MIB files map numeric OIDs to human-readable names. Missing MIB files can make symbolic OID names unavailable to command-line tools, but their absence does not, by itself, prevent the SNMP agent from returning data for a numeric OID.
2. **Agent implementation:** The installed Net-SNMP agent and its available extensions determine which metrics can be returned.
3. **SNMP access control:** The `snmpd.conf` view and community restrictions determine which OID subtrees the requesting manager is allowed to read.

The Raspberry Pi OS installation did not initially have the MIB translation files needed for convenient symbolic OID lookup. A MIB downloader package was installed to add the available MIB definitions. Package availability depends on the Raspberry Pi OS release and configured repositories; on some Debian-derived systems the package is named `snmp-mibs-downloader`.

For example, after installing available MIB definitions, verify whether the local Net-SNMP configuration permits loading them. Some distributions disable loading all MIBs by default because of licensing or packaging considerations. Numeric OIDs can still be queried regardless of whether symbolic translation is enabled.

### 6.2 Inspecting the OIDs Exposed by the Agent

Use numeric OIDs to separate agent functionality from MIB-name translation:

```bash
snmpwalk -v2c -c REPLACE_WITH_COMMUNITY PIHOLE_IP 1.3.6.1.4.1.2021
```

The UCD-SNMP/Net-SNMP subtree commonly exposes host resources such as load, memory, and storage when the relevant agent extensions are available. The exact OIDs and returned values depend on the operating system and Net-SNMP build.

A useful comparison is to query both a standard system subtree and the host-resources or Net-SNMP subtrees:

```bash
snmpwalk -v2c -c REPLACE_WITH_COMMUNITY PIHOLE_IP 1.3.6.1.2.1.1
snmpwalk -v2c -c REPLACE_WITH_COMMUNITY PIHOLE_IP 1.3.6.1.2.1.25
snmpwalk -v2c -c REPLACE_WITH_COMMUNITY PIHOLE_IP 1.3.6.1.4.1.2021
```

If the standard system subtree works but a performance subtree returns an authorization error or no data, inspect the SNMP view and agent support rather than assuming that the network path is broken.

### 6.3 Reviewing the SNMP View and Access-Control List

Linux SNMP agents commonly use access-control directives to limit which OID branches a community can read. A community may be accepted while a requested OID is outside the permitted view.

The following is an illustrative read-only view. It must be adapted to the OIDs actually required by the sensors and to the source address from which PRTG sends its SNMP requests:

```conf
view prtgmonitor included .1.3.6.1.2.1.1
view prtgmonitor included .1.3.6.1.2.1.2
view prtgmonitor included .1.3.6.1.2.1.31
view prtgmonitor included .1.3.6.1.2.1.25
view prtgmonitor included .1.3.6.1.4.1.2021

rocommunity REPLACE_WITH_COMMUNITY ACTUAL_MONITORING_SOURCE_IP/32 -V prtgmonitor
```

Important configuration notes:

- Replace the community placeholder with a secret value; never publish the real community string.
- Replace `ACTUAL_MONITORING_SOURCE_IP` with the source IP visible to the Raspberry Pi. If PRTG polls through a remote probe, this may be the probe's address rather than the Core Server's address.
- Keep the community read-only.
- Include only the OID subtrees required by the selected sensors.
- Confirm that the view syntax and supported OIDs match the installed Net-SNMP version.

After editing the configuration, validate and restart the agent:

```bash
sudo snmpd -H
sudo systemctl restart snmpd
sudo systemctl status snmpd
```

Re-run the same numeric OID query from the actual monitoring source. This verifies the complete path from the manager to the agent and through the agent's access-control policy.

### 6.4 Distinguishing MIB Problems from OID Access Problems

| Symptom | Likely area to investigate |
|---|---|
| Numeric OID works, symbolic name does not | MIB loading or translation |
| Standard system OIDs work, performance OIDs fail | Agent implementation, extensions, or SNMP view |
| `No Such Object` or `No Such Instance` | Unsupported OID, unavailable metric, or incorrect OID |
| `AuthorizationError` or access denied | Community/view/ACL configuration |
| No response at all | Routing, firewall, community, agent listener, or source restriction |

This troubleshooting step demonstrated why SNMP should be tested with both numeric OIDs and the exact source address used by the monitoring application. MIB translation improves readability; it is not a substitute for an agent that implements the metric or an ACL that permits access.

### 6.5 SNMP Validation from the Remote Probe

If the remote probe is responsible for polling the Raspberry Pi, run the SNMP tests from that probe environment rather than only from the Core Server. This verifies the actual source address, route, and firewall path used in production.

```bash
snmpwalk -v2c -c REPLACE_WITH_COMMUNITY PIHOLE_IP 1.3.6.1.2.1.1
```

For a Windows-based probe, use an available SNMP utility or validate the UDP path with packet capture on the Raspberry Pi:

```bash
sudo tcpdump -ni any host PROBE_SOURCE_IP and udp port 161
```

A packet capture can establish whether requests arrive and whether responses leave the Pi. It does not by itself prove that PRTG is interpreting the returned OIDs as the intended sensor values.

### 6.6 Sensor Selection and OID Mapping

When adding an SNMP sensor in PRTG, verify the sensor's required OID and the data type it expects. A sensor that queries a CPU OID unsupported by the installed agent will not become functional simply because other SNMP sensors work.

Record the OID, returned value, units, and source agent for each custom or vendor-specific sensor. This makes later troubleshooting reproducible and prevents confusing MIB-name translation with metric availability.

### 6.7 SNMP Troubleshooting Outcome

The investigation identified two distinct configuration considerations: MIB definitions were needed for easier OID interpretation, and the Linux SNMP access-control configuration needed to expose the required performance OID branches to the authorized monitoring source. The SNMP walk success was retained as evidence that basic SNMP communication worked; CPU sensor availability required additional OID- and ACL-level validation.

### 6.8 Security Reminder

Do not broaden the SNMP view to the entire OID tree merely to make a sensor work. Add only the required subtrees, use a read-only community, and restrict it to the real monitoring source address. SNMPv2c does not encrypt the community string, so keep polling on trusted internal paths or migrate to SNMPv3.

### 6.9 Evidence to Capture

For a portfolio-ready record, capture sanitized examples of:

- A successful numeric `snmpwalk` of the system subtree.
- A successful query of the required performance OID.
- The relevant `snmpd.conf` view and read-only community directives, with the community redacted.
- The PRTG sensor showing the metric and its returned value.
- A packet capture showing UDP/161 request and response traffic, with private addresses anonymized if necessary.


---

## 7. Remote Probe Deployment

The remote probe was introduced to extend monitoring visibility beyond the server network.

The objective was to deploy a monitoring agent within a virtual machine capable of collecting network performance information from the primary residential network and forwarding the results to the centralized monitoring infrastructure.

**Observed Remote Probe VM IP:** `192.168.100.203`

**Core Server IP:** `192.168.52.57`

### Benefits of Distributed Monitoring

- Monitoring across isolated network segments.
- Reduced need for broad inter-VLAN firewall permissions.
- Local collection of network performance information.
- Centralized alerting and reporting.
- Improved scalability.
- Support for remote infrastructure.

### Linux Multi-Platform Probe Evaluation

The deployment process included evaluating the PRTG Multi-Platform Probe on Linux.

Installation was attempted using:

```bash
sudo apt-get install prtgmpprobe
```

This process introduced several package management and operating system compatibility challenges.

Unlike the Windows Classic Remote Probe, the Linux Multi-Platform Probe requires a compatible package, supported architecture, appropriate message broker configuration, and valid authentication credentials.

---

## 8. Troubleshooting: Linux Package Installation

### Issue 1 — Unable to Locate Package

During the Ubuntu installation process, APT returned:

```text
E: Unable to locate package prtgmpprobe
```

This indicated that the package was not available through the currently configured and successfully indexed repositories.

Potential causes included:

- Missing vendor repository.
- Incorrect repository configuration.
- Unsupported operating system release.
- Unsupported CPU architecture.
- Failed repository index updates.
- Incorrect package naming or distribution path.

### Diagnostic Methodology

Operating system information was inspected using:

```bash
cat /etc/os-release
```

CPU and package architecture can be verified using:

```bash
uname -m
dpkg --print-architecture
```

Configured repositories can be inspected using:

```bash
ls -la /etc/apt/sources.list.d/
```

```bash
grep -R -n . /etc/apt/sources.list.d/
```

Package availability can be investigated using:

```bash
sudo apt update
apt-cache policy prtgmpprobe
apt-cache search prtg
```

### Issue 2 — Ubuntu Release Compatibility

The Ubuntu installation identified its release codename as:

```text
VERSION_CODENAME=resolute
```

Repository configuration subsequently returned an HTTP 404 error.

This was consistent with an unavailable or incorrect repository path, potentially caused by the vendor not publishing packages for the specified Ubuntu release.

The troubleshooting process demonstrated that installing third-party software on Linux requires validating compatibility across several independent components:

- Operating system distribution.
- Distribution release.
- CPU architecture.
- Repository URL.
- Vendor support matrix.
- Package dependencies.

A repository returning HTTP 404 should not automatically be treated as a DNS or firewall failure. An HTTP response indicates that communication reached an HTTP service, although the requested resource was unavailable.

The appropriate remediation is to verify the vendor-supported operating system and repository configuration rather than blindly substituting another distribution codename.

### Issue 3 — Sudo Configuration Warning

During repository configuration, the following warning was encountered:

```text
unknown setting: 'logfile'
Defaults logfile=/var/log/sudo.log
```

This introduced a separate Linux configuration issue that needed to be distinguished from the PRTG package installation failure.

Recommended diagnostic commands include:

```bash
sudo visudo -c
```

```bash
sudo --version
```

The sudo configuration should be validated independently to determine whether the warning originates from unsupported syntax, an incompatible sudo implementation, or another configuration issue.

This reinforced the importance of distinguishing simultaneous system warnings from the primary application installation failure.

---

## 9. Troubleshooting: Raspberry Pi Architecture Compatibility

An additional deployment approach involved evaluating the Multi-Platform Probe on a Raspberry Pi running Raspberry Pi OS Trixie.

The environment reported:

```text
Kernel architecture: armv6l
Package architecture: armhf
Operating system: Raspberry Pi OS Trixie
```

A package download attempt returned a malformed URL error.

### Architecture Analysis

Although `armhf` identifies a 32-bit ARM hard-float package architecture, it does not guarantee that every package built for that architecture will execute on an ARMv6 processor.

A package may require:

- ARMv7 instructions.
- ARM64 hardware.
- Newer CPU capabilities.
- A different operating system release.
- Specific shared library versions.

A malformed download URL is a separate issue from CPU compatibility and must be diagnosed independently.

Relevant diagnostic commands include:

```bash
uname -m
dpkg --print-architecture
cat /etc/os-release
lscpu
```

A downloaded Debian package can be inspected before installation:

```bash
dpkg-deb --info package.deb
```

### Engineering Takeaway

This investigation demonstrated the importance of validating application compatibility before selecting a deployment platform.

Virtualization provides an alternative deployment environment where a supported operating system and CPU architecture can be selected without replacing physical network infrastructure.



### 9.1 Selecting a Supported Remote Probe Platform

The Linux Multi-Platform Probe installation attempts on the Ubuntu laptop and older Raspberry Pi did not provide a usable deployment path in this environment. The investigation encountered repository and release compatibility problems on Ubuntu and architecture/download issues on the Raspberry Pi. The Raspberry Pi reported `armv6l` while its Debian package architecture reported `armhf`; those labels do not guarantee compatibility with a package that may require a newer ARM instruction set.

Rather than continuing to force an unsupported package onto either Linux host, the deployment direction changed to a Windows environment for the PRTG Classic Remote Probe. This kept the probe software on a platform intended for the Classic Probe while retaining Ubuntu as the physical host.

This is an important distinction in the project: the Windows Classic Remote Probe and Linux Multi-Platform Probe are different products with different communication architectures. The Classic Probe uses its configured Core Server connection (commonly TCP/23560); the Multi-Platform Probe uses its supported broker-based architecture and credentials. Their ports, keys, and setup steps must not be mixed.

### 9.2 Windows Virtual Machine on Ubuntu Using QEMU/KVM

The selected approach was to host a Windows virtual machine on the Ubuntu laptop using QEMU/KVM. The Windows guest provides the operating system environment for the PRTG Classic Remote Probe, while Ubuntu provides the hypervisor and virtual networking.

The high-level deployment sequence is:

1. Confirm hardware virtualization support and enable it in firmware if necessary.
2. Install the KVM/QEMU and libvirt components supported by the Ubuntu release.
3. Create a Windows virtual machine using installation media and an appropriately licensed Windows edition.
4. Install the guest operating system, updates, and required virtual machine drivers.
5. Configure the guest network adapter on the dedicated virtual subnet.
6. Install the PRTG Classic Remote Probe in the Windows guest.
7. Configure the Core Server address and the supported probe access/approval settings.
8. Verify the guest can reach the Core Server on the Classic Probe communication port.
9. Confirm that the Core Server recognizes the probe and receives sensor results.

Example Ubuntu package installation commands (package names can vary by release):

```bash
sudo apt update
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients \
  virt-manager bridge-utils -y
```

Check virtualization support and service state:

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
sudo systemctl status libvirtd
virsh list --all
```

A nonzero CPU flag count indicates that the processor exposes Intel VT-x (`vmx`) or AMD-V (`svm`) flags to the host. Firmware settings, kernel modules, and host configuration must also permit virtualization.

### 9.3 Why a Transparent Wi-Fi Bridge Was Not Suitable

An early networking approach attempted to connect the virtual machine to the physical home network using a bridge-style configuration. The bridge was unreliable over the laptop's ordinary Wi-Fi client connection.

A conventional Wi-Fi client connection generally uses three-address 802.11 frames and does not transparently carry arbitrary downstream source MAC addresses in the same way that a wired Ethernet bridge does. A transparent bridge over Wi-Fi commonly requires four-address/WDS support at both the client and access point, or another specifically supported arrangement.

Enabling promiscuous mode alone does not solve this limitation. Promiscuous mode affects which frames an interface accepts for local processing; it does not make a three-address Wi-Fi client transparently transport multiple downstream MAC addresses.

For this topology, continuing to force a transparent bridge over standard Wi-Fi would have added complexity without addressing the underlying link-layer limitation.

### 9.4 Replacing Bridging with a Routed Virtual Network

The design therefore moved to a routed virtual network. The Windows guest remained on a dedicated virtual subnet, and the Ubuntu host acted as the Layer 3 forwarding point between that subnet and the physical network.

Illustrative addressing used in the project documentation:

| Component | Example address |
|---|---|
| Primary home LAN | `192.168.50.0/24` |
| Ubuntu host on home LAN | Use the host's actual Wi-Fi/LAN address |
| Libvirt virtual gateway | `192.168.100.1/24` |
| Windows probe VM | `192.168.100.203/24` |
| PRTG Core Server | `192.168.52.57` |
| Server network | `192.168.52.0/24` |

The `192.168.100.0/24` network is an example of the dedicated VM subnet, not a claim that every interface or gateway value was permanently fixed. Confirm the actual libvirt network and host addresses before applying routes.

A routed virtual network provides a clear Layer 3 boundary and avoids requiring the Wi-Fi adapter to bridge multiple guest MAC addresses.

### 9.5 Libvirt Network Configuration

A libvirt network can be configured with routed forwarding rather than NAT or a transparent bridge. The following is an illustrative XML template; interface names, address ranges, and DHCP reservations must be checked against the existing host configuration before use.

```xml
<network>
  <name>prtg-routed</name>
  <forward mode='route'/>
  <bridge name='virbr100' stp='on' delay='0'/>
  <ip address='192.168.100.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.100.100' end='192.168.100.200'/>
      <host mac='REPLACE_WITH_VM_MAC' name='prtg-probe' ip='192.168.100.203'/>
    </dhcp>
  </ip>
</network>
```

The DHCP host reservation is optional. If the guest is configured statically, ensure that its address, prefix, gateway, and DNS settings agree with the virtual network.

Define and start the network using libvirt after saving the XML to a file:

```bash
sudo virsh net-define prtg-routed.xml
sudo virsh net-start prtg-routed
sudo virsh net-autostart prtg-routed
sudo virsh net-list --all
```

### 9.6 Enabling IPv4 Forwarding on the Ubuntu Host

The Ubuntu host must forward packets between the virtual subnet and the physical network. Check the current setting:

```bash
sysctl net.ipv4.ip_forward
```

Enable forwarding for the current boot:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

To make it persistent, create or update a file such as `/etc/sysctl.d/99-prtg-router.conf`:

```conf
net.ipv4.ip_forward=1
```

Apply the setting:

```bash
sudo sysctl --system
```

Forwarding alone is not sufficient. Host firewall policy must also permit the intended traffic in both directions, and the physical router must have a return route to the VM subnet.

### 9.7 Adding a Return Route on the Home Router

For a routed design, devices on the home network and server network need a route back to `192.168.100.0/24`. A static route should point that subnet toward the Ubuntu host's actual address on the home LAN.

Illustrative route:

| Setting | Value |
|---|---|
| Destination network | `192.168.100.0` |
| Subnet mask | `255.255.255.0` |
| Next hop / gateway | Ubuntu host's actual home-LAN IP |
| Interface | LAN, where supported |

The gateway value must be the Ubuntu host's reachable physical-network address, not the guest's `192.168.100.203` address. If the ASUS router cannot install a route to the virtual subnet, a different supported design (for example, controlled NAT) may be required, but NAT changes the source address seen by downstream devices and should be accounted for in firewall and SNMP ACL rules.

The route must also be available on the Layer 3 device responsible for routing between the home LAN and the server VLAN. If the ASUS device is not the gateway for the server VLAN, the route may need to be installed on the actual inter-VLAN router instead.

### 9.8 Firewall and Return-Path Validation

The routed VM design requires explicit validation of both directions:

- Windows VM to PRTG Core Server: permit the required Classic Probe TCP connection.
- Windows VM to monitored home devices: permit only the required monitoring protocols, such as ICMP or SNMP UDP/161 where applicable.
- Return traffic: ensure established sessions are allowed by the Ubuntu host and upstream router firewalls.
- Return route: ensure the Core Server and monitored devices can route responses to the VM subnet, or that the chosen NAT design correctly translates the traffic.

Useful checks on the Ubuntu host include:

```bash
ip addr show virbr100
ip route
ip route get 192.168.52.57
sudo nft list ruleset
```

If the host still uses iptables compatibility tooling, inspect the relevant rules with:

```bash
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
```

Capture packets on both the virtual interface and the physical Wi-Fi interface to determine whether traffic enters the host, is forwarded, and receives a response:

```bash
sudo tcpdump -ni virbr100 host 192.168.52.57
sudo tcpdump -ni WIFI_INTERFACE host 192.168.52.57
```

Replace `WIFI_INTERFACE` with the actual interface name.

### 9.9 Windows Guest and Classic Probe Validation

Inside the Windows guest, confirm the assigned address and default gateway:

```powershell
ipconfig /all
route print
```

Test the Core Server path:

```powershell
Test-NetConnection `
  -ComputerName 192.168.52.57 `
  -Port 23560
```

A successful `TcpTestSucceeded` result confirms that a TCP connection could be established to that endpoint at the time of the test. It does not prove that the probe has authenticated, been approved, or begun forwarding sensor data.

After installation, verify the Classic Remote Probe service, Core Server probe settings, access permissions, approval status, and PRTG logs. The final acceptance test is that the probe appears as connected in PRTG and that sensor results collected by the probe are visible at the Core Server.

### 9.10 Why This Design Was Selected

The routed virtual network was selected because it matched the physical constraints of the Ubuntu laptop's Wi-Fi connection and allowed the Windows guest to use a stable, dedicated IP subnet. It also made the routing and firewall boundaries explicit and testable.

The design demonstrates several transferable network engineering concepts:

- Distinguishing Layer 2 bridging from Layer 3 routing.
- Understanding Wi-Fi client-mode limitations.
- Deploying and troubleshooting KVM/libvirt networking.
- Enabling IPv4 forwarding.
- Configuring static routes and return paths.
- Applying least-privilege forwarding rules.
- Separating hypervisor connectivity from guest application connectivity.
- Validating a remote monitoring application end to end.


---

## 10. Network Segmentation and Inter-Subnet Connectivity

One of the primary challenges involved establishing communication between devices residing on separate IPv4 networks.

The relevant networks included:

```text
Primary residential network: 192.168.50.0/24
Server network:              192.168.52.0/24
Remote probe address:        192.168.100.203
```

Devices on different IPv4 subnets cannot communicate directly through ordinary local Ethernet forwarding. Traffic must be forwarded through an appropriate Layer 3 routing device.

Successful communication requires:

- A valid destination route.
- An accessible next-hop gateway.
- IP forwarding on the routing device.
- Firewall authorization.
- A valid return path.
- An available destination service.

### Layer 2 and Layer 3 Considerations

VLAN segmentation provides logical separation at Layer 2, while IPv4 subnetting establishes separate Layer 3 networks.

Inter-VLAN communication therefore requires a Layer 3 routing function.

A firewall rule alone cannot establish connectivity if the routing device does not have a valid path to the destination.

Similarly, a valid route does not guarantee communication if firewall policies prohibit forwarding.

This distinction became central to the troubleshooting process.

---

## 11. Firewall Configuration Using iptables

The ASUS router provided an opportunity to implement granular Linux firewall rules using iptables.

The objective was to permit required communication between the monitoring components without unnecessarily exposing the server network.

### Understanding the FORWARD Chain

Linux packet filtering commonly involves three primary chains:

| Chain | Purpose |
|---|---|
| INPUT | Traffic destined for the router itself |
| OUTPUT | Traffic generated by the router |
| FORWARD | Traffic passing through the router |

Because the remote probe and Core Server reside on separate systems, traffic routed between them is evaluated through the FORWARD chain.

This distinction was important when diagnosing why certain firewall rules did not resolve connectivity problems.

For example, ICMP traffic destined for the ASUS router at `192.168.50.1` is not equivalent to traffic being forwarded through the router toward the PRTG Core Server.

Traffic addressed to a local router interface is generally processed through the INPUT chain.

### Destination-Specific Firewall Rule

A targeted firewall rule was developed for communication between the remote probe VM and the Core Server using TCP port 23560.

```bash
iptables -I FORWARD 1 \
  -s 192.168.100.203 \
  -d 192.168.52.57 \
  -p tcp \
  --dport 23560 \
  -j ACCEPT
```

This rule illustrates least-privilege access for a classic probe communication path.

It restricts permitted traffic to:

- A specific source IP.
- A specific destination IP.
- A specific transport protocol.
- A specific destination port.

For a Linux Multi-Platform Probe, the destination and port must instead correspond to the configured message broker architecture.

### Firewall Rule Breakdown

| Argument | Function |
|---|---|
| `iptables` | Linux packet filtering administration |
| `-I FORWARD 1` | Inserts the rule at the beginning of the FORWARD chain |
| `-s 192.168.100.203` | Matches the remote probe source address |
| `-d 192.168.52.57` | Matches the Core Server destination |
| `-p tcp` | Restricts the rule to TCP |
| `--dport 23560` | Matches the destination application port |
| `-j ACCEPT` | Permits matching traffic |

Inserting a rule near the beginning of a chain can prevent it from being shadowed by an earlier DROP rule. However, rule placement must be reviewed against existing security policies to avoid bypassing intentional restrictions.

### Stateful Firewall Behavior

An important troubleshooting consideration was whether a corresponding reverse-direction firewall rule was required.

TCP communication involves bidirectional traffic, but stateful firewalls can recognize packets belonging to an established connection.

A typical stateful return-traffic rule is:

```bash
iptables -A FORWARD \
  -m conntrack \
  --ctstate ESTABLISHED,RELATED \
  -j ACCEPT
```

If an appropriate stateful rule already exists, a separate unrestricted reverse-direction rule is generally unnecessary.

This is preferable to allowing all traffic from the server network back into the residential network.

The existing firewall rules should be inspected before adding a global connection-tracking rule.

### Firewall Inspection

```bash
iptables -L FORWARD -n -v --line-numbers
```

```bash
iptables -S FORWARD
```

```bash
iptables -L INPUT -n -v --line-numbers
```

These commands allow administrators to inspect:

- Rule ordering.
- Packet counters.
- Byte counters.
- Source and destination restrictions.
- Existing ACCEPT and DROP policies.
- Whether traffic is matching the intended rule.

---

## 12. Troubleshooting: Firewall Rules Did Not Restore Connectivity

An initial connectivity test from the segmented environment to the ASUS router at `192.168.50.1` continued to fail after firewall modifications.

This demonstrated that adding an ACCEPT rule does not necessarily resolve an underlying routing or control-plane problem.

### Investigation

The troubleshooting process required evaluating several possibilities:

1. The firewall rule was applied to the wrong chain.
2. An earlier firewall rule was dropping the traffic.
3. The source device lacked an appropriate route.
4. The return path was unavailable.
5. WireGuard was redirecting traffic.
6. Router-local ICMP traffic was being filtered.
7. The traffic never reached the intended interface.

The investigation shifted from repeatedly modifying firewall rules toward examining the routing architecture.

This represents an important network engineering principle: troubleshooting should follow the packet path rather than rely on speculative configuration changes.

---

## 13. WireGuard VPN Routing Conflict

The existing WireGuard VPN introduced an additional layer of routing complexity.

The WireGuard client interface was identified as:

```text
wgc1
```

During troubleshooting, the routing table displayed the following entries:

```text
0.0.0.0/1 dev wgc1 scope link
100.64.0.7 dev wgc1 scope link
128.0.0.0/1 dev wgc1 scope link
```

These entries were significant because they indicated that the VPN configuration was capable of directing a broad range of IPv4 traffic through the WireGuard tunnel.

### Understanding the Two /1 Routes

The following two routes collectively cover the entire IPv4 address space:

```text
0.0.0.0/1
128.0.0.0/1
```

| Route | Address Range |
|---|---|
| 0.0.0.0/1 | 0.0.0.0 – 127.255.255.255 |
| 128.0.0.0/1 | 128.0.0.0 – 255.255.255.255 |

Together, they provide coverage equivalent to:

```text
0.0.0.0/0
```

However, each `/1` route is more specific than a conventional `/0` default route.

When these routes are present in the routing table selected for a packet, they can cause traffic to prefer the VPN interface over the ordinary default gateway.

### Longest Prefix Matching

IP routing decisions generally prefer the most specific matching route within the selected routing table.

For example:

| Destination Prefix | Prefix Length | Relative Specificity |
|---|---:|---|
| 0.0.0.0/0 | 0 | Default |
| 128.0.0.0/1 | 1 | More specific |
| 192.168.52.0/24 | 24 | Subnet-specific |
| 192.168.52.57/32 | 32 | Host-specific |

A valid `/24` or `/32` route can take precedence over a `/1` VPN route when evaluated within the same routing table.

However, Linux policy-based routing may select a different routing table before performing longest prefix matching.

Consequently, adding a route to the main routing table may not resolve the issue if VPN policy rules direct the relevant traffic to another table.

### Routing Conflict Illustration

```mermaid
flowchart TD
    A["Remote Probe Traffic\nDestination: 192.168.52.57"]
    B["Linux Routing Policy"]
    C{"Correct Local Route Available\nin Selected Table?"}
    D["WireGuard Interface\nwgc1"]
    E["Local Routing Path"]
    F["Potential Unreachable Destination"]
    G["PRTG Core Server"]

    A --> B
    B --> C
    C -->|No - VPN Route Selected| D
    D --> F
    C -->|Yes| E
    E --> G
```

### Observed Error

During route troubleshooting, the system returned:

```text
Network is unreachable
```

This indicated that a valid forwarding path was unavailable for the operation being attempted.

Potential causes included an inaccessible next-hop gateway, an incorrect routing table, or an interface that could not reach the specified destination.

---

## 14. Advanced Routing Troubleshooting

The WireGuard-related issue required examining routing decisions rather than relying solely on interface configuration.

### Inspect Network Interfaces

```bash
ip addr show
```

```bash
ip link show
```

These commands identify configured interfaces, assigned addresses, and interface states.

### Inspect Routing Tables

```bash
ip route show
```

```bash
ip route show table all
```

Inspecting all routing tables is particularly important when VPN clients implement policy-based routing.

### Inspect Routing Policy Rules

```bash
ip rule show
```

Linux routing policy rules determine which routing table should be consulted for particular traffic.

Routing policies may evaluate:

- Source addresses.
- Destination addresses.
- Incoming interfaces.
- Firewall marks.
- Rule priorities.

### Inspect the Selected Route

```bash
ip route get 192.168.52.57
```

Where supported and appropriate for the router's forwarding context:

```bash
ip route get 192.168.52.57 \
  from 192.168.100.203 \
  iif LAN_INTERFACE
```

This helps identify the routing decision associated with the intended source and destination.

### Inspect WireGuard Configuration

```bash
wg show
```

This command provides information about:

- WireGuard interfaces.
- Peer configuration.
- Allowed IP ranges.
- Latest handshake.
- Transfer counters.
- Peer endpoints.

WireGuard AllowedIPs and operating system routing policies should be examined together. AllowedIPs controls WireGuard peer selection and permitted tunnel addresses, while the operating system determines how traffic reaches the tunnel interface.

### Routing Remediation

The routing issue was addressed by establishing an appropriate local routing path for the monitoring traffic instead of allowing it to follow an unsuitable VPN routing path.

A representative static-route configuration is:

```bash
ip route replace 192.168.52.57/32 \
  via LOCAL_NEXT_HOP \
  dev LAN_INTERFACE \
  table ROUTING_TABLE
```

The actual gateway, interface, and routing table must correspond to the verified network topology.

If policy-based routing is required, a destination-specific rule can be considered:

```bash
ip rule add priority UNUSED_PRIORITY \
  to 192.168.52.57/32 \
  lookup main
```

This approach is appropriate only if the main routing table contains the correct local route and the selected priority does not conflict with existing VPN or security policies.

### Why a Host Route?

A `/32` host route can provide a narrowly scoped exception for the PRTG Core Server without redirecting traffic intended for the entire server network.

This supports the principle of least privilege at the routing level.

A `/24` route may be appropriate if communication with the entire server subnet is required.

### Routing Technologies Demonstrated

This investigation involved:

- Static IPv4 routing.
- Longest prefix matching.
- Routing table selection.
- Policy-based routing.
- Next-hop reachability.
- VPN traffic steering.
- Split-tunneling concepts.
- Destination-specific routing exceptions.
- Forward and return path analysis.

Dynamic routing protocols such as OSPF, BGP, EIGRP, and RIP were not required for this deployment.

The project instead focused on static and policy-based routing, which were more appropriate for the scale and topology of the environment.

---

## 15. Making Firewall Rules Persistent

After establishing the necessary routing and firewall behavior, the next challenge was ensuring that the configuration survived router reboots and firewall restarts.

Manually configured iptables rules may be lost when the router restarts or regenerates its firewall configuration.

The ASUS router's persistent script directory was used to address this issue:

```text
/jffs/scripts/
```

### Firewall Startup Script

```text
/jffs/scripts/firewall-start
```

This script provides a mechanism for reapplying custom firewall rules on compatible ASUSWRT-Merlin firmware.

A representative implementation is:

```sh
#!/bin/sh

iptables -C FORWARD \
  -s 192.168.100.203 \
  -d 192.168.52.57 \
  -p tcp \
  --dport 23560 \
  -j ACCEPT 2>/dev/null || \
iptables -I FORWARD 1 \
  -s 192.168.100.203 \
  -d 192.168.52.57 \
  -p tcp \
  --dport 23560 \
  -j ACCEPT
```

### Idempotent Configuration

The script was designed to avoid repeatedly inserting identical firewall rules.

The following command checks whether the rule already exists:

```bash
iptables -C FORWARD
```

The expression:

```bash
2>/dev/null
```

redirects standard error output to `/dev/null`.

The shell operator:

```bash
||
```

executes the following command only if the preceding command returns a nonzero exit status.

As a result:

- If the rule exists, no additional rule is inserted.
- If the rule does not exist, the script inserts it.

This approach demonstrates idempotent configuration management, an important principle in infrastructure automation.

---

## 16. Making Routing Configuration Persistent

Custom routing changes may also be lost when a router restarts or when the WireGuard VPN client recreates its routing tables.

The following startup script was investigated:

```text
/jffs/scripts/services-start
```

A representative routing script is:

```sh
#!/bin/sh

ip route replace 192.168.52.57/32 \
  via LOCAL_NEXT_HOP \
  dev LAN_INTERFACE \
  table ROUTING_TABLE
```

Using `ip route replace` allows the route to be created or updated without requiring manual removal of an existing entry.

This provides a more repeatable configuration than repeatedly issuing `ip route add`.

### Startup Ordering Considerations

A route may fail to install if its required interface or gateway is not yet available.

Additionally, WireGuard may recreate routing tables after the general startup script has executed.

A robust implementation must therefore account for:

- Interface initialization.
- VPN startup timing.
- Firewall regeneration.
- VPN reconnection.
- Routing table recreation.
- Firmware-supported event hooks.

Persistence should be tested not only after a router reboot but also after restarting the VPN connection.

---

## 17. Troubleshooting: Script Permission Denied

While attempting to execute the startup script, the router returned:

```text
Permission denied
```

The script involved was:

```text
/jffs/scripts/services-start
```

This required investigating Linux filesystem permissions and script execution requirements.

### Inspect File Permissions

```bash
ls -l /jffs/scripts/services-start
```

### Assign Execute Permissions

```bash
chmod +x /jffs/scripts/services-start
chmod +x /jffs/scripts/firewall-start
```

### Verify Script Interpreter

Each script should begin with a valid interpreter declaration:

```sh
#!/bin/sh
```

### Validate Shell Syntax

```bash
sh -n /jffs/scripts/services-start
sh -n /jffs/scripts/firewall-start
```

### Execute Manually

```bash
sh /jffs/scripts/services-start
```

```bash
sh /jffs/scripts/firewall-start
```

Executing a script through the shell can help distinguish missing executable permissions from script syntax or runtime failures.

Additional causes of execution problems may include:

- Incorrect file ownership.
- Invalid interpreter path.
- Windows-style CRLF line endings.
- Filesystem execution restrictions.
- Disabled custom script support.

This troubleshooting process demonstrated Linux filesystem administration, shell scripting, and persistent infrastructure configuration.

---

## 18. Troubleshooting: Router File Editing

During configuration, an additional issue occurred when opening the existing firewall script with `vi`.

The editor appeared to show no existing firewall rules, although file inspection confirmed that the script existed and contained the expected configuration.

This required distinguishing an editor-related issue from actual file corruption or data loss.

### File Verification

```bash
ls -l /jffs/scripts/firewall-start
```

```bash
cat /jffs/scripts/firewall-start
```

```bash
pwd
```

```bash
wc -l /jffs/scripts/firewall-start
```

These commands provide independent confirmation of:

- File existence.
- File contents.
- Current working directory.
- File size and line count.

### Safe Configuration Editing

Before modifying a working configuration, a backup can be created:

```bash
cp /jffs/scripts/firewall-start \
   /jffs/scripts/firewall-start.bak
```

Open the existing script:

```bash
vi /jffs/scripts/firewall-start
```

Common vi commands:

| Command | Function |
|---|---|
| `i` | Enter insert mode |
| `Esc` | Return to command mode |
| `:wq` | Save and exit |
| `:q!` | Exit without saving |
| `:set number` | Display line numbers |

This reinforced the importance of configuration backups and independently verifying file contents before making changes.

---

## 19. Connectivity Validation

Following the routing and firewall troubleshooting, communication to the Core Server was tested from the remote probe environment.

A TCP connectivity test to port 23560 succeeded.

This was an important milestone because it established that the tested TCP communication path was operational at the time of testing.

### Windows PowerShell Validation

```powershell
Test-NetConnection `
  -ComputerName 192.168.52.57 `
  -Port 23560
```

A successful result is indicated by:

```text
TcpTestSucceeded : True
```

### Linux Equivalent

```bash
nc -vz 192.168.52.57 23560
```

### ICMP Testing

```bash
ping -c 4 192.168.52.57
```

### Route Tracing

```bash
traceroute -n 192.168.52.57
```

### Validation Methodology

| Test | What It Validates |
|---|---|
| Interface inspection | Local network configuration |
| Ping | ICMP reachability |
| Route inspection | Selected forwarding path |
| Traceroute | Intermediate routing behavior, where visible |
| TCP port test | TCP connection establishment |
| SNMP walk | SNMP application communication |
| Packet capture | Actual packet flow |
| Probe status | Application registration |
| PRTG sensor data | End-to-end monitoring functionality |

Successful TCP connectivity does not guarantee that the monitoring application is correctly configured or authenticated.

This distinction became important during the final stage of troubleshooting.

---

## 20. Troubleshooting: Remote Probe Not Reporting to Core Server

Despite successful TCP connectivity to port 23560 and confirmation that the startup and firewall scripts were running, the remote probe was not yet forwarding monitoring information to the Core Server.

This shifted the investigation from basic network reachability toward transport, authentication, service configuration, and application-layer functionality.

### Potential Causes

- Incorrect probe type or communication port.
- Incorrect Core Server or message broker address.
- Invalid authentication credentials.
- Unapproved remote probe registration.
- Probe access restrictions.
- Incorrect NKey configuration.
- Message broker connectivity failure.
- TLS certificate validation failure.
- Probe service failure.
- Incompatible software versions.
- Incorrect system time.
- Application-specific firewall restrictions.

### Classic Remote Probe Investigation

For a Windows Classic Remote Probe deployment, the following should be verified:

- PRTG Core Server probe connection settings.
- Permitted remote probe source addresses.
- Probe access key.
- Pending probe approval.
- Core Server listening status.
- Probe service status.
- Probe and Core Server logs.

On the Windows Core Server:

```powershell
Get-NetTCPConnection `
  -LocalPort 23560 `
  -State Listen
```

```powershell
Get-Service *PRTG*
```

These commands help verify whether the relevant application service is running and listening for incoming connections.

### Linux Multi-Platform Probe Investigation

A Linux Multi-Platform Probe requires separate investigation of the message broker and its authentication configuration.

The troubleshooting process included investigating the difference between a server access identifier, a classic probe access key, and an NKey.

These credentials are not necessarily interchangeable.

NKeys are cryptographic credentials associated with NATS authentication. They must be generated and configured according to the supported PRTG Multi-Platform Probe and broker deployment procedure.

The probe service can be identified using:

```bash
systemctl list-unit-files | grep -i prtg
```

```bash
systemctl list-units --type=service | grep -i prtg
```

After identifying the correct service name:

```bash
sudo systemctl status PROBE_SERVICE
```

```bash
sudo journalctl -u PROBE_SERVICE -n 100 --no-pager
```

For live troubleshooting:

```bash
sudo journalctl -u PROBE_SERVICE -f
```

### Message Broker Connectivity

The broker connection should be tested using the actual configured hostname and port.

```bash
nc -vz BROKER_HOST BROKER_PORT
```

If TLS is enabled, certificate negotiation can be investigated using:

```bash
openssl s_client \
  -connect BROKER_HOST:BROKER_PORT \
  -servername BROKER_HOST
```

System time should also be verified:

```bash
timedatectl status
```

Incorrect system time can cause certificate validation and authentication failures.

### Key Engineering Takeaway

A successful TCP connection to port 23560 validates the tested network path, but it does not establish that a Linux Multi-Platform Probe can communicate with its required message broker.

The next troubleshooting step is to identify the exact deployed probe architecture and validate its actual application dependencies.

End-to-end probe registration and sensor data collection remain the final acceptance criteria.

---

## 21. Packet-Level Troubleshooting

Packet capture provides an additional escalation path when routing tables, firewall rules, and application logs do not fully explain a connectivity problem.

The following commands represent the next diagnostic steps available within this environment.

### Capture Probe Communication

```bash
tcpdump -ni any \
  host 192.168.52.57 \
  and tcp port 23560
```

### Capture Traffic on the WireGuard Interface

```bash
tcpdump -ni wgc1 \
  host 192.168.52.57
```

This can help determine whether monitoring traffic is being incorrectly forwarded through the VPN interface.

### Capture SNMP Traffic

```bash
tcpdump -ni any udp port 161
```

### TCP Three-Way Handshake Analysis

A successful TCP connection normally begins with:

```text
Remote Probe                Core Server
     |                           |
     |---------- SYN ----------->|
     |<------- SYN-ACK ----------|
     |---------- ACK ----------->|
     |                           |
     |    Application Traffic    |
```

Different packet capture results can indicate different failure domains.

| Observed Behavior | Potential Cause |
|---|---|
| No SYN packets | Local application or routing problem |
| SYN without SYN-ACK | Filtering, routing, or destination availability |
| TCP RST | Closed port or active rejection |
| Completed handshake | TCP path established |
| Handshake followed by disconnect | Application or authentication failure |
| TLS negotiation failure | Certificate, encryption, or protocol mismatch |
| Traffic appearing on wgc1 unexpectedly | VPN routing or policy issue |

Packet capture provides evidence-based troubleshooting rather than relying solely on assumptions about network behavior.

---

## 22. OSI Model Troubleshooting Methodology

The troubleshooting process can be mapped to the OSI model to demonstrate a structured approach to fault isolation.

| OSI Layer | Investigation |
|---|---|
| Layer 1 — Physical | Interface availability and connectivity |
| Layer 2 — Data Link | VLAN separation and virtual network connectivity |
| Layer 3 — Network | IPv4 addressing, routing tables, ICMP, WireGuard routing |
| Layer 4 — Transport | TCP port 23560, UDP port 161, firewall state |
| Layer 5 — Session | Connection establishment and session persistence |
| Layer 6 — Presentation | TLS and certificate compatibility |
| Layer 7 — Application | PRTG registration, SNMP authentication, message broker communication |

The project reinforced that troubleshooting must distinguish between network-layer reachability and application-layer functionality.

A successful ping does not guarantee TCP connectivity.

Successful TCP connectivity does not guarantee authentication.

Successful authentication does not guarantee that monitoring data is being collected and processed correctly.

---

## 23. Troubleshooting Summary

| Problem | Investigation | Result or Remediation |
|---|---|---|
| Unable to locate PRTG package | APT repositories and OS compatibility | Repository and platform compatibility investigation |
| Repository HTTP 404 | Ubuntu release codename and repository path | Unsupported or incorrect repository path identified as a likely cause |
| Sudo configuration warning | Linux configuration syntax | Isolated as a separate configuration issue |
| Raspberry Pi installation failure | ARM architecture and OS compatibility | Platform suitability evaluated |
| Malformed package URL | Download syntax and package location | Requires verified vendor download path |
| Inter-subnet connectivity failure | Routing and firewall inspection | Troubleshooting narrowed to forwarding and routing |
| Unable to ping ASUS router | INPUT versus FORWARD chain analysis | Router-local traffic distinguished from forwarded traffic |
| Network is unreachable | Route and next-hop inspection | Routing configuration investigated |
| WireGuard routing conflict | VPN `/1` routes and routing tables | Local routing correction produced a successful connectivity result |
| Firewall rule persistence | ASUS startup scripts | Persistent firewall configuration implemented |
| Script permission denied | Linux permissions and interpreter checks | Script execution requirements investigated |
| Existing script appeared empty | Independent file inspection | Confirmed that the file contained configuration |
| Duplicate firewall rules | iptables rule-existence checks | Idempotent firewall scripting developed |
| Remote probe not reporting | TCP and application-layer isolation | TCP connectivity verified; application integration remains under investigation |

---

## 24. Security Considerations

Network monitoring infrastructure often requires access to multiple systems and security zones.

This creates a need to balance monitoring visibility with network security.

The project incorporated or evaluated the following security controls:

### Network Segmentation

The server infrastructure remained separated from the primary residential network.

This reduces unnecessary exposure and limits the potential scope of unauthorized lateral movement.

### Least-Privilege Firewall Rules

Firewall permissions were scoped to specific:

- Source addresses.
- Destination addresses.
- Transport protocols.
- Application ports.

### Stateful Traffic Inspection

Connection tracking was evaluated as an alternative to broadly permitting reverse-direction communication.

### VPN Routing Exceptions

Routing exceptions were designed to restore necessary local communication without unnecessarily disabling WireGuard.

### Credential Protection

Sensitive information should never be committed to the public repository, including:

- SNMP community strings.
- PRTG access keys.
- NKey seeds.
- Message broker credentials.
- WireGuard private keys.
- Administrative passwords.
- Public IP addresses associated with the environment.

### Configuration Integrity

Persistent scripts should be protected against unauthorized modification and validated before deployment.

---

## 25. Project Validation and Acceptance Criteria

The following checklist distinguishes completed troubleshooting milestones from remaining integration and validation tasks.

- [x] Identified the segmented network addressing scheme.
- [x] Established the PRTG Core Server environment.
- [x] Identified WireGuard routing table behavior.
- [x] Investigated inter-subnet connectivity failures.
- [x] Developed destination-specific firewall rules.
- [x] Developed duplicate-resistant firewall scripting.
- [x] Investigated persistent routing configuration.
- [x] Confirmed startup and firewall scripts were running.
- [x] Verified TCP connectivity to Core Server port 23560.
- [x] Investigated Linux repository compatibility.
- [x] Investigated Raspberry Pi architecture compatibility.
- [ ] Document successful SNMP polling results with sensor screenshots.
- [ ] Confirm the final deployed remote probe architecture.
- [ ] Verify message broker connectivity if using the Multi-Platform Probe.
- [ ] Complete remote probe registration and authentication.
- [ ] Confirm remote sensor data appears in PRTG.
- [ ] Validate persistence across router reboots.
- [ ] Validate persistence across WireGuard reconnections.
- [ ] Confirm that unauthorized inter-network traffic remains blocked.
- [ ] Document monitoring availability over an extended period.

---

## 26. Recommended Repository Structure

```text
distributed-prtg-network-monitoring/
│
├── README.md
│
├── diagrams/
│   ├── network-topology.png
│   ├── vlan-architecture.png
│   ├── wireguard-routing.png
│   └── monitoring-data-flow.png
│
├── configurations/
│   ├── firewall-start.example
│   ├── services-start.example
│   ├── snmpd.conf.example
│   └── routing-configuration.md
│
├── documentation/
│   ├── prtg-core-deployment.md
│   ├── remote-probe-deployment.md
│   ├── snmp-configuration.md
│   ├── wireguard-troubleshooting.md
│   └── troubleshooting-runbook.md
│
├── validation/
│   ├── routing-table-output.txt
│   ├── firewall-rule-output.txt
│   ├── connectivity-test-results.txt
│   └── validation-checklist.md
│
└── screenshots/
    ├── prtg-dashboard.png
    ├── snmp-sensors.png
    ├── remote-probe-status.png
    ├── tcp-connectivity-test.png
    └── firewall-rules.png
```

Configuration files should contain sanitized examples rather than production credentials.

Diagnostic outputs should be reviewed for sensitive information before publication.

---

## 27. Future Enhancements

Several improvements could further align this project with enterprise network engineering practices.

### SNMPv3 Migration

Replace SNMPv2c community-based authentication with authenticated and encrypted SNMPv3 communication.

### Network Performance Monitoring

Implement monitoring for:

- Packet loss.
- Round-trip latency.
- Interface utilization.
- Interface errors and discards.
- Network throughput.
- DNS response time.
- VPN tunnel availability.
- Server resource utilization.

### Centralized Logging

Implement a centralized syslog platform to collect router, Linux, firewall, and application events.

This would improve event correlation and troubleshooting visibility.

### Automated Configuration Validation

Develop scripts to verify:

- Required firewall rules.
- Routing table entries.
- WireGuard interface status.
- PRTG service availability.
- SNMP agent availability.
- Message broker connectivity.

### Infrastructure as Code

Explore Ansible or another configuration management platform to automate Linux deployment, SNMP configuration, and monitoring infrastructure provisioning.

### Dynamic Routing Lab

Extend the environment using virtual routers and FRRouting to investigate:

- OSPF neighbor relationships.
- Route advertisement.
- Route redistribution.
- Routing convergence.
- Redundant Layer 3 paths.
- BGP fundamentals.

Dynamic routing would be an extension of the existing project rather than a requirement for the current network.

### Monitoring and Alerting

Configure actionable alerts for:

- Device outages.
- DNS service failures.
- Excessive CPU utilization.
- Memory exhaustion.
- Storage capacity thresholds.
- Remote probe disconnection.
- VPN connectivity failures.

---

## 28. Lessons Learned

This project provided practical experience implementing network monitoring across segmented infrastructure while maintaining existing network security controls.

Several key lessons emerged throughout the deployment:

**Routing and firewalling are independent functions.** A firewall permission cannot compensate for an invalid routing path, and a valid route cannot compensate for a restrictive firewall policy.

**VPN clients can modify routing behavior significantly.** Understanding routing tables, policy rules, and longest prefix matching is essential when troubleshooting environments that combine local network communication with VPN connectivity.

**Stateful firewalls reduce unnecessary exposure.** Established connection tracking can permit legitimate return traffic without requiring broad reverse-direction access.

**Configuration persistence is part of infrastructure reliability.** A manually implemented solution is incomplete if it disappears after a reboot or service restart.

**Platform compatibility must be validated before deployment.** Linux distribution releases, package architectures, CPU instruction sets, and repository support directly affect software installation.

**Transport-layer success does not guarantee application-layer success.** Successful TCP connectivity must be followed by authentication, service registration, and monitoring data validation.

**Troubleshooting should be evidence-driven.** Inspecting routing tables, firewall counters, service status, and packet flows provides more reliable results than making repeated speculative changes.

---

## 29. Conclusion

This project demonstrates the design and implementation of a distributed network monitoring architecture across a segmented residential network using enterprise infrastructure principles.

The deployment required practical application of IPv4 subnetting, inter-network routing, policy-based routing, WireGuard VPN troubleshooting, Linux firewall administration, SNMP monitoring, Windows server administration, virtualization, and persistent configuration management.

One of the primary accomplishments was identifying and addressing network-layer obstacles that prevented communication between the remote monitoring environment and the centralized PRTG Core Server.

The project progressed from package installation and platform compatibility issues through firewall configuration, routing analysis, VPN troubleshooting, persistent scripting, and successful TCP connectivity testing.

The remaining application-layer integration work demonstrates the importance of validating monitoring infrastructure end to end rather than treating network reachability as the sole measure of deployment success.

The resulting environment provides a foundation for scalable network monitoring, improved infrastructure visibility, and continued development of enterprise networking and systems administration skills.

---

## Technologies Used

PRTG Network Monitor | SNMPv2c | Net-SNMP | Pi-hole | Raspberry Pi OS | Ubuntu Linux | Windows | PowerShell | Bash | iptables | WireGuard | ASUSWRT-Merlin | IPv4 | VLANs | Static Routing | Policy-Based Routing | TCP/IP | UDP | ICMP | DNS | Virtualization | systemd | APT | NATS Authentication | Network Troubleshooting

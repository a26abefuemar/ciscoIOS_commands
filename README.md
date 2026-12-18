# Cisco IOS Commands Cheatsheet

## Cisco IOS Cheatsheet — Table of Contents

1. [1. CLI Navigation & Keyboard Shortcuts](#1-cli-navigation--keyboard-shortcuts)
2. [2. User EXEC Mode (`Router>`)](#2-user-exec-mode-router)
3. [3. Privileged EXEC Mode (`Router#`)](#3-privileged-exec-mode-router)
4. [4. Global Configuration Mode (`Router(config)#`)](#4-global-configuration-mode-routerconfig)
5. [5. Interface Configuration Submode (`Router(config-if)#`)](#5-interface-configuration-submode-routerconfig-if)
6. [6. Line Configuration Submode (`Router(config-line)#`)](#6-line-configuration-submode-routerconfig-line)
7. [7. Routing Protocol Submode (`Router(config-router)#`)](#7-routing-protocol-submode-routerconfig-router)
8. [8. VLAN Configuration & Trunking](#8-vlan-configuration--trunking)
9. [9. Dynamic Trunking Protocol (DTP)](#9-dynamic-trunking-protocol-dtp)
10. [10. Inter-VLAN Routing & Layer 3 Switching](#10-inter-vlan-routing--layer-3-switching)
11. [11. Port Security](#11-port-security)
12. [12. Spanning Tree Protocol (STP)](#12-spanning-tree-protocol-stp)
13. [13. RIP Protocol Configuration](#13-rip-protocol-configuration)
14. [14. Open Shortest Path First (OSPF) Configuration](#14-open-shortest-path-first-ospf-configuration)
15. [15. Secure Access & Device Hardening](#15-secure-access--device-hardening)


## 1. CLI Navigation & Keyboard Shortcuts
- **Tab**: Autocomplete partially typed commands or keywords.
- **Ctrl + A**: Move cursor to the beginning of the line.
- **Ctrl + E**: Move cursor to the end of the line.
- **Ctrl + B** / **Left Arrow**: Move back one character.
- **Ctrl + F** / **Right Arrow**: Move forward one character.
- **Esc + B**: Move back one word.
- **Ctrl + P** / **Up Arrow**: Recall previous commands in history.
- **Ctrl + N** / **Down Arrow**: Scroll forward through command history.
- **Ctrl + R**: Redisplay current line.
- **Ctrl + Z** (or `end`): Immediately exit configuration mode and return to Privileged EXEC.
- **Ctrl + C**: Cancel current command or exit initial setup dialog.
- **Ctrl + Shift + 6**: Abort an active process (such as ping, traceroute, or DNS lookup).

---

## 2. User EXEC Mode (`Router>`)
Used for basic status inspection, remote logins, and connectivity testing.

| Command | Description |
| :--- | :--- |
| `enable` | Move to Privileged EXEC mode. |
| `logout` / `exit` | Log out and disconnect from User EXEC mode. |
| `ping {ip_address \| name}` | Send ICMP echo requests to test basic network connectivity. |
| `traceroute ip_address` | Trace the path packets take to a target host. |
| `telnet {ip_address \| name}` / `connect {ip_address \| name}` | Open a remote Telnet connection. |
| `disconnect connection` | Close an active Telnet session from the device. |
| `resume connection` | Resume an interrupted Telnet session. |
| `show cdp` | Display CDP publishing timer intervals and version info. |
| `show cdp entry [* \| device_name]` | Show detailed CDP information for a neighbor device. |
| `show cdp interfaces [type number]` | Show status of interfaces running CDP. |
| `show cdp neighbors [type number] [detail]` | Display discovered CDP neighbor devices. |
| `show clock` | View device clock time and date. |
| `show history` | Show command buffer history. |
| `show hosts` | List cached hostnames and IP mappings. |
| `show ip interface brief` | Brief summary of interface IP addresses and operational status. |
| `show ip rip database` | View RIP routing protocol database entries. |
| `show ip route [address \| protocol]` | Display IP routing table entries. |
| `show sessions` | List outgoing Telnet sessions. |
| `show version` | View hardware specs, bootloader, memory, and IOS software version. |
| `terminal editing` / `terminal no editing` | Enable or disable CLI advanced line editing. |
| `terminal history size lines` | Change command history buffer capacity. |

---

## 3. Privileged EXEC Mode (`Router#`)
Used for managing memory, backing up files, debugging, and entering configuration modes.

| Command | Description |
| :--- | :--- |
| `configure terminal` | Enter Global Configuration mode. |
| `configure memory` | Load configuration settings directly from NVRAM into RAM. |
| `disable` | Return to User EXEC mode. |
| `copy running-config startup-config` | Save active RAM configuration to NVRAM. |
| `copy running-config tftp` | Backup active running configuration to a TFTP server. |
| `copy tftp running-config` | Restore configuration from a TFTP server into running RAM. |
| `copy flash tftp` / `copy tftp flash` | Transfer IOS images between Flash memory and a TFTP server. |
| `erase startup-config` | Delete saved configuration stored in NVRAM. |
| `erase flash` | Erase all files stored in Flash memory. |
| `delete vlan.dat` | Delete VLAN database file on a switch. |
| `reload` | Restart the device. |
| `setup` | Enter initial interactive setup dialog. |
| `clear cdp counters` / `clear cdp table` | Reset CDP traffic statistics or clear neighbor database. |
| `clear counters` | Reset interface packet and error counters to zero. |
| `debug cdp {adjacency \| events \| ip \| packets}` | Enable real-time debugging for CDP events and traffic. |
| `debug ip igrp {events \| transactions}` | Output real-time IGRP routing updates and transactions. |
| `debug ip rip [events]` | Monitor active RIP routing update exchanges. |
| `no debug all` / `undebug all` | Turn off all active debugging outputs. |
| `show access-lists [ACL_name \| ACL_num]` | Display configured Access Control Lists. |
| `show arp` | View ARP mapping table (IP to MAC to Interface). |
| `show cdp traffic` | Display CDP packet counters and checksum errors. |
| `show controllers serial [number]` | Display serial hardware details (e.g. DCE/DTE cable connection). |
| `show debugging` | List all currently enabled debug options. |
| `show flash` | List files and storage usage in Flash memory. |
| `show interfaces [type number]` | View detailed statistics and status for interfaces. |
| `show ip interface [type number]` | View IP protocol parameters and status for interfaces. |
| `show ip protocols [summary]` | View active routing protocol parameters and timers. |
| `show memory` | Display RAM utilization and free memory statistics. |
| `show processes` | List active software CPU tasks and processes. |
| `show protocols` | View active Layer 3 protocols configured. |
| `show running-config` | View current active configuration in RAM. |
| `show startup-config` | View saved backup configuration in NVRAM. |
| `show stacks` | Monitor stack utilization and last system reboot cause. |
| `terminal monitor` | Redirect system debug messages to remote Telnet/SSH session. |

---

## 4. Global Configuration Mode (`Router(config)#`)
Configures global device settings, security options, hostnames, and enters submodes.

| Command | Description |
| :--- | :--- |
| `hostname name` | Assign a host name to the device. |
| `enable password password` | Set unencrypted password for Privileged EXEC mode. |
| `enable secret password` | Set encrypted password for Privileged EXEC mode. |
| `service password-encryption` | Encrypt all plain text passwords in the configuration file. |
| `banner motd # message #` | Set a legal Message of the Day banner. |
| `boot system {flash \| rom \| tftp}` | Specify system boot source for IOS image loading. |
| `cdp run` | Enable CDP globally across all supported interfaces. |
| `clock set hh:mm:ss month day year` | Set system clock date and time. |
| `config-register register_value` | Modify boot configuration register value (e.g., `0x2142` to bypass config). |
| `interface type number` | Enter specific interface configuration submode. |
| `line type number` | Enter line configuration submode (e.g., `line console 0`, `line vty 0 4`). |
| `router protocol [AS_number]` | Enter routing protocol submode (e.g., `router rip`, `router igrp 120`). |
| `access-list ACL_num {permit \| deny} Source` | Create standard numbered ACL statement. |
| `access-list ACL_num {permit \| deny} Proto Source Dest [Operator Port]` | Create extended numbered ACL statement. |
| `ip access-list {standard \| extended} name` | Enter named ACL submode. |
| `ip classless` | Enable forwarding of packets to default route across classful boundaries. |
| `ip default-network network_address` | Define a default network route. |
| `ip domain-lookup` | Enable DNS domain name resolution. |
| `ip host name ip1 ... ip8` | Add static mapping of hostname to IP address(es). |
| `ip http server` | Enable basic HTTP Web server service on the router. |
| `ip name-server ip1 ... ip6` | Specify DNS server IP addresses for name resolution. |
| `ip route network subnet_mask next_hop [admin_distance]` | Configure a static IP route. |

---

## 5. Interface Configuration Submode (`Router(config-if)#`)
Configures physical and virtual interfaces.

| Command | Description |
| :--- | :--- |
| `ip address ip_address subnet_mask` | Assign IPv4 address and subnet mask to the interface. |
| `no shutdown` | Enable / activate the interface. |
| `shutdown` | Disable / turn off the interface. |
| `description text` | Add descriptive label to interface. |
| `bandwidth Kbps` | Set logical bandwidth metric in Kbps (e.g., `bandwidth 64`). |
| `clock rate rate` | Set clock rate speed on serial DCE hardware connections. |
| `cdp enable` | Enable CDP on this specific interface. |
| `cdp timer seconds` / `cdp holdtime seconds` | Set CDP update interval and hold time. |
| `ip access-group ACL_num {in \| out}` | Apply Access Control List filter to incoming or outgoing interface traffic. |
| `no ip route-cache` | Disable per-destination load balancing. |
| `no ip split-horizon` | Disable split horizon rule on interface. |

---

## 6. Line Configuration Submode (`Router(config-line)#`)
Configures physical console access and remote VTY lines (Telnet/SSH).

| Command | Description |
| :--- | :--- |
| `password password` | Set password for login verification on line. |
| `login` | Require password prompt upon connecting. |
| `access-class ACL_num in` | Restrict incoming Telnet/SSH connections using an ACL. |

---

## 7. Routing Protocol Submode (`Router(config-router)#`)
Configures IP routing protocols (RIP, IGRP, etc.).

| Command | Description |
| :--- | :--- |
| `network network_address` | Associate a directly connected network with the routing process. |
| `passive-interface type number` | Suppress sending routing updates out a specific interface. |
| `neighbor ip_address` | Define explicit neighbor for non-broadcast networks (e.g. Frame Relay). |
| `redistribute static` | Publish static routes into routing protocol updates. |
| `maximum-paths value` | Set maximum equal-cost routes for load balancing. |
| `metric weights tos k1 k2 k3 k4 k5` | Tune IGRP metric calculation constants. |
| `timers basic Update Invalid Holddown Flush` | Adjust routing protocol update, invalid, holddown, and flush timers. |
| `no timers basic` | Revert timers back to default values. |
| `variance value` | Set multiplier for unequal-cost load balancing in IGRP. |

---

## 8. VLAN Configuration & Trunking
Configures Virtual LANs, access ports, voice ports, and 802.1Q trunks on Layer 2 switches.

| Command | Description |
| :--- | :--- |
| `vlan vlan-id` | Enter VLAN configuration mode to create a VLAN. |
| `name vlan-name` | Assign a descriptive name to a VLAN. |
| `switchport mode access` | Set an interface to operate as a permanent static access port. |
| `switchport access vlan vlan-id` | Assign an access port to a specific VLAN. |
| `switchport voice vlan vlan-id` | Assign an access port to a Voice VLAN for attached IP phones. |
| `mls qos trust cos` | Configure an access interface to trust Class of Service (CoS) Layer 2 QoS tags from an IP phone. |
| `switchport mode trunk` | Force an interface into permanent 802.1Q trunking mode. |
| `switchport trunk native vlan vlan-id` | Change the native (untagged) VLAN for an 802.1Q trunk link. |
| `switchport trunk allowed vlan vlan-list` | Specify the list of VLANs allowed to pass traffic across a trunk link. |
| `no switchport access vlan` | Reset port access membership back to default VLAN 1. |
| `no switchport trunk native vlan` | Reset native VLAN on a trunk back to default VLAN 1. |
| `no switchport trunk allowed vlan` | Reset allowed VLANs on a trunk to permit all VLANs. |
| `no vlan vlan-id` | Delete a specific VLAN from the switch database. |
| `delete flash:vlan.dat` / `delete vlan.dat` | Delete the entire VLAN database file stored in Flash memory. |
| `show vlan brief` | Display single-line summaries of existing VLANs, their names, and active assigned ports. |
| `show vlan [id vlan-id \| name vlan-name \| summary]` | View detailed VLAN database status by ID, name, or global count summary. |
| `show interfaces [interface-id] switchport` | View administrative/operational mode, native VLAN, access VLAN, and trunk details for switch ports. |
| `show interfaces trunk` | Display active trunk interfaces, allowed VLANs, and native VLAN statuses. |

---

## 9. Dynamic Trunking Protocol (DTP)
Manages automatic Layer 2 trunk negotiation between Cisco switch ports.

| Command | Description |
| :--- | :--- |
| `switchport mode dynamic auto` | Set port to passively convert to trunk if neighbor initiates or requests trunking. |
| `switchport mode dynamic desirable` | Set port to actively negotiate trunking with neighbor interfaces. |
| `switchport nonegotiate` | Disable DTP frame negotiation on a manual access or trunk port. |
| `show dtp interface interface-id` | Display current DTP operational state, timers, and neighbor status. |

---

## 10. Inter-VLAN Routing & Layer 3 Switching
Enables Layer 3 routing between VLANs via Router-on-a-Stick subinterfaces or Multilayer Switch SVIs and routed ports.

| Command | Description |
| :--- | :--- |
| `interface interface_id.subinterface_id` | Create or enter a virtual subinterface on a router. |
| `encapsulation dot1q vlan_id [native]` | Enable 802.1Q trunk encapsulation for a specific VLAN on a subinterface. |
| `ip address ip-address subnet-mask` | Set default gateway IP address for a VLAN subinterface or Layer 3 interface. |
| `interface vlan vlan-id` | Create or enter a Switch Virtual Interface (SVI) for Layer 3 VLAN routing. |
| `ip routing` | Enable global IPv4 routing on a Layer 3 switch or router. |
| `no switchport` | Convert a Layer 2 switchport into a Layer 3 routed interface. |
| `show ip route` | View IP routing table entries and connected VLAN subnets. |
| `show ip interface brief` | View status and assigned IP addresses for physical interfaces, subinterfaces, and SVIs. |

---

## 11. Port Security
Protects switch access ports against unauthorized devices and MAC address flooding attacks.

| Command | Description |
| :--- | :--- |
| `interface range type first - last` | Select a range of interfaces for bulk security configuration. |
| `switchport port-security` | Enable Port Security on an access port. |
| `switchport port-security maximum value` | Set maximum allowed secure MAC addresses on a port (default is 1). |
| `switchport port-security mac-address mac-address` | Manually bind a static secure MAC address to an interface. |
| `switchport port-security mac-address sticky` | Enable dynamic learning and auto-saving of connected MAC addresses to running-config. |
| `switchport port-security aging {static \| time mins \| type {absolute \| inactivity}}` | Configure static/dynamic MAC address aging time and expiration type. |
| `switchport port-security violation {shutdown \| restrict \| protect}` | Set security violation mode when an unauthorized MAC connects (`shutdown` err-disables port). |
| `shutdown` then `no shutdown` | Manually re-enable a port that has been placed into `err-disabled` / `secure-shutdown` state. |
| `show port-security` | View summary of port-security settings across all switch interfaces. |
| `show port-security interface interface-id` | Display detailed security parameters, status, and violation counts for a specific port. |
| `show port-security address` | List all secure static, dynamic, and sticky MAC addresses learned by the switch. |

---

## 12. Spanning Tree Protocol (STP)
Prevents Layer 2 loops, configures root bridge election, and optimizes switch topology convergence.

| Command | Description |
| :--- | :--- |
| `spanning-tree mode {pvst \| rapid-pvst \| mst}` | Configure global Spanning Tree Protocol mode (PVST+, Rapid-PVST+, or MST). |
| `spanning-tree vlan vlan-id priority priority-value` | Set switch bridge priority for a VLAN in increments of 4096 (default 32768). |
| `spanning-tree vlan vlan-id root primary` | Automatically lower priority to force switch to become the Root Bridge for a VLAN. |
| `spanning-tree vlan vlan-id root secondary` | Set backup priority so switch becomes Root Bridge if primary fails. |
| `spanning-tree cost value` | Override default STP port cost on an interface to influence root path selection. |
| `spanning-tree port-priority value` | Modify interface port priority (0–240 in steps of 16) to resolve path ties. |
| `spanning-tree portfast` | Enable PortFast on edge ports to transition immediately to forwarding. |
| `spanning-tree portfast default` | Enable PortFast globally on all configured access interfaces. |
| `spanning-tree bpduguard enable` | Place PortFast-enabled port into `err-disable` if any BPDU is received. |
| `spanning-tree bpdufilter enable` | Prevent interface from sending or receiving BPDU frames. |
| `spanning-tree guard root` | Enable Root Guard to prevent superior BPDUs from hijacking Root status. |
| `spanning-tree guard loop` | Enable Loop Guard to prevent alternate/root ports from moving to forwarding on BPDU loss. |
| `spanning-tree vlan vlan-id hello-time seconds` | Set BPDU hello transmission interval (default 2 seconds). |
| `spanning-tree vlan vlan-id forward-time seconds` | Set listening and learning state transition time (default 15 seconds each). |
| `spanning-tree vlan vlan-id max-age seconds` | Set max age timer before discarding stored BPDU info (default 20 seconds). |
| `clear spanning-tree detected-protocols` | Reset detected STP migration protocol states on ports. |
| `clear spanning-tree inconsistentports` | Re-enable ports blocked by Root Guard or Loop Guard. |
| `show spanning-tree` | Display comprehensive STP status, root bridge ID, local bridge ID, and port states. |
| `show spanning-tree vlan vlan-id` | Display detailed STP information for a specific VLAN. |
| `show spanning-tree interface interface-id` | View STP port role (Root, Designated, Alternate), cost, priority, and state. |
| `show spanning-tree summary` | View global summary of enabled STP features like PortFast, BPDU Guard, and Root roles. |

---

## 13. RIP Protocol Configuration
Configures RIP distance-vector routing, version selection, network advertisements, and protocol verification.

| Command | Description |
| :--- | :--- |
| `router rip` | Enter RIP routing process configuration mode. |
| `version {1 \| 2}` | Select RIP version (Version 1 uses classful broadcasts; Version 2 supports classless routing, VLSM, and multicasts). |
| `network network_address` | Associate a directly connected classful network with the RIP routing process. |
| `show ip protocols` | View active RIP configuration, timers (update, invalid, holddown, flush), and advertised networks. |
| `debug ip rip` | Enable real-time debugging output for incoming and outgoing RIP update messages. |

---

## 14. Open Shortest Path First (OSPF) Configuration
Configures single-area OSPFv2 / OSPFv3 link-state routing, router IDs, area assignments, cost metrics, and interface settings.

| Command | Description |
| :--- | :--- |
| `router ospf process-id` | Enter OSPF process configuration mode with a specified process ID (e.g., `router ospf 10`). |
| `router-id router-id` | Statically assign a 32-bit router ID to uniquely identify the router in the OSPF domain. |
| `network ip-address wildcard-mask area area-id` | Enable OSPF on matching interfaces and assign them to a specific OSPF area (e.g., `area 0`). |
| `network ip-address 0.0.0.0 area area-id` | Explicitly enable OSPF on an exact interface IP address using a quad-zero wildcard mask. |
| `passive-interface interface-id` | Suppress sending OSPF hello packets out an interface while continuing to advertise its connected subnet. |
| `auto-cost reference-bandwidth Mbps` | Calculate OSPF interface cost metrics according to a customized reference bandwidth. |
| `ip ospf cost cost` | Manually override and assign an explicit OSPF cost metric on an interface. |
| `clear ip ospf process` | Restart active OSPF routing processes to force new router ID election and neighbor adjacency formation. |
| `show ip ospf neighbor` | View discovered OSPF neighbors, priorities, operational states (e.g., FULL/DR/BDR), dead timers, and local interfaces. |
| `show ip protocols` | Display active OSPF process parameters, assigned router ID, routing information sources, and advertised networks. |
| `show ip ospf interface brief` | Brief summary of OSPF-enabled interfaces, process ID, area, cost, state, and neighbor counts. |
| `show ip ospf interface [interface-id]` | Display detailed OSPF interface settings including network type, cost, and timer values. |
| `show ip ospf database` | View summary of the OSPF Link-State Database (LSDB). |
| `show ipv6 protocols` | Briefly inspect OSPFv3 process IDs, router IDs, and enabled IPv6 interfaces. |

---

## 15. Secure Access & Device Hardening
Configures local user credentials, administrative privilege levels, password encryption, SSH management, and VTY/Console line security.

| Command | Description |
| :--- | :--- |
| `username name [privilege level] secret password` | Create a local user account with an encrypted secret password and optional privilege level (0–15). |
| `enable secret password` | Set an encrypted password for accessing Privileged EXEC mode (overrides plain `enable password`). |
| `service password-encryption` | Encrypt all plain-text passwords stored in the configuration file. |
| `ip domain name domain-name` | Configure a DNS domain name required for generating SSH RSA keys. |
| `crypto key generate rsa general-keys [modulus bits]` | Generate RSA key pairs required to enable the SSH server (e.g., 2048 or 4096 bits). |
| `ip ssh version 2` | Force the router or switch to use SSH Version 2 exclusively. |
| `transport input ssh` | Restrict virtual terminal lines (VTY) to accept SSH connections only (disables clear-text Telnet). |
| `transport input {ssh \| telnet \| none \| all}` | Specify permitted inbound remote management protocols on VTY lines. |
| `login local` | Configure line authentication (Console or VTY) to require credentials defined in the local user database. |
| `aaa new-model` | Enable Authentication, Authorization, and Accounting (AAA) globally on the device. |
| `access-class ACL_num in` | Apply an Access Control List to VTY lines to restrict remote CLI management to authorized IP addresses. |
| `exec-timeout minutes [seconds]` | Set the inactive session timeout period before automatically logging off a CLI line. |
| `logging synchronous` | Prevent system console log messages from interrupting typed CLI commands. |
| `show ip ssh` | Display SSH server status, enabled version, and global parameter settings. |
| `show ssh` | View active incoming SSH control and data connections and connected users. |

---
 

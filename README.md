# Cisco IOS Commands Cheatsheet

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

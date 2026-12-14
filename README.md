# Cyber Security Home Lab

A virtual lab for practising network segmentation, monitoring and detection,
built to apply my CCNA and operating systems knowledge.

## Plan
1. Segmented network with an OPNsense firewall (in progress)
2. Log monitoring and attack detection with Wazuh (planned)
3. Python tool to flag repeated failed logins (planned)

## Tools
VirtualBox, OPNsense, Ubuntu Server, Kali Linux

## Network design

| Adapter (OPNsense) | VirtualBox setting | OPNsense role | Address |

| 1 | NAT | WAN (em0) | DHCP from VirtualBox |
| 2 | Internal network `usernet` | LAN (em1) | 192.168.10.1/24, DHCP .100-.200 |
| 3 | Internal network `servernet` | OPT1 (em2) | 192.168.20.1/24, DHCP .100-.200 |

- Kali (user/attacker machine): Adapter 1 on `usernet`
- Ubuntu Server (target): Adapter 1 on `servernet`
  
<img width="2720" height="1000" alt="network_diagram" src="https://github.com/user-attachments/assets/d63deeb6-3b66-47ac-b1cb-0677cf534bcc" />

## Progress log

### [14/12/2026]: Stage 1 setup

**Done**
- Created an Ubuntu Server VM from a pre-built VDI image [and took a snapshot]
- Installed OPNsense in VirtualBox with three network adapters
- Assigned interfaces and set static addresses and DHCP servers for the LAN and OPT1 networks
- Set up Kali on `usernet`, confirmed it received an address from OPNsense, and could ping the firewall and browse the internet
- Reached the OPNsense web GUI from Kali

**Problems and fixes**

| Console login failed after installation | The `installer` login only works on the live ISO | Logged in as `root` with the password set during install, after removing the ISO |
| Unsure how to answer prompts on interface setup (LAGG, VLAN, IPv6 WAN tracking, DHCP) | Prompts differ for WAN and internal interfaces | Answered no to LAGG, VLAN and IPv6 tracking; used DHCP client on WAN only, and static addresses plus a DHCP server on LAN and OPT1 |
| Could not type `\|` on the OPNsense console | Console uses a US keyboard layout | Used commands without pipes (`sockstat -p 443`) |
| Kali not in VirtualBox's OS list | No Kali entry | Selected Linux, Debian (64-bit) |
| Web GUI timed out over HTTPS while HTTP returned "forbidden" | [Not conclusively found] `sockstat -4` showed no listener on 443, though a listener may have been hiding on IPv6 | Restarted the web GUI and tried the bare IP in Firefox, which loaded the GUI over HTTP |

**Known limitation:** the GUI is currently reached over HTTP on an isolated
internal virtual network, so login details are unencrypted. This is acceptable
for a lab, but I would use HTTPS in a real deployment.

**What I learned**
- Internal networks in VirtualBox must be spelled the same on both VMs
- OPNsense names interfaces after adapter order (em0, em1, em2)
- Troubleshooting from several angles (ping, curl, sockstat) helps isolate whether
  a fault is on the network or the service

## Next steps
- Enable OPT1 and confirm the Ubuntu VM receives a 192.168.20.x address
- Record baseline connectivity tests (before rules)
- Write firewall rules between user and server networks
- Record the results (after rules)
- Snapshot each stage

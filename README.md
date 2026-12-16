# Cyber Security Home Lab

A virtual lab for practising network segmentation, monitoring and detection,
built to apply my CCNA and operating systems knowledge.

## Plan
1. Segmented network with an OPNsense firewall (**complete**)
2. Log monitoring and attack detection with Wazuh (planned)
3. Python tool to flag repeated failed logins (planned)

## Tools
VirtualBox, OPNsense, Ubuntu Server, Kali Linux

## Network design
- Kali (user/attacker machine): Adapter 1 on `usernet`
- Ubuntu Server (target): Adapter 1 on `servernet`

<img width="2720" height="1000" alt="Network diagram of the home lab" src="https://github.com/user-attachments/assets/d63deeb6-3b66-47ac-b1cb-0677cf534bcc" />

The console menu below shows the three interface addresses on OPNsense.

<img width="727" height="248" alt="opnsense_console" src="https://github.com/user-attachments/assets/78cda0a0-8663-433d-b1ef-3d543017eed9" />


## Stage 1: Network segmentation

### Firewall rules

Rules on the LAN interface, checked from the top down:
1. Pass ICMP from `LAN net` to `OPT1 net`, so ping to the servers is allowed
2. Block everything else from `LAN net` to `OPT1 net` (logged)
3. Default rule: pass `LAN net` to any, for internet access

The block rule has to sit above the default allow rule, or it never gets matched.

<img width="1920" height="788" alt="rules" src="https://github.com/user-attachments/assets/deacce49-2810-43f7-a079-0217cbc32093" />


### Testing from Kali to Ubuntu (192.168.20.176)

Before the rules, both ping and a web request to the test server succeeded.

<img width="1274" height="906" alt="before_block" src="https://github.com/user-attachments/assets/aeccf50e-aaf1-47a4-bb26-7c048e202c92" />


After the rules, ping still replies but the web request times out.

<img width="639" height="432" alt="after_block" src="https://github.com/user-attachments/assets/dc39e84d-6021-4dda-bacc-c0650666d449" />

The blocked request shows up in the firewall's live log.

<img width="1544" height="210" alt="live_log_entry" src="https://github.com/user-attachments/assets/c6d0854c-08dd-46ba-84dd-291f770b6239" />

## Progress log

### [date]: Stage 1 setup and testing

**Done**
- Created an Ubuntu Server VM from a pre-built image and took a clean snapshot
- Installed OPNsense in VirtualBox with three network adapters
- Assigned interfaces and set static addresses and DHCP servers for the LAN and OPT1 networks
- Set up Kali on `usernet`, confirmed it received an address from OPNsense, and could ping the firewall and browse the internet
- Reached the OPNsense web GUI from Kali
- Put Ubuntu on `servernet` and fixed its IPv4 configuration
- Recorded baseline connectivity, wrote firewall rules between the two networks and tested the results

**Problems and fixes**

**1. Console login failed after installation**
- Cause: the `installer` login only works on the live ISO
- Fix: logged in as `root` after removing the ISO

**2. Unsure how to answer the interface setup prompts (LAGG, VLAN, IPv6 tracking, DHCP)**
- Cause: the prompts differ for WAN and internal interfaces
- Fix: said no to LAGG, VLAN and IPv6 tracking, used a DHCP client on WAN only, and set static addresses plus a DHCP server on LAN and OPT1

**3. Could not type the pipe character on the OPNsense console**
- Cause: the console uses a US keyboard layout
- Fix: used commands that don't need pipes, such as `sockstat -p 443`

**4. Web GUI timed out over HTTPS while HTTP returned "forbidden"**
- Cause: not conclusively found. `sockstat -4` showed no listener on port 443, though one may have been on IPv6
- Fix: restarted the web GUI and entered the bare IP address in Firefox, which loaded the GUI

**5. Ubuntu only had an IPv6 address on `servernet`**
- Cause: the pre-built image had no network configuration for IPv4 DHCP, and the usual tools (`dhclient`, netplan, `networking.service`, `nmcli`) were all missing
- Fix: wrote a small `systemd-networkd` config file for the interface with `DHCP=ipv4`, then restarted the service. The interface became routable with a 192.168.20.x address

**6. Could not install a missing network tool**
- Cause: `apt` needs internet, and the server network had no IPv4 address or outbound rule yet
- Fix: avoided the install and used `systemd-networkd`, which was already part of the system

**7. Ubuntu first appeared to be on the wrong network**
- Cause: an address from the 192.168.10.x range was read from the wrong VM
- Fix: checked the hostname and each VM's adapter settings before changing anything

**What I'd do differently**
- Check which VM a command is running on before troubleshooting
- Look at what tools a pre-built image actually includes before following a generic guide

**Known limitation:** the GUI is reached over HTTP on an isolated internal virtual network, so login details are unencrypted. This is acceptable for a lab, but I would use HTTPS in a real deployment.

**What I learned**
- Internal networks in VirtualBox must be spelled the same on both VMs
- OPNsense names interfaces after adapter order (em0, em1, em2)
- Firewall rules are matched top to bottom, so order matters as much as content
- Testing before and after a change shows what the rules actually do
- Checking from several angles (ping, curl, sockstat) helps tell a network fault from a service fault

## Next steps (stage 2)
- Allow outbound internet from `servernet`, while blocking access back to `usernet`
- Install Wazuh and collect logs from the Ubuntu server
- Run test attacks from Kali against my own VM
- Write an incident report on detection and response

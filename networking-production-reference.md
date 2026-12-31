# Networking Production Reference (Cisco IOS)

**Before using on a live network:** commands vary by model and IOS version. All names, addresses and passwords here are examples. Get change approval, back up first, test in a lab, and keep a console route in.

## 1. Safe change procedure

1. Write down the change, the expected result, how you will verify it and how you will undo it.
2. Back up the configuration and record the current state.
3. On remote devices, schedule a safety reboot. If you lock yourself out, it restores the **saved** configuration (and causes an outage while rebooting).
4. Make one change, then verify.
5. Cancel the reboot, save, and record what changed.

```
show running-config
copy running-config tftp:          ! TFTP is unencrypted; use SCP where possible
reload in 10                       ! answer "no" if asked to save
! ...make and test the change...
reload cancel
copy running-config startup-config
```

## 2. Fundamentals

| Term | Meaning |
|---|---|
| LAN / WAN | Local network / network linking separate sites |
| NIC | Network interface controller (adapter) |
| Bandwidth | Link capacity |
| Throughput | Rate actually achieved |
| Latency | Delay between points |
| MTU | Largest packet a link carries without fragmentation |
| QoS | Prioritising traffic during congestion |

**Topologies:** star (most LANs), mesh (redundant links), ring, bus (legacy).

**Media:** UTP, shielded twisted pair, fibre (single-mode for long runs, multimode for short), coaxial.

**Connectors:** RJ-45 (strictly 8P8C) for Ethernet, RJ-11 telephone, LC and SC fibre (ST older), BNC coaxial.

**Copper cables:** straight-through has the same standard at both ends. Crossover has T568A at one end and T568B at the other. Most modern ports detect this automatically (Auto-MDIX).

## 3. Models

| OSI layer | Function | Check when troubleshooting |
|---|---|---|
| 7 Application | Services to applications | Service running, DNS name |
| 6 Presentation | Data format, encryption | Certificates, encoding |
| 5 Session | Managing conversations | Timeouts |
| 4 Transport | TCP (reliable, ordered), UDP (no delivery guarantee) | Ports, firewall |
| 3 Network | IP and routing | Address, gateway, routes |
| 2 Data link | Frames, MAC, VLANs | VLAN, trunk, MAC table |
| 1 Physical | Signals and media | Cable, lights, power |

**TCP/IP:** Application, Transport, Internet, Link. An IP **packet** travels inside an Ethernet **frame** (source and destination MAC, type, payload, FCS).

## 4. Addressing

| Prefix | Mask | Total | Usable |
|---|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

/31 is used on point-to-point links and /32 for a single host.

**Example:** 192.168.5.70/26 is in network 192.168.5.64; hosts .65 to .126; broadcast .127.

**Private ranges:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16. A 169.254.x.x address usually means DHCP failed.

**IPv6:** 128 bits in hexadecimal, for example 2001:db8:1::10. LANs normally use /64. Multicast replaces broadcast.

## 5. Secure a new device

```
configure terminal
 hostname SW-HQ-01
 enable secret <strong-password>
 username netadmin privilege 15 secret <strong-password>
 ip domain-name example.internal
 crypto key generate rsa modulus 2048
 ip ssh version 2
 login block-for 120 attempts 3 within 60
 banner motd #Authorised access only#
 line console 0
  login local
  exec-timeout 10 0
 line vty 0 15
  login local
  transport input ssh
  exec-timeout 10 0
end
```

### Switch management address

```
configure terminal
 vlan 99
  name MGMT
 interface vlan 99
  ip address 192.168.99.2 255.255.255.0
  no shutdown
 ip default-gateway 192.168.99.1
end
```

### Time and logging

```
configure terminal
 service timestamps log datetime msec
 ntp server 192.168.99.10
 logging host 192.168.99.11
end
```

## 6. Switching

### VLANs and access ports

```
configure terminal
 vlan 10
  name HR
 interface range fa0/1-5
  switchport mode access
  switchport access vlan 10
  spanning-tree portfast
  spanning-tree bpduguard enable
end
```

Use PortFast only on ports to end devices.

### Trunk

```
configure terminal
 vlan 999
  name UNUSED
 interface g0/1
  switchport mode trunk
  switchport trunk native vlan 999
  switchport trunk allowed vlan 10,20,30,40,99
  switchport nonegotiate
end
```

Match the native VLAN on both ends. Later, use `switchport trunk allowed vlan add 50`; leaving out `add` **replaces** the list.

### Unused ports and port security

```
configure terminal
 interface range fa0/20-24
  switchport mode access
  switchport access vlan 999
  shutdown
 interface fa0/1
  switchport port-security
  switchport port-security maximum 2
  switchport port-security mac-address sticky
  switchport port-security violation restrict
end
```

### Block rogue DHCP servers

```
configure terminal
 ip dhcp snooping
 ip dhcp snooping vlan 10,20,30,40
 no ip dhcp snooping information option
 interface g0/1                     ! port towards the real DHCP server
  ip dhcp snooping trust
end
```

### Redundant links

Spanning Tree Protocol (STP) prevents Layer 2 loops; do not disable it. (STP also means shielded twisted pair in cabling.) To bundle two links, configure both ends:

```
configure terminal
 interface range g0/1-2
  channel-group 1 mode active
 interface port-channel 1
  switchport mode trunk
end
```

## 7. Routing and services

### Inter-VLAN routing (router-on-a-stick)

```
configure terminal
 interface g0/0
  no shutdown
 interface g0/0.10
  encapsulation dot1Q 10
  ip address 192.168.10.1 255.255.255.192
 interface g0/0.20
  encapsulation dot1Q 20
  ip address 192.168.10.65 255.255.255.192
end
```

Add one subinterface per VLAN, including management. Larger sites usually route on a Layer 3 switch.

### DHCP

```
configure terminal
 ip dhcp excluded-address 192.168.10.1 192.168.10.5
 ip dhcp pool HR
  network 192.168.10.0 255.255.255.192
  default-router 192.168.10.1
  dns-server 192.168.99.10
end
```

For a DHCP server in another network, add `ip helper-address <server-ip>` to the client-facing interface.

### Static, default and OSPF routes

```
configure terminal
 ip route 10.20.0.0 255.255.0.0 10.0.0.2
 ip route 0.0.0.0 0.0.0.0 203.0.113.2
 router ospf 1
  router-id 1.1.1.1
  passive-interface g0/0.10
  network 192.168.10.0 0.0.0.255 area 0
end
```

BGP exchanges routes between autonomous systems, such as an organisation and its providers.

### NAT (many private hosts, one public address)

```
configure terminal
 ip access-list standard NAT-LAN
  permit 192.168.10.0 0.0.0.255
 interface g0/0.10
  ip nat inside
 interface g0/1
  ip nat outside
 ip nat inside source list NAT-LAN interface g0/1 overload
end
```

NAT is not a firewall.

### Keep guests out of internal networks

```
configure terminal
 ip access-list extended GUEST-IN
  permit udp any eq bootpc any eq bootps
  deny ip any 10.0.0.0 0.255.255.255
  deny ip any 172.16.0.0 0.15.255.255
  deny ip any 192.168.0.0 0.0.255.255
  permit ip 192.168.50.0 0.0.0.255 any
 interface g0/0.50
  ip access-group GUEST-IN in
end
```

Rules are read top down, with an implicit deny at the end. If guests use an internal DNS server, permit it above the deny lines.

### Wireless

Use WPA3 where supported, otherwise WPA2 with AES. Prefer individual logins (802.1X) for staff, and isolate guests.

## 8. Troubleshooting

Work upwards: cable and power, VLAN and trunk, IP and gateway, routing, then DNS and application.

| Question | Command |
|---|---|
| Which interfaces are up? | `show ip interface brief` |
| Port state, speed, VLAN? | `show interfaces status` |
| Errors on a port? | `show interfaces g0/1` |
| VLAN membership? | `show vlan brief` |
| Trunk working? | `show interfaces trunk` |
| Where is a MAC address? | `show mac address-table` |
| IP to MAC? | `show arp` |
| Route present? | `show ip route` |
| What is connected? | `show cdp neighbors detail` |
| DHCP leases and conflicts? | `show ip dhcp binding`, `show ip dhcp conflict` |
| ACL hits? | `show access-lists` |
| NAT working? | `show ip nat translations` |
| Recent events? | `show logging` |

Avoid `debug` on busy production devices unless approved. Stop it with `undebug all`.

## Access Control Lists

- It's an access control list on a router which says which traffic to permit or deny.
- Rules are read top to bottom, and the first match wins.
- Every ACL ends with a hidden deny everything.
- An extended ACL can match both the source and the destination

# ACL Notes (Cisco IOS)

**Purpose:** an Access Control List filters traffic by permitting or denying it.

## Rules

- Read top to bottom; the first match wins.
- An implicit `deny` sits at the end.
- Put specific rules above general ones.
- One ACL per interface, per direction, per protocol.
- `in` filters traffic entering the router interface; `out` filters traffic leaving it.

## Types

| Type | Matches | Numbers | Usual placement |
|---|---|---|---|
| Standard | Source address only | 1-99, 1300-1999 | Near the destination |
| Extended | Protocol, source, destination, ports | 100-199, 2000-2699 | Near the source |

## Wildcard masks

Subtract the subnet mask from 255.255.255.255. A 0 bit must match; a 1 bit is ignored.

| Prefix | Wildcard |
|---|---|
| /24 | 0.0.0.255 |
| /26 | 0.0.0.63 |
| /30 | 0.0.0.3 |

`host 192.168.10.130` means one address; `any` means all.

## Standard ACL: only IT may log in to the router remotely

```text
configure terminal
 access-list 10 permit 192.168.10.128 0.0.0.63 - Creates standard ACL number 10, allowing source addresses .128 to .191, which is the IT block.
 line vty 0 4 - selets the 5 virtual terminals (0-4) used for remote logins.
access-class 10 in - Applies ACL 10 to logins coming into those lines.

end
```

## Extended ACL: block Sales from a web server, allow everything else

```text
configure terminal
 ip access-list extended SALES-WEB
  deny tcp 192.168.10.192 0.0.0.63 host 8.8.8.8 eq 80
  permit ip any any
 interface g0/0.40
  ip access-group SALES-WEB in
end
```

An interface takes one ACL per direction. Applying another in the same direction replaces the first.

## Verify

```text
show access-lists
show ip interface g0/0.40
```

## Remove

```text
configure terminal
 interface g0/0.40
  no ip access-group SALES-WEB in
 exit
 no ip access-list extended SALES-WEB
end
```

Remove an ACL from its interface before deleting it.


# SSH

- Allows remote management of router instead of using a console cable
- It encrypts the session unlike telnet, which sends passwords in readable texts.

## ROUTER SSH configuration

```
ip domain-name company.local - 
username netadmin secret Lab@123456
enable secret Enable@123456
crypto key generate rsa


```
## Common mistakes

- Forgetting the final `permit`.
- Using a subnet mask instead of a wildcard mask.
- Choosing the wrong direction.
- Locking yourself out of a remote device.


**Windows client:**

```
ipconfig /all
ipconfig /release
ipconfig /renew
ping 192.168.10.1
tracert 8.8.8.8
nslookup example.com
```

## 9. Handover checklist

- [ ] Diagram, port map and IP plan are current.
- [ ] Configuration is saved and backed up, and a restore has been tested.
- [ ] Default and shared passwords are gone; credentials are stored securely.
- [ ] Management is by SSH only and limited to trusted networks.
- [ ] Firmware is supported and patched.
- [ ] Monitoring, logging and time sync work.
- [ ] Change record is complete.

*Based on your study notes, which drew on NETWORKING-LAB.pdf; the original manual was not reviewed for this update. Commands have not been run on your equipment.*

# Switch Security Notes for Cisco IOS

## 1. Why protect the switch

Anyone who can reach a network socket reaches the switch before any router ACL. The goal: each port allows only what it is meant to do.

| Threat | What happens | Defence |
|---|---|---|
| Unknown device plugged in | It joins the network | Shut unused ports, port security |
| MAC flooding | The MAC table fills and the switch floods traffic | Port security |
| Extra switch or loop | Spanning tree changes or broadcast storm | STP, BPDU Guard |
| Rogue DHCP server | PCs receive a false gateway or DNS | DHCP snooping |
| Unwanted trunk | An attacker reaches several VLANs | Fixed access ports, no trunk negotiation |

## 2. How a switch learns

A switch reads the **source MAC address** of each frame and records it against the port in its **MAC address table**. If it does not know a destination, it floods the frame to the other ports in that VLAN.

## 3. Unused ports

Check which ports are really unused (`show interfaces status`) before shutting any.

```text
configure terminal
 vlan 999
  name UNUSED
 interface range fa0/10-20
  switchport mode access
  switchport access vlan 999
  shutdown
end
```

## 4. Access ports and trunks

Fix each port's role so that a device cannot negotiate a trunk.

```text
configure terminal
 interface fa0/1
  switchport mode access
  switchport nonegotiate
 interface g0/1
  switchport mode trunk
  switchport trunk allowed vlan 10,20,30,40
end
```

The list must include every VLAN the link needs, or those VLANs stop working.

## 5. Port security

Limits which and how many MAC addresses a port accepts. It is set here on access ports.

```text
configure terminal
 interface fa0/1
  switchport mode access
  switchport port-security
  switchport port-security maximum 1
  switchport port-security mac-address sticky
  switchport port-security violation shutdown
end
copy running-config startup-config
```

The line `switchport port-security` on its own turns the feature on. The other lines only set its behaviour.

### Ways to define allowed addresses

| Type | How | Kept after restart |
|---|---|---|
| Static | `switchport port-security mac-address 0011.2233.4455` | If saved |
| Dynamic | Learned automatically | No |
| Sticky | Learned and written to the running configuration | If saved |

### Violation modes

| Mode | Unknown traffic | Counted or logged | Port stays up |
|---|---|---|---|
| protect | Dropped | No | Yes |
| restrict | Dropped | Yes | Yes |
| shutdown (default) | Dropped | Yes | No (err-disabled) |

### Recovering an err-disabled port

Remove the unknown device first.

```text
configure terminal
 interface fa0/1
  shutdown
  no shutdown
end
```

To replace a legitimate PC, remove the old sticky address:

```text
configure terminal
 interface fa0/1
  no switchport port-security mac-address sticky <old-mac>
end
```

## 6. STP, PortFast and BPDU Guard

**STP** prevents loops between switches by blocking redundant links until they are needed. It elects a **root bridge** (the lowest bridge ID) and keeps the best path to it. Do not disable it.

**BPDUs** are the messages switches exchange for STP.

- **PortFast:** a port to an end device starts forwarding at once. Use it only for end devices.
- **BPDU Guard:** disables such a port if a BPDU arrives.

```text
configure terminal
 interface range fa0/1-9
  spanning-tree portfast
  spanning-tree bpduguard enable
end
```

A simple unmanaged switch may send no BPDUs, so BPDU Guard may not catch it. Port security with a low maximum helps there.

## 7. DHCP snooping

DHCP server replies are accepted only on **trusted** ports. All other ports are untrusted.

```text
configure terminal
 ip dhcp snooping
 ip dhcp snooping vlan 10,20,30,40
 no ip dhcp snooping information option
 interface g0/1
  ip dhcp snooping trust
end
```

`g0/1` must be the port towards the real DHCP server. The `information option` line stops the switch adding option 82, which a router acting as DHCP server may reject.

## 8. Verify

```text
show port-security
show port-security interface fa0/1
show port-security address
show interfaces status
show interfaces trunk
show spanning-tree
show ip dhcp snooping
show mac address-table
```

## 9. Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Port is err-disabled | Port security or BPDU Guard | `show port-security interface`, logs |
| New PC cannot connect | Old MAC still allowed | `show port-security address` |
| No DHCP after snooping | Server-side port not trusted | `show ip dhcp snooping` |
| VLAN stopped working | Missing from the trunk list | `show interfaces trunk` |
| AP clients cause violations | Several MACs behind one port | Raise the maximum for that port |

Do not set a maximum of 1 on a port that serves an access point, phone with PC, or another switch.

## 10. Check yourself

1. Which command actually turns port security on?
2. What is the default violation mode?
3. What is the difference between restrict and protect?
4. Why use BPDU Guard on PC ports?
5. Which ports should DHCP snooping trust?

## Answers

1. `switchport port-security`.
2. Shutdown.
3. Both drop unknown traffic; restrict also counts and logs it.
4. A PC port should never receive BPDUs.
5. Those leading to the legitimate DHCP server.

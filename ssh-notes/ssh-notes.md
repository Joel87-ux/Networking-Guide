# SSH (Secure Shell) Notes for Cisco IOS

## 1. What SSH is

SSH is a protocol for logging in to and managing a device across a network through an encrypted session. A network technician uses it to configure routers and switches without walking to them with a console cable.

- Transport: TCP
- Port: 22
- Roles: the **client** (your PC) starts the connection; the **server** (router or switch) accepts it.

### SSH compared with other access methods

| Method | Port | Encrypted | Needs a working network | Typical use |
|---|---|---|---|---|
| Console cable | none | not needed (direct cable) | No | First setup and recovery |
| Telnet | TCP 23 | No | Yes | Legacy only; avoid |
| SSH | TCP 22 | Yes | Yes | Normal remote management |

With Telnet, anyone capturing the traffic can read your username, password and commands.

## 2. How an SSH connection works

1. **TCP connection:** the client connects to port 22 on the server.
2. **Version and algorithm agreement:** both sides choose what they both support.
3. **Key exchange:** they calculate a shared session key without sending that key across the network.
4. **Server identity:** the server proves it holds the private half of its **host key**.
5. **User login:** inside the encrypted channel, you give your username and password (or a key).
6. **Session:** commands and output travel encrypted.

### Key ideas

| Term | Meaning |
|---|---|
| Symmetric encryption | One shared session key encrypts the data; it is fast |
| Asymmetric keys | A public and private pair; here the server's RSA pair proves identity |
| Public key | Safe to share |
| Private key | Never leaves the device |
| Host key | The server's identity. A client warns you if it changes unexpectedly |
| Hashing | Checks that data was not altered |

A changed host-key warning can mean the device was replaced or re-keyed, or that someone is intercepting you. Find out which before continuing.

## 3. What a Cisco device needs

1. A reachable IP address.
2. A hostname other than the default.
3. A domain name.
4. RSA keys (2048 bits or more).
5. A user account.
6. A privileged password (`enable secret`).
7. vty lines that use local login and accept SSH.

The hostname and domain name are combined to name the keys, which is why they are set first. Your IOS image must also support encryption (often shown by `k9` in the image name).

## 4. Router configuration

```text
enable
configure terminal
hostname R1
ip domain-name company.local
username netadmin secret <strong-password>
enable secret <another-strong-password>
crypto key generate rsa
```

Enter `2048` when asked for the modulus size.

```text
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3
line vty 0 15
 login local
 transport input ssh
 exec-timeout 10 0
end
copy running-config startup-config
```

### Line by line

| Command | Purpose |
|---|---|
| `username ... secret` | Creates an account with a hashed password |
| `enable secret` | Protects privileged mode |
| `crypto key generate rsa` | Creates the key pair |
| `ip ssh version 2` | Accepts only version 2 |
| `ip ssh time-out 60` | Seconds allowed to complete the SSH negotiation |
| `ip ssh authentication-retries 3` | Limits password retries per connection |
| `line vty 0 15` | Selects the remote login lines (some devices have only 0 to 4) |
| `login local` | Uses the device's own user accounts |
| `transport input ssh` | Refuses Telnet |
| `exec-timeout 10 0` | Closes a session idle for 10 minutes |

## 5. Restrict who may connect

Allow only the IT network (192.168.10.128/26):

```text
configure terminal
 access-list 10 permit 192.168.10.128 0.0.0.63
 line vty 0 15
  access-class 10 in
end
```

## 6. SSH on a Layer 2 switch

A Layer 2 switch gets a management address on a VLAN interface. This example uses a new management VLAN 99; the router also needs a `g0/0.99` subinterface, and the trunk must carry VLAN 99.

```text
! Switch
configure terminal
 vlan 99
  name MGMT
 interface vlan 99
  ip address 192.168.99.2 255.255.255.0
  no shutdown
 ip default-gateway 192.168.99.1
end

! Router
configure terminal
 interface g0/0.99
  encapsulation dot1Q 99
  ip address 192.168.99.1 255.255.255.0
end
```

Then repeat sections 4 and 5 on the switch.

## 7. Connect and verify

From a PC:

```text
ssh -l netadmin 192.168.10.129        (Packet Tracer)
ssh netadmin@192.168.10.129           (Windows, Linux, macOS)
```

On the device:

```text
show ip ssh              version and settings
show ssh                 active sessions
show users               who is logged in
show access-lists        ACL matches
show crypto key mypubkey rsa
```

## 8. Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Ping fails | Addressing, VLAN or routing | `show ip interface brief`, gateway |
| Connection refused | No keys, SSH not allowed on lines, or ACL | `show ip ssh`, `show run` |
| Login rejected | Wrong credentials or missing `login local` | `show run` |
| Keys will not generate | Default hostname or no domain name | Set both |
| All lines busy | Sessions left open | `show users`, `exec-timeout` |

## 9. Security good practice

- Give each person their own account.
- Use long passwords and never reuse the examples in notes.
- Limit access to the management or IT network.
- Slow down guessing: `login block-for 120 attempts 3 within 60`.
- Keep the device software patched.
- Test a new SSH login **before** closing your current session or leaving the site.

## 10. Check yourself

1. Why is Telnet unsafe?
2. Which port does SSH use?
3. Why set a domain name before generating keys?
4. What does `transport input ssh` do?
5. What is the difference between `access-class` and `access-group`?

## Answers

1. It sends everything, including passwords, unencrypted.
2. TCP 22.
3. The key pair is named from the hostname and domain name.
4. Allows only SSH on those lines.
5. `access-class` controls logins to the device's lines; `access-group` filters traffic on an interface.

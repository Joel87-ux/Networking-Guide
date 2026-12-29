# 1. NETWORKING FUNDAMENTALS

## What is a computer network?

A computer network is a group of connected devices that communicate and share resources such as files, printers and internet access.

## Types of networks

- **LAN (Local Area Network):** Connects devices within a limited geographical area, such as an office or school.
- **WAN (Wide Area Network):** Connects networks over large geographical areas.
- **WLAN (Wireless Local Area Network):** A LAN that uses wireless communication, usually Wi-Fi.

## Common networking devices

- **Router:** Connects different networks and forwards data between them.
- **Switch:** Connects devices within a LAN.
- **Access Point:** Allows wireless devices to connect to a wired network.
- **Ethernet Cable:** Provides a physical connection between network devices.

---

# 2. OSI MODEL

The OSI (Open Systems Interconnection) model is a seven-layer framework used to understand how data travels through a network.

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Provides network services to applications |
| 6 | Presentation | Data formatting, encryption and compression |
| 5 | Session | Establishes and manages communication sessions |
| 4 | Transport | End-to-end data delivery |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Local delivery using MAC addresses |
| 1 | Physical | Transmits raw bits through physical media |

## Data units (PDUs)

- Layers 7–5: Data
- Layer 4: Segment (TCP) or Datagram (UDP)
- Layer 3: Packet
- Layer 2: Frame
- Layer 1: Bits

## Encapsulation

Encapsulation occurs when each network layer adds its own information to data as it moves down the sender's network stack.

At the receiving device, the information is removed through a process called **decapsulation**.

---

# 3. TCP/IP MODEL

The TCP/IP model describes the architecture used by the internet.

It has four layers:

| Layer | Function |
|---|---|
| Application | Provides network services to applications |
| Transport | Handles communication between devices |
| Internet | Handles IP addressing and routing |
| Network Access | Handles local network transmission |

## TCP vs UDP

**TCP (Transmission Control Protocol)**

- Connection-oriented.
- Provides reliable delivery.
- Maintains data order.
- Retransmits lost data when necessary.

**UDP (User Datagram Protocol)**

- Connectionless.
- Has less communication overhead.
- Does not guarantee delivery.
- Does not guarantee packet order.

---

# 4. IPv4 ADDRESSING

## What is IPv4?

IPv4 stands for Internet Protocol version 4.

It is an addressing system used to identify devices on IP networks.

Characteristics:

- 32 bits long.
- Divided into four octets.
- Each octet ranges from 0 to 255.
- Octets are separated by dots.

Example:

`192.168.4.35`

## Private IPv4 address ranges

Private IP addresses are used within local networks.

| Range | Address Block |
|---|---|
| 10 range | 10.0.0.0 – 10.255.255.255 |
| 172 range | 172.16.0.0 – 172.31.255.255 |
| 192.168 range | 192.168.0.0 – 192.168.255.255 |

Example of a public IP address:

`8.8.8.8`

## Subnet masks

A subnet mask identifies the network and host portions of an IP address.

- Network bits are represented by 1.
- Host bits are represented by 0.

Examples:

| CIDR | Subnet Mask |
|---|---|
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |

## Important subnetting formulas

**Host bits**

`32 - prefix length`

**Total addresses**

`2^(host bits)`

**Usable host addresses**

`2^(host bits) - 2`

**Block size**

`256 - interesting subnet mask octet`

## Network address types

1. **Network address:** First address in a subnet.
2. **First usable host:** Network address + 1.
3. **Last usable host:** Broadcast address - 1.
4. **Broadcast address:** Last address in a subnet.

## Common subnet sizes

| CIDR | Host Bits | Total Addresses | Usable Hosts |
|---|---:|---:|---:|
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /27 | 5 | 32 | 30 |

## Subnetting example: /25

Network: `192.168.10.0/25`

Block size:

`256 - 128 = 128`

Subnets:

- 192.168.10.0/25
- 192.168.10.128/25

First subnet:

| Address Type | Address |
|---|---|
| Network | .0 |
| First usable | .1 |
| Last usable | .126 |
| Broadcast | .127 |

Second subnet:

| Address Type | Address |
|---|---|
| Network | .128 |
| First usable | .129 |
| Last usable | .254 |
| Broadcast | .255 |

## Subnetting example: /26

Network: `192.168.80.0/26`

Block size:

`256 - 192 = 64`

Subnet boundaries:

- .0
- .64
- .128
- .192

Second subnet:

`192.168.80.64/26`

| Address Type | Address |
|---|---|
| Network | .64 |
| First usable | .65 |
| Last usable | .126 |
| Broadcast | .127 |

Usable hosts:

`2^6 - 2 = 62`

## Subnetting example: /27

Network: `192.168.90.0/27`

Block size:

`256 - 224 = 32`

Subnet boundaries:

- .0
- .32
- .64
- .96
- .128
- .160
- .192
- .224

Third subnet:

`192.168.90.64/27`

| Address Type | Address |
|---|---|
| Network | .64 |
| First usable | .65 |
| Last usable | .94 |
| Broadcast | .95 |

Usable hosts:

`2^5 - 2 = 30`

## Default gateway

A default gateway is usually the IP address of a router on a local network.

Devices use it to communicate with destinations outside their local network.

Example:

`192.168.4.1`

## Practical Windows commands

### Display IP configuration

```powershell
ipconfig
```


# HTTP/HTTPS

- HTTPS -uses TLS encryption to protect information exchanged between the browser and the server.
- HTTP defines how web and web server communicate.
- 

|HTTP|HTTPS|
|---|---|
|Not encrypted by default|Uses TLS encryption|
|Less secure|More secure|
|Uses port 80 by default|uses port 443 by default|


# PORT

- A port is a logical communication endpoint that helps computer direct traffic to the correct service.


## Common network Ports

1. 20,21 FTP - used for file transfer
2. 22 SSH - Used for secure remote access
3. 23 Telnet - remote access(unencrypted)
4. 25 SMTP - sending mail
5. 53 DNS - Domain name resolution
6. 67,68 DHCP - Automatic IP configuration.
7. 80 HTTP - Web communication
8. 443 https secure web communication


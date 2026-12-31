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
 access-list 10 permit 192.168.10.128 0.0.0.63
 line vty 0 4
  access-class 10 in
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

## Common mistakes

- Forgetting the final `permit`.
- Using a subnet mask instead of a wildcard mask.
- Choosing the wrong direction.
- Locking yourself out of a remote device.

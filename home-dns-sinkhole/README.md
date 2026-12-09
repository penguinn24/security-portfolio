# Home Network DNS Sinkhole

A DNS filtering project using AdGuard Home to block ad and unwanted domains.
I originally built it on a Raspberry Pi (no longer running) and later
recreated the DNS filtering in virtual machines.

## Goal
Block ads and malicious domains at the DNS level, and learn to read DNS logs.

## Original Build (Raspberry Pi)

**Used:** Raspberry Pi 4, Ubuntu Server, AdGuard Home, WireGuard

- Installed Ubuntu Server and reserved its IP address so it wouldn't change
- Installed AdGuard Home and pointed my network's DNS at it
- Added blocklists and wrote custom filtering rules
- Reviewed query logs and blocked suspicious domains
- Set up WireGuard with a public/private key pair so I could manage AdGuard
  remotely from my laptop

## Recreation (Virtual Machines)

**Used:** VirtualBox, Ubuntu Server, AdGuard Home, Windows 11 client
(VPN not included)

```mermaid
flowchart LR
    A[Windows 11 client] -->|DNS query| B[AdGuard Home<br>on Ubuntu Server]
    B -->|Allowed| C[Upstream DNS]
    B -->|Blocked| D[Returns 0.0.0.0]
```

### Setup
1. Created an Ubuntu Server VM with a bridged network adapter
2. Reserved the server's IP address on my router
3. Installed AdGuard Home using the official install script
4. Disabled the `systemd-resolved` stub listener to free port 53
5. Completed the setup wizard at `http://<server-ip>:3000`
6. Configured blocklists
7. Set the Windows client's DNS to the server's IP

## How It Works
Devices ask AdGuard Home for the IP address of a domain. If the domain is
allowed, AdGuard forwards the request to an upstream DNS server. If it
matches a blocklist, AdGuard answers with `0.0.0.0`, so the connection
never reaches the real server.

## Testing
`doubleclick.net`, a Google-owned advertising domain, is blocked and
resolves to `0.0.0.0`:

<img width="391" height="361" alt="nslookup showing doubleclick.net blocked" src="https://github.com/user-attachments/assets/f64f2d39-e8b1-4a5d-841e-a6a3faed72b5" />



<img width="1179" height="1055" alt="image" src="https://github.com/user-attachments/assets/801e4e06-b4e4-4784-9256-805aca2b688a" />



## What I Learned
I learned how DNS resolution works and how filtering at that layer can stop
unwanted traffic for any device using the server. I also saw how query logs
show which clients are requesting which domains.

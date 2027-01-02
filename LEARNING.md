# Session 1 – How a LAN works
- IP address: a device's address on a network; ARP turns it into a MAC address.
- Subnet mask: says which part of the IP is the network and which part is the host.
- Default gateway: the router; packets for addresses outside my network go to it.
- Why LAN games connect directly: both PCs are on the same network, so packets go
  straight between them with no router in between (tracert showed 1 hop).
- Problem I hit: ping timed out, but arp -a showed the other PC's MAC → the firewall
  was dropping incoming ping on a Public network → I set the network to Private and
  enabled the ICMPv4-In echo rule.
- My LAN: PC 192.168.1.3 / Laptop 192.168.1.6 / ping 3 ms (LAN) vs 3 ms (internet)

# Session 2 – UDP, TCP and ports
- Port: identifies the program on a machine; IP + port = socket address. Unreal default is 7777.
- TCP vs UDP: TCP = handshake, guaranteed and ordered, slower. UDP = no handshake, no guarantee, faster.
- Why games use UDP: position updates are sent constantly, and a resent old update is useless.
- What I saw: UDP send printed 13 with no listener and no error; TCP test to the same port said False.
- netstat: 27036 = steam.exe (PID 20876); 8080 = java.exe (PID 8696, a background service, probably Jenkins).

# Session 3 – Firewall and NAT
- Firewall: blocks incoming traffic unless a rule allows it. A rule matches direction, protocol, port, network profile (Domain/Private/Public) and action. Windows has a host-based firewall; a router acts as a network-based one.
- Opened UDP 7777 (Unreal's default) with an inbound rule on the Private profile only, so a host can receive connections on trusted networks but not on public Wi-Fi. Created it via wf.msc and via New-NetFirewallRule; verified with Get-NetFirewallRule | Get-NetFirewallPortFilter.
- NAT: the router rewrites a private IP:port to its own public IP:port, remembers the connection, and sends replies back. Unsolicited incoming packets have no table entry and are dropped.
- Port forwarding: a permanent router entry that sends public port X to a device's internal IP:port. It needs a stable internal IP (DHCP reservation) and a real public IP.
- CGNAT: the ISP adds a second NAT. I detected it by comparing the router's WAN IP (inside 100.64.0.0/10) with the public IP (different). So port forwarding can't work for me; internet play would need a Steam relay or a cloud dedicated server.
- Result: LAN play is unaffected. A friend on the internet can't reach my PC because the packet is dropped at the ISP's NAT or router, before it reaches the Windows firewall.
- PowerShell commands are Verb-Noun with -Parameters; Get-Help and -WhatIf help me explore safely.

# Session 4 – Seeing packets in Wireshark

## What Wireshark is
A tool that shows the network packets going to and from my PC.

## Lab 1 – Ping (ICMP)
- Pinged my router and saw 4 requests and 4 replies.
- Each ping carried 32 bytes of filler data (`abcd...`).
- A packet is wrapped in layers: Ethernet → IP → ICMP → data.

## Lab 2 – UDP
- Sent `hello from PC` to my router on UDP port 7777.
- Filter used: `udp.port == 7777`
- Windows picked the source port; I chose the destination port.
- The text was readable because it was not encrypted.
- The router replied "Port unreachable": nothing was listening on 7777.

## Lab 3 – TCP
- Connected to my router on port 80 with `Test-NetConnection`.
- Connect: SYN → SYN, ACK → ACK
- Close: FIN, ACK → FIN, ACK → ACK
- No data was sent; it only tested the connection.

## What I learned
- UDP sends without connecting first. TCP connects first.
- Nothing in Wireshark: the problem is on the way to my PC.
- Packet arrives but no response: check my PC's firewall, then the game.

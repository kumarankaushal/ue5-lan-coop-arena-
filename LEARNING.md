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

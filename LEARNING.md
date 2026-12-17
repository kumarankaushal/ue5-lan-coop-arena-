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

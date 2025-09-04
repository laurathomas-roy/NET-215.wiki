# Traffic Observation

**My IP: 192.168.1.122**

## New Terms
- **ICMP Echo**: Ping request packet

### Observing simple capture: Ping the Default Gateway
1) Ping Default Gateway
- use `ipconfig /all` to find default gateway
- while capturing on wireshark, ping

2) Inspect results
- Click on ICMP Ping Request packet

**Source MAC Address:** `1c:69:7a:a6:49:0b`

**Dest. MAC Address:** `00:00:5e:00:01:ca`

- Click on ICMP Ping Response packet

**Source MAC Address:** `0c:59:9c:f7:de:30`

**Dest. MAC Address:** `1c:69:7a:a6:49:0b`

The MAC address of my workstation's NIC is `1c:69:7a:a6:49:0b`. The MAC address of the Default Gateway Router interface is `0c:59:9c:f7:de:30`.

### Observing simple capture: Ping outside LAN  IP addresses
1) Ping `34.174.229.22` with wireshark capture

2) Inspect results
- Click on ICMP Ping Request packet

**Source MAC Address:** `1c:69:7a:a6:49:0b`

**Dest. MAC Address:** `00:00:5e:00:01:ca`

> These are the same as my ICMP ping request packet for my default gateway!

The MAC address of 34.174.229.22 is `4c:6d:58:1a:df:3c`.

### Pinging IP address of neighbor (ping failed)
1) Inspect ICMP Echo in wireshark

**Source MAC address:** `1c:69:7a:a6:49:0b`
**Dest. MAC Address:** `1c:69:7a:a6:49:5d`

My neighbor’s MAC address is `1c:69:7a:a6:49:5d`. I believe the ping failed due to possible network misconfiguration.

![icmp echo headings](https://github.com/user-attachments/assets/e53e7ab5-d45e-483c-abb2-175a9bbe8267)

> "Frame n: This provides general info on the packet"

> "Ethernet: This contains the decode of the bits in the Ethernet Header (Layer 2)"

> "Internet Protocol Version 4: Contains the decode of the IP v4 Header (Layer 3)"

> "Internet Control Message Protocol: Contains the decode of the ICMP Header"

**The field in the Ethernet header that indicates the next header:** 

`eth.type or Type`

**The field in the IPv4 header that indicates the next layer's header:**

`ip.proto or Protocol`

**Looking @ the first 6 bytes in the packet: what is the purpose/role of these bytes?**

`The first 6 bytes are for determining or establishing the Destination address in the Ethernet II header.`
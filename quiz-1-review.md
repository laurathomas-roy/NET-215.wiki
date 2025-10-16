People Do Not Teach Smart People Acronyms

Physical, Data-Link, Network, Transport, Session, Presentation, Application

fibre optic: layer 1

encapsulation

layer 3 header: Network Address

fields in ethernet header: destination, and THEN source

MAC address changes, IP address stays the same

Cache, holds routing information

MAC spoofing: give self a MAC address that is anything of your choice... two security concerns? MiTM (steal credentials, information, etc via unauthorized access, could be by impersonating a known device that is trusted already), access to restricted networks(bypass MAC filtering to gain unauthorized network access), impersonation, 

ARP poisoning: whenever broadcast, send response that you are the machine

ivy league question: routing

**wireshark packet**

OUI: 6 bytes

look @ echo request/reply, look at CORRECT packet

routing protocol: find routes of everything else

steps in doing an ARP: look in cache first, then broadcast request containing sender and destination's IP addresses to find dest MAC address

192.168.2.0/23 
192/168.2.255 (can it be here?)
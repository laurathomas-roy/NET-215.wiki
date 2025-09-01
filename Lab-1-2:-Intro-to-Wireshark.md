### Q1

![packet capture](https://github.com/user-attachments/assets/7afeb848-9187-4d9d-9aa8-b484b919bc1e)

**In the first packet, what is the source (browser) IP address?**
- The source IP address for the first packet is 145.254.160.237.

**What is the destination (webserver) IP address?**
- The destination IP address for the first packet is 65.208.228.223.

**What is the length? (value in length Column)?**
- 62 bytes

`This is the Frame length.  The frame is the packet encapsulated in a layer 2 protocol, in this case Ethernet.  The Packet starts at the IP header and includes the TCP Header and the packet data.`

**What is the length of Frame 1 header (each pair of hex values in the lower frame is a byte)?**
- 62 bytes

**What  is the length of the Ethernet II header?**
- 14 bytes

**TCP header length?**
- 28 bytes

### Q2

In this stream, there are 2 HTTP conversations. To concentrate on the first one, I can set a TCP Conversation filter, making it so I only see the primary TCP conversation occurring, as the second one is an ad pop-up, and I don't need to focus on that. By creating this conversation filter, I can now see the traffic is limited to the two endpoints desired:

<img width="746" height="234" alt="{convo filtering}" src="https://github.com/user-attachments/assets/32a1be81-d4ba-4d21-8b02-3f5897299990" />

**What packet number (left hand column)  does the HTTP protocol show up in?**
- Packet #4

`this is the start of the HTTP conversation!`

**What is the total length of this packet?**
- 533 bytes

**In the HTTP packet, what is the file that will be downloaded?**
- download.html

<img width="627" height="135" alt="{download.html}" src="https://github.com/user-attachments/assets/7d7da648-cbef-488b-b5a0-54a06ef956b6" />

**What is the length of the IP header?**
- 20 bytes

**What is the length of the TCP header?**
- 20 bytes

**What is the length of the Ethernet header?**
- 14 bytes

**What is the length of the http header and data?**
- 479 bytes

### Q3

Now, I will look at some statistics regarding this conversation. This way, I can analyze the differences in normal and abnormal traffic.

<img width="854" height="811" alt="{capfileprop}" src="https://github.com/user-attachments/assets/1ace6237-01ff-4581-85e8-5ad63b4a4f91" />

Looking at the Capture File Properties (Ctrl+Alt+Shift+C):

**Average captured packets/sec? (Average pps)**
- 1.4 pps

**Average captured packet size?**
- 584 B

**Average bits/second?**
- 6604 bps, and in MB: 0.0066

Switching to Statistics > Protocol Hierarchy:

**What % of the packets included HTTP?**
- 5.9%

**What % of the bytes included HTTP?**
- 91.1%

<img width="685" height="273" alt="{packet lengths}" src="https://github.com/user-attachments/assets/1d70d8f0-a4e0-4a87-ae7c-0b5d47e29225" />

Switching to Statistics > Packet Lengths:

**What was the most common packet length category?**
- 40-79

**What was the second most common packet length category?**
- 1280-2559

`This packet lengths are common in most networking environments.  The maximum packet size for Ethernet is 1500bytes.  Note that all TCP traffic has associated acknowledgement (ACK) packets which have no data, just the TCP and IP headers.  Thus their packet length is 40 and total frame (Ethernet) size of 54.`

<img width="922" height="600" alt="{i/o graph}" src="https://github.com/user-attachments/assets/a5d461f2-9dd8-43d1-af6c-e8837edc6985" />

Switching to Statistics > I/O graph:

**How much time elapsed during the conversation (number of seconds)?**
- 30

**In what second was did the peak of traffic start?**
- 2

**How many packets per second was the peak traffic?**
- 10

![](https://github.com/user-attachments/assets/52fa61ec-d4b5-4d19-861e-8c5b9a3fd2c6)

Switching to Statistics > Flow graph:

**The diagram shows the TCP ports involved.  The server used port 80 for sending and receiving data. What port did the browser use?**
- 3372

### Q4

<img width="795" height="530" alt="{tcp stream}" src="https://github.com/user-attachments/assets/02269d8f-47c6-444b-bd51-8a8ad72fc5f4" />

Bonus Question: Last, click on the Analyze tab at the top.

**What is the content of the page? - describe what information was on it. What date was the page last modified?**

On the page, the top segment is the client requests, as seen in red. These are sent to the server. The bottom segment in blue is the server response to the client, sent back to the client. Looking at the webpage itself, I can see the request at the top, and then a working site written in HTML below. I am able to redirect to some links on the website, which is a site for Ethereal Download. Looking at the HTML on the Follow TCP Stream, I can see that the page was last modified Tue, 20 Apr 2004 13:17:00 GMT.


**This concludes my work for this lab!**

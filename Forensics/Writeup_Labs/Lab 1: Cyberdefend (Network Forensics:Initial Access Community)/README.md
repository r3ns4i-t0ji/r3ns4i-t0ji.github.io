# Web Investigation Lab
![image](https://hackmd.io/_uploads/Sybq4qaBfg.png)
## Q1: By knowing the attacker's IP, we can analyze all logs and actions related to that IP and determine the extent of the attack, the duration of the attack, and the techniques used. Can you provide the attacker's IP?
When I look at conversation of the network I found the large number of malicious packages being transmitted back and forth between two IP addresses. 
![image](https://hackmd.io/_uploads/HJ4y89pSGx.png)
so I think the attacker's IP is that `111.224.250.131`
## Q2: If the geographical origin of an IP address is known to be from a region that has no business or expected traffic with our network, this can be an indicator of a targeted attack. Can you determine the origin city of the attacker?
I found the origin of the IP's attacker on `whatismyipaddress.com` website and knew that it's in Shijiazhuang city in China
![image](https://hackmd.io/_uploads/H1-hD96HGl.png)
## Q3: Identifying the exploited script allows security teams to understand exactly which vulnerability was used in the attack. This knowledge is critical for finding the appropriate patch or workaround to close the security gap and prevent future exploitation. Can you provide the vulnerable PHP script name?
I filter out the http contains PHP and find the enormous packet from search.php so I think the vulnerable PHP is `search.php`
![image](https://hackmd.io/_uploads/r1N-FqaBMg.png)
## Q4: Establishing the timeline of an attack, starting from the initial exploitation attempt, what is the complete request URI of the first SQLi attempt by the attacker?
the first packet being manipulated by the attacker is 357 because  parameters for SQL injection patterns
![image](https://hackmd.io/_uploads/B1fA5q6Bfg.png)
after decode the answer is  
![image](https://hackmd.io/_uploads/Bkr4iqaBMe.png)
## Q5: Can you provide the complete request URI that was used to read the web server's available databases?
I filter out the `INFORMATION_SCHEMA` which often signify attempts to enumerate database details.
![image](https://hackmd.io/_uploads/BJ9I656HMl.png)
I decode the first packet and find the answer is 
![image](https://hackmd.io/_uploads/BJmd69pHGe.png)
## Q6 Assessing the impact of the breach and data access is crucial, including the potential harm to the organization's reputation. What's the table name containing the website users data?
First, I search for the keyword "TABLES" to find the relevant packets.
![image](https://hackmd.io/_uploads/HkP3AcaBMe.png)
I found 1 packet 1548 but after decoding, it turns out to be just a query.
![image](https://hackmd.io/_uploads/r1xkJsTrfl.png)
So I look for the response packet at the next position in Wireshark and its packet is 1553
![image](https://hackmd.io/_uploads/Hko2ysTHze.png)
the table name containing the website users data is `customers`
![image](https://hackmd.io/_uploads/r1yUeo6BMl.png)
## Q7: The website directories hidden from the public could serve as an unauthorized access point or contain sensitive functionalities not intended for public access. Can you provide the name of the directory discovered by the attacker?
I filter out `http.request.method == POST`  in Wireshark to focus on requests where data is being submitted, which often indicate login attempts or interactions with restricted areas.
![image](https://hackmd.io/_uploads/HJVO-sTSfe.png)
the answer is `admin`
## Q8: Knowing which credentials were used allows us to determine the extent of account compromise. What are the credentials used by the attacker for logging in?
Redirecting the attacker to /admin/index.php requires confirming that the credentials were valid so I focus on packet 88699
and find the username and password to login is 
![image](https://hackmd.io/_uploads/S18qMiarzl.png)
## Q9: We need to determine if the attacker gained further access or control of our web server. What's the name of the malicious script uploaded by the attacker?
![image](https://hackmd.io/_uploads/H1PgmjpHfx.png)
# OpenWire
![image](https://hackmd.io/_uploads/rJlfECpSMl.png)
## Q1: By identifying the C2 IP, we can block traffic to and from this IP, helping to contain the breach and prevent further data exfiltration or command execution. Can you provide the IP of the C2 server that communicated with our server?
I noticed that the conversation has enormous packet from the communicating of 2 IP address 146.190.21.92 and 134.209.197.3 so I think that the IP address of the attacker is `146.190.21.92`
![image](https://hackmd.io/_uploads/rkgYI0pSfl.png)
## Q2 Initial entry points are critical to trace the attack vector back. What is the port number of the service the adversary exploited?
I filter the packets of 2 IP addresses mentioned above, and focused on the first packet with method "SYN" because it's the starting point of 3 handshakes progess
![image](https://hackmd.io/_uploads/BkFJw06Sfl.png)
so the port is 61616
![image](https://hackmd.io/_uploads/ryRYDRpBMe.png)
## Q3 Following up on the previous question, what is the name of the service found to be vulnerable?
In protocol-specific details I found the Provider Name is ActiveMQ
![image](https://hackmd.io/_uploads/ryU8oApHMg.png)
I've searched it on the internet and realized it's a part of apache suit, so the answer is Apache ActiveMQ
![image](https://hackmd.io/_uploads/B1hZhCaSGe.png)
## Q4 The attacker's infrastructure often involves multiple components. What is the IP of the second C2 server?
In HTTP protocol, I noticed that the IP address of the attacker 
transfered the file to an IP address different from the server's IP address.
![image](https://hackmd.io/_uploads/HyR9nA6HMx.png)
so I think it is the second C2 server
> 128.199.52.72
## Q5 Attackers usually leave traces on the disk. What is the name of the reverse shell executable dropped on the server?
I discovered that Inside the invoice.xml file, there is a line of code that runs the curl command to download the Docker file from the C2 server's IP address.
![image](https://hackmd.io/_uploads/SyGsT0TBMl.png)
so the name of file reverse shell is docker
## Q6 What Java class was invoked by the XML file to run the exploit?
![image](https://hackmd.io/_uploads/BJ79kJArMl.png)
## Q7 To better understand the specific security flaw exploited, can you identify the CVE identifier associated with this vulnerability?
![image](https://hackmd.io/_uploads/SySOlk0rGg.png)
## Q8 The vendor addressed the vulnerability by adding a validation step to ensure that only valid Throwable classes can be instantiated, preventing exploitation. In which Java class and method was this validation step added?
![image](https://hackmd.io/_uploads/HkONM10BMg.png)
# HawkEye
## Q1 How many packets does the capture have?
I check it in Protocol Hierachy of Wireshark 
![image](https://hackmd.io/_uploads/HksK2xASzx.png)
The answer is 4003
## Q2 At what time was the first packet captured (UTC)?
![image](https://hackmd.io/_uploads/HkiMpeCSzl.png)
## Q3 What is the duration of the capture?
I check it in Capture File Properties in Wireshark
![image](https://hackmd.io/_uploads/BJCy0lRrGl.png)
The answer is `01:03:41`
## Q4 What is the most active computer at the link level?
This question is ask about the most packet of 2 MAC address in conversation. The answer is source address
![image](https://hackmd.io/_uploads/HyWTCgCSMe.png)
## Q5 Manufacturer of the NIC of the most active system at the link level?
I check its MAC address on website (macvendorlookup.com)
![image](https://hackmd.io/_uploads/ByfpbbCBzx.png)
## Q6 Where is the headquarter of the company that manufactured the NIC of the most active computer at the link level?

![image](https://hackmd.io/_uploads/ByvzGWRHMx.png)
## Q7 The organization works with private addressing and netmask /24. How many computers in the organization are involved in the capture?
there are 3 because 10.4.10.255 is broadcast 
![image](https://hackmd.io/_uploads/SkycQ-0rMg.png)
## Q8 What is the name of the most active computer at the network level?
**DHCP (Dynamic Host Configuration Protocol)** is a protocol that automatically assigns IP addresses and network parameters to devices when they connect to a network. I discover the name of the most active computer in DHCP protocol
![image](https://hackmd.io/_uploads/ryZo4-ArMe.png)
## Q9 What is the IP of the organization's DNS server?
The IP address of the DNS server can be identified as the source IP in DNS response packets filtered by dns and dns.flags.response==0
![image](https://hackmd.io/_uploads/ryt7BWAHGx.png)
## Q10 What domain is the victim asking about in packet 204?
![image](https://hackmd.io/_uploads/B1I6rWRSfg.png)
## Q11 What is the IP of the domain in the previous question?
I check the packet response 
![image](https://hackmd.io/_uploads/rkA7I-0BGl.png)
## Q12 Indicate the country to which the IP in the previous section belongs.
I check it on whatismyaddress.com
![image](https://hackmd.io/_uploads/ryUC8-0HGl.png)
## Q13 What operating system does the victim's computer run?
In User-Agent of first packet in HTTP 
![image](https://hackmd.io/_uploads/BkniRG1Lzx.png)
## Q14 What is the name of the malicious file downloaded by the accountant?
In the previous question, we can see the computer is request malicious exe file, and it's an answer
## Q15 What is the md5 hash of the downloaded file?
I export that file from wireshark and count md5sum of the file so the answer is 
![image](https://hackmd.io/_uploads/HJRoJQkIfl.png)
## Q16 What software runs the webserver that hosts the malware?
When I followed stream, I discovered the server is 
![image](https://hackmd.io/_uploads/Syd-lm1UGe.png)]
## Q17 What is the public IP of the victim's computer?
I focused on packets where the victim's internal IP communicates with external IPs in HTTP and realized
![image](https://hackmd.io/_uploads/SJU2g7yIGx.png)
## Q18 In which country is the email server to which the stolen information is sent?
I concentrated on SMTP protocal which stands for Simple Mail Transfer Protocol. It is the standard TCP/IP protocol used for sending (transferring) email across the Internet. I found the email server's IP address 
![image](https://hackmd.io/_uploads/S1piG7JUze.png)
After that, I check the country in website whatismyipaddress.com 
![image](https://hackmd.io/_uploads/HkLV7m1IGe.png)
## Q19 Analyzing the first extraction of information. What software runs the email server to which the stolen data is sent?
![image](https://hackmd.io/_uploads/r1puIXJLzx.png)
## Q20 To which email account is the stolen information sent?
I retrieve the auth login 
![image](https://hackmd.io/_uploads/ryjrDXkUfx.png)
and decrypt it in base64 
![image](https://hackmd.io/_uploads/HyDyd7J8Mx.png)
## Q21 What is the password used by the malware to send the email?
![image](https://hackmd.io/_uploads/B1eN5QyUGx.png)
## Q22 Which malware variant exfiltrated the data?
![image](https://hackmd.io/_uploads/S1h5c7kUfg.png)

![image](https://hackmd.io/_uploads/Hkzscm1UMg.png)
## Q23 What are the bankofamerica access credentials? (username:password)
![image](https://hackmd.io/_uploads/Sk97s7yIMl.png)
![image](https://hackmd.io/_uploads/Bk7Pim1Izl.png)
## Q24 Every how many minutes does the collected data get exfiltrated?
EHLO (Extended HELO) is the mandatory initial handshake command sent by an email client to greet the SMTP server and establish a new connection session so I will filter in Wireshark
![image](https://hackmd.io/_uploads/H1tFh7y8Gx.png)
After that, I calculate the time between the packets and the answer is 10
![image](https://hackmd.io/_uploads/BJVR3Q1Ufg.png)
# PacketMaze
![image](https://hackmd.io/_uploads/BJyEJVJUGl.png)
## Q1 What is the FTP password?
I filter FTP protocol in Wireshark and the answer is 
![image](https://hackmd.io/_uploads/Hyi5MNJLGg.png)
## Q2 What is the IPv6 address of the DNS server used by 192.168.1.26?
I filtered the DNS and found the IP address that 192.168.1.26 was communicating with, then I saved its MAC address.
![image](https://hackmd.io/_uploads/SyXzHNkIfl.png)
I matched the MAC address with its corresponding IPv6 address and the answer is `fe80::c80b:adff:feaa:1db7`
## Q3 What domain is the user looking up in packet 15174?
I screen out the packet 15174 
![image](https://hackmd.io/_uploads/rktvP41LMx.png)
## Q4 How many UDP packets were sent from 192.168.1.26 to 24.39.217.246?
![image](https://hackmd.io/_uploads/rJncuVkLMl.png)
## Q5 What is the MAC address of the system under investigation in the PCAP file?
I filter out the ip.src==192.168.1.26 and copy its MAC address
![image](https://hackmd.io/_uploads/Sk_Dt4J8fl.png)
## Q6 What was the camera model name used to take picture 20210429_152157.jpg?
I exported the file in FTP-DATA
![image](https://hackmd.io/_uploads/BJe-5VyLMx.png)
and used exiftool to find the camera model name 
![image](https://hackmd.io/_uploads/ryjVcNyUzx.png)
## Q7 What is the ephemeral public key provided by the server during the TLS handshake in the session with the session ID: da4a0000342e4b73459d7360b4bea971cc303ac18d29b99067e46d16cc07f4ff?
I filtered its TLS handshake session ID 
![image](https://hackmd.io/_uploads/ry23qEyUzl.png)
then I copied Pubkey value in field Server Key Exchange
![image](https://hackmd.io/_uploads/Bkz7oEJ8Gl.png)
## Q8 What is the first TLS 1.3 client random that was used to establish a connection with protonmail.com?
I captures TLS handshake packets where the Server Name Indication (SNI) extension in the handshake specifies "protonmail.com" helping identify the randomly used client in the connection. I copied random value in the first client hello packet
![image](https://hackmd.io/_uploads/r11IhVkUfl.png)
## Q9 Which country is the manufacturer of the FTP server’s MAC address registered in?
I filter the packets containing the FTP protocol and then copy the server's MAC address.
![image](https://hackmd.io/_uploads/HJUUaEkIGx.png)
Then, I paste it in macvendorlookup.com to find the address of the company
![image](https://hackmd.io/_uploads/rkcR3NJUGl.png)
## Q10 What time was a non-standard folder created on the FTP server on the 20th of April?
I found request LIST directory in ftp protocol
![image](https://hackmd.io/_uploads/HkbGxSJIfg.png)
Then I filtered the packet has frame number 530 because it's the result of the request
![image](https://hackmd.io/_uploads/HJAver1Lfe.png)
I found non-standard folder ftp in this directory the time of its is the answer 
## Q11 What URL was visited by the user and connected to the IP address 104.21.89.171?
I filtered that IP address and found 
![image](https://hackmd.io/_uploads/HJCDWryIMx.png)
# HoneyBOT
![image](https://hackmd.io/_uploads/B1zWYUx8Gl.png)
## CVE learn(CVE-2003-0533)
The attack process will send requests to open or write data to the \pipe\lsarpc or \pipe\lsass container. SMB Command usually appears as the SMB_COM_NT_CREATE_ANDX command (open pipe) followed by SMB_COM_TRANSACTION or SMB_COM_WRITE_ANDX.
![image](https://hackmd.io/_uploads/rk6AeabUMg.png)
**SMB Session Setup**:
- **Packet Request**: SMB Session Setup AndX Request (Login without password or NULL session account).
- **Packet Response**: SMB Session Setup AndX Response, NTLMv1/v2 (Verification successful).

**SMB Tree Connect**:
- **Packet Request**: SMB Tree Connect AndX Request, Path: `\\<IP_Target>\IPC$`
- **Packet Response**: SMB Tree Connect AndX Response (Successful connection to shared pipe IPC$).

The attacker opened a hidden pipe connecting to the **LSASS service**:

- **Packet Request**: SMB NT Create AndX Request, Path: **\lsarpc (or \lsass)**.

- **Packet Response**: SMB NT Create AndX Response, FID: 0xXXXX.

**Sign**: The FID (File ID) field is assigned to prepare for RPC data transmission.


The attacker requests to attach the DsRole RPC interface to the newly opened Pipe
- **Packet Request**: DCE/RPC Bind: call_id: 1, ...
   - **Tree(Packet Details)**: DCE/RPC $\rightarrow$ Abstract Syntax: DsRole $\rightarrow$ Interface UUID: 39411d4b-10c6-11d0-a5e9-00805f982417
- **Packet Response**: DCE/RPC: Bind_ack (Confirms DsRole interface is ready).

**Packet Contains Exploitation Malware**
- **DCE/RPC Request**: call_id: 2, opnum: 7 (Or wrap in SMB: Write AndX Request / SMB: Transact Request)
- **Stub Data (Payload)**:
  - The **Stub Data** section is unusually long (typically 1000 to 4000+ bytes).
  - When clicking on the Stub Data field, the Hex Dump displays a continuously repeating string of characters, causing the NOP Sled followed by an x86 encoded Shellcode segment.
  ![image](https://hackmd.io/_uploads/BkZnu6WIfl.png)

**Scenario A**: Successful Exploitation (Bind/Reverse Shell Creation)
- **Bind Shell Creation**: A TCP SYN packet appears from the attacker's machine connecting to a newly opened, unfamiliar port on the victim's machine (e.g., Port 1957, 4444, 9996, 5554)
- **Reverse Shell Creation**: The victim's machine actively sends a TCP SYN packet back to the attacker's IP address.
![image](https://hackmd.io/_uploads/SkjhYTWIGl.png)

**Scenario B**: Failed Exploitation (LSASS Service Crash)
- The victim's machine sends a TCP FIN or TCP RST packet and immediately disconnects.
- No DCE/RPC response is returned because the lsass.exe process has overflowed and crashed (causing a countdown to restart the machine on Windows XP/2000).
## Q1 What is the attacker's IP address?
In conversation of Wireshark, I discover the IP 98.114.205.102 is initiating multiple connections so I think it's the attacker's IP address
![image](https://hackmd.io/_uploads/SJo7F8l8Me.png)
## Q2 What is the target's IP address?
The target IP address is the one that the attacker's IP address communicates with and the answer is
> 192.150.11.111
## Q3 Provide the country code for the attacker's IP address (a.k.a geo-location).
I check it on whatismyipaddress.com
![image](https://hackmd.io/_uploads/Hy3JjUlLfl.png)
## Q4 How many TCP sessions are present in the captured traffic?
the conversation in Wireshark shows the answer
![image](https://hackmd.io/_uploads/ByC7o8lLGe.png)
## Q5 How long did it take to perform the attack (in seconds)?
the answer in Capture File Properties of Wireshark
![image](https://hackmd.io/_uploads/HyWoiUg8Ml.png)
## Q6 Provide the CVE number of the exploited vulnerability.
I saw a malicious packet in DSSETUP
![image](https://hackmd.io/_uploads/rk-N2UgIzx.png)
After I searched the keyword 'DsRoleUpgradeDownlevelServer', it shown the answer
![image](https://hackmd.io/_uploads/B1e_hIlLfx.png)
## Q7 Which protocol was used to carry over the exploit?
I followed the stream of that malicious packet 
![image](https://hackmd.io/_uploads/B1hZpUxIzx.png)
after that, I saw the SMB protocol associated with Microsoft services and it consistently used by the attacker during the exploit.
![image](https://hackmd.io/_uploads/S1hqT8xUze.png)
## Q8 Which protocol did the attacker use to download additional malicious files to the target system?
I followed the tcp streams and a TCP packet revealed the commands the attacker executed to transfer the file in ftp protocol 
![image](https://hackmd.io/_uploads/S1AVCUx8Mx.png)
## Q9 What is the name of the downloaded malware?
In previous question, it also shown that
## Q10 The attacker's server was listening on a specific port. Provide the port number.
In previous question, it also shown that
## Q11 When was the involved malware first submitted to VirusTotal for analysis? Format: YYYY-MM-DD
I downloaded the exe file from tcp stream 4
![image](https://hackmd.io/_uploads/ry3hyDg8Gl.png)
then I counted md5sum of that to submitt on Virustotal
![image](https://hackmd.io/_uploads/Byn0yveIMl.png)
and the answer 
![image](https://hackmd.io/_uploads/ByUXgve8Ge.png)
## Q12 What is the key used to encode the shellcode?
In SMB protocol, when I filter in Wireshark I can see DCE/RPC protocol 
![image](https://hackmd.io/_uploads/HJDsQveLGl.png)
After Searching it on the internet, I knew that:
- **DCE/RPC** allows a computer program running on one machine (the client) to execute a procedure or function on a remote computer (the server) across a network, without the programmer having to explicitly code the network communication details. The system transparently handles serialization, network transport, and message delivery. 

I think the first packet of DCE/RPC protocol is the request for connecting to the server after that, it's the reply of the server in packet 27, I think after packet 28, it can have the shell code. I saw a malicious file at packet 29
![image](https://hackmd.io/_uploads/HyjVHDlUfl.png)
I used IDA pro to analyze it 
![image](https://hackmd.io/_uploads/S1XnCaeUfx.png)
after making code, I notice in the loop with 90 hex
![image](https://hackmd.io/_uploads/S1gC06xIMg.png)
I press C to make code. Then, the assembly code shows the xor algorithm with key 99h so I think it's the answer 
![image](https://hackmd.io/_uploads/BkCfJAxLzl.png)
## Q13 What is the port number the shellcode binds to?
From the assembly code above, I observe that the encrypted data is located at offset 0x133 and has a length of 0x17D. Then, I writed a code to decrypt 
![image](https://hackmd.io/_uploads/rJ20nAlIGe.png)
After running the code, the decrypted data will be located in the file payload_decrypted.bin. I use speakeasy tool to translate shellcode and the port is 1957
![image](https://hackmd.io/_uploads/rkBsTCeIMg.png)
## Q14 The shellcode used a specific technique to determine its location in memory. What is the OS file being queried during this process?
kernel32.dll
# Acoustic
## Q1 What is the transport protocol being used?
**SIP (Session Initiation Protocol)** and **RTP (Real-time Transport Protocol)** are complementary networking protocols used to enable Voice over IP (VoIP), video conferencing, and instant messaging.While SIP handles setting up and managing the call, RTP handles the actual transmission of the audio/video stream. 
I check protocol hierachy on Wireshark to find the answer 
![image](https://hackmd.io/_uploads/BJwUi6ZIGe.png)
>udp
## Q2 The attacker used a bunch of scanning tools that belong to the same suite. Provide the name of the suite.
I used the log file and found, In User-Agent: 
![image](https://hackmd.io/_uploads/r10WTpZ8fx.png)
I search it on the internet and receive the answer
![image](https://hackmd.io/_uploads/BJ5EapbLMg.png)
## Q3 What is the User-Agent of the victim system?
I look at SIP packet which status is 200 and found the answer is 
![image](https://hackmd.io/_uploads/HJJWkCZ8Gg.png)
## Q4 Which tool was only used against the following extensions: 100,101,102,103, and 111?
**SipVicious** is a VoIP (Voice over IP) security testing tool which is commonly used to test the security of VoIP systems, detect vulnerabilities, and perform attack test. SipVicious includes the following main tools:
- **svmap**: Scans the network to find SIP activity of devices.
- **svwar**: Validates SIP accounts by testing usernames.
- **svcrack**:  Performs brute-force attacks to find SIP passwords.
- **svreport**:  Manages and exports report results from the above tools.
- **svcrash**: An attack tool for testing vulnerabilities or disrupting SIP services.

Moreover, extensions 100, 101, 102, 103, and 111 are internal phone numbers assigned to specific SIP endpoints or PBX services within a local network.
> svcrack  is configured to run only against the verified list (100, 101, 102, 103, and 111).
## Q5 Which extension on the honeypot does NOT require authentication?
I check it on logs file, I filter key word `Authorization` to find what extension is not require authentication
![image](https://hackmd.io/_uploads/SyDEoAWUzx.png)
>It's all authenticated except 100
## Q6 How many extensions were scanned in total?
- When tools like `svwar` perform extension enumeration, they test individual extension numbers by sending a **REGISTER** request for each target
- Raw VoIP/SIP log files contain thousands of lines of response traffic (401 Unauthorized, 404 Not Found, 200 OK), keep-alives, and session negotiations. The solution is checking if "REGISTER sip:" in line:, the code discards all secondary traffic and retains only the initial scan requests. I use command to receive the answer

![image](https://hackmd.io/_uploads/S1PaUyf8Mx.png)
## Q7 There is a trace for a real SIP client. What is the corresponding user-agent? (two words, once space in between)
![image](https://hackmd.io/_uploads/SyDPvyG8Mg.png)
## Q8 Multiple real-world phone numbers were dialed. What was the most recent 11-digit number dialed from extension 101?
![image](https://hackmd.io/_uploads/rkDUt1GLGg.png)
## Q9 What are the default credentials used in the attempted basic authentication? (format is username:password)
In HTTP stream I saw encoded code snippet
![image](https://hackmd.io/_uploads/ByLl51M8Gx.png)
After decrypted it in cyberchef
![image](https://hackmd.io/_uploads/SyOR9kfIzl.png)
## Q10 Which codec does the RTP stream use? (3 words, 2 spaces in between)
![image](https://hackmd.io/_uploads/r1BBskz8ze.png)
>ITU-T G.711 PCMU
## Q11 How long is the sampling time (in milliseconds)?
![image](https://hackmd.io/_uploads/BJGZ4gfLGg.png)
>0.125
## Q12 What was the password for the account with username 555?
![image](https://hackmd.io/_uploads/ByerLezUMe.png)
## Q13 Which RTP packet header field can be used to reorder out of sync RTP packets in the correct sequence?
![image](https://hackmd.io/_uploads/HJbCUeGIMl.png)
> timestamp
## Q14 The trace includes a secret hidden message. Can you hear it?
> mexico
# NukeTheBrowser
## Q1 Multiple systems were targeted. Provide the IP address of the highest one.
In conversation of Wireshark, I sorted in Address A column and got a highest IP address is `10.0.5.15`
![image](https://hackmd.io/_uploads/H1t4R1D8zx.png)
## Q2 What protocol do you think the attack was carried over?
It's almost using port 80 so the answer is `HTTP`
![image](https://hackmd.io/_uploads/r1trJxv8fl.png)
## Q3 What was the URL for the page used to serve malicious executables (don't include URL parameters)?
In export Objects of `HTTP`, I found a malicious application 
![image](https://hackmd.io/_uploads/BkDs-gwIMg.png)
so the answer is
> http://sploitme.com.cn/fg/load.php
## Q4 What is the number of the packet that includes a redirect to the french version of Google and probably is an indicator for Geo-based targeting?
An HTTP 302 Found (Temporary Redirect) status code instructs the client's browser to send a new request to a different URL (specified in the Location header field) so I filter the that response code in Wireshark
![image](https://hackmd.io/_uploads/Hy_GXgPUze.png)
Then, I found the packet which frame number is 299 and redirect to the french version of Google 
## Q5 What was the CMS used to generate the page 'shop.honeynet.sg/catalog/'? (Three words, space in between)
In packet 408 I found the page /catalog
![image](https://hackmd.io/_uploads/rJHJLgD8fl.png)
so the answer will exist in the response packet which frame number is 415. Moreover, HTML tags used to make text bold is `<b>`, I filter out it  
![image](https://hackmd.io/_uploads/SkcjIgPIfg.png)
> osCommerce Online Merchant
## Q6 What is the number of the packet that indicates that 'show.php' will not try to infect the same host twice?
 I filter ` http.request.uri.path == “/fg/show.php”`  to see the requests issued
![image](https://hackmd.io/_uploads/rJrOdgvLMe.png)
I notice that the second and third packet are requested by the same host 
![image](https://hackmd.io/_uploads/SkHmYlPLzg.png)
so I check the response to packets 157, 358 and compare them, packet 174 is the response of packet 157 and 366 is the response of packet 358
![image](https://hackmd.io/_uploads/SkCg5gPIfe.png)
![image](https://hackmd.io/_uploads/ByzttevIMg.png)
In packet 174, The HTML page says that the URL is not found on the server, but it contains obfuscated JavaScript intended to infect the host.
![image](https://hackmd.io/_uploads/H1EEcevUGe.png)
![image](https://hackmd.io/_uploads/SyN8cgwUGe.png)
In packet 366, it doesn't contain any script so it proves that show.php won’t infect the same host twice.
![image](https://hackmd.io/_uploads/rJyTclv8Gx.png)
>366
## Q7 One of the exploits being served targets a vulnerability in "msdds.dll". Provide the corresponding CVE number.
I searched it on the internet and found that it corresponds to CVE-2005-2127 
![image](https://hackmd.io/_uploads/ByA_sxDIzl.png)
## Q8 What is the name of the executable being served via 'http://sploitme.com.cn/fg/load.php?e=8'
First, I filter out http contains "load.php"
![image](https://hackmd.io/_uploads/H1uYfbvIGg.png)
Then, I follow the stream of the first packet and discover a java script code in packet 496
![image](https://hackmd.io/_uploads/BkhO7-v8fx.png)
I extract the code and Replace the function eval with console.log
![image](https://hackmd.io/_uploads/BklvLZDLMl.png)
Then, I run the js code
![image](https://hackmd.io/_uploads/rJP3UZPIGx.png)
There are 5 function have the shell code which is alolwinamp, directshow, snapshot, com, spreadsheet
![image](https://hackmd.io/_uploads/rkc4w-wLzx.png)
then, I copy its shellcode and use cyberchef to convert it to binary
![image](https://hackmd.io/_uploads/S1bKqbwLfl.png)
final, I use scdbg to decrypt shellcode and discover that the executable being served via `'http://sploitme.com.cn/fg/load.php?e=8'` ís e.exe 
![image](https://hackmd.io/_uploads/Bya9oWvIfg.png)
## Q9 One of the malicious files was first submitted for analysis on VirusTotal at 2010-02-17 11:02:35 and has an MD5 hash ending with '78873f791'. Provide the full MD5 hash.
I use NetworkMiner to identify and recover malicious files transferred over the network
![image](https://hackmd.io/_uploads/HkKUpZw8zl.png)
then I count md5sum of this malicious file 
![image](https://hackmd.io/_uploads/B16nTZwUze.png)
## Q10 What is the name of the function that hosted the shellcode relevant to 'http://sploitme.com.cn/fg/load.php?e=3'?
This question will be very similar to question number 8, we need to decrypt the shellcode
![image](https://hackmd.io/_uploads/BJRH0ZvIGl.png)
>aolwinamp
## Q11 Deobfuscate the JS at 'shop.honeynet.sg/catalog/' and provide the value of the 'click' parameter in the resulted URL.
I check the packet and 415 was a GET method response packet in HTTP
![image](https://hackmd.io/_uploads/HJFukfDUfl.png)
Then, I copy the script 
![image](https://hackmd.io/_uploads/BkUn-MwLGg.png)
After run code the answer is
![image](https://hackmd.io/_uploads/r1aSzMP8fx.png)
## Q12 Deobfuscate the JS at 'rapidshare.com.eyu32.ru/login.php' and provide the value of the 'click' parameter in the resulted URL.
I find the packet which corresponds to packet's number 25
![image](https://hackmd.io/_uploads/S1hGrPvIGx.png)
after that, I copy the obfucate JS
![image](https://hackmd.io/_uploads/BJPASwwLfl.png)
After run it
![image](https://hackmd.io/_uploads/SkVe8vPUfl.png)
I decode and receive the answer 
![image](https://hackmd.io/_uploads/Hk2eDDvIGx.png)
> 3feb5a6b2f
## Q13 What was the version of 'mingw-gcc' that compiled the malware?
I filter the word "mingw" and find an answer
![image](https://hackmd.io/_uploads/B1-ynDw8zl.png)
>3.4.5
## The shellcode used a native function inside 'urlmon.dll' to download files from the internet to the compromised host. What is the name of the function?
In the previous question, I see function LoadLibraryA from `urlmon.dll` then it use URLDownloadToFileA Function so it's the answer
![image](https://hackmd.io/_uploads/B1mbavP8fx.png)
> URLDownloadToFile
# WireDire Lab 
## dhcp.pcapng
### Q1 What IP address is requested by the client?]
I filter dhcp protocol and check request packet 
![image](https://hackmd.io/_uploads/SywEGHdLMx.png)
### Q2 What is the transaction ID for the DHCP release?
![image](https://hackmd.io/_uploads/SJcPMBdLMg.png)
### Q3 What is the MAC address of the client?
It's in DHCP Release packet
![image](https://hackmd.io/_uploads/B1CW7r_IMg.png)
> 00:0c:29:82:f5:94
### Q4 What is the response for the lookup for flag.fruitinc.xyz?
![image](https://hackmd.io/_uploads/rJEk4HdUGl.png)
### Q5 Which root server responds to the google.com query? Hostname.
![image](https://hackmd.io/_uploads/S13hKruUMl.png)
> e.root-servers.net
## smb.pcapng
### Q6 What is the path of the file that is opened?
![image](https://hackmd.io/_uploads/rJCh5SuIGl.png)
>HelloWorld\TradeSecrets.txt
### Q7 What was the hex status code when the user SAMBA\jtomato logs in?
![image](https://hackmd.io/_uploads/BkY3nr_Ifg.png)
### Q8 What is the tree that is being browsed?
![image](https://hackmd.io/_uploads/By8eaBd8fx.png)
### Q9 What is the flag in the file?
I save this file 
![image](https://hackmd.io/_uploads/rkJNTH_Ife.png)
![image](https://hackmd.io/_uploads/H1H8TSuLfe.png)
## shell.pcapng
### Q10 What port is the shell listening on?
![image](https://hackmd.io/_uploads/S1pYAruIzx.png)
The Metasploit Framework uses this port as its default listening port 
>4444
### Q11 What is the port for the second shell?
When I follow tcp stream 
![image](https://hackmd.io/_uploads/ryY1yLdLzl.png)
### Q12 What version of netcat is installed?
It's also in tcp stream
![image](https://hackmd.io/_uploads/S1NQ1LOIMe.png)
### Q13 What file is added to the second shell
![image](https://hackmd.io/_uploads/r1ErJL_Uze.png)
### Q14 What password is used to elevate the shell?
![image](https://hackmd.io/_uploads/S18_JIOUMl.png)
### Q15 What is the codename of the target system's OS version?
![image](https://hackmd.io/_uploads/Syw0JU_Ufg.png)
### Q16 How many users are on the target system?
I look for this packet at number 251
![image](https://hackmd.io/_uploads/B1C1ZLdUfx.png)
so the response of file /etc/passwd will be at packet's number 252 
![image](https://hackmd.io/_uploads/ByEdEbI_LMx.png)
>31
## network.pcapng
### Q17 What is the IPv6 NTP server IP?
I filter `ntp and ipv6`
![image](https://hackmd.io/_uploads/HyKmfIOLGe.png)
>2003:51:6012:110::dcf7:123
### Q18 What is the first IP address that is requested by the DHCP client?
![image](https://hackmd.io/_uploads/rkTdzLuUzx.png)
>192.168.20.11
### Q19 What is the first authoritative name server returned for the domain that is being queried?
![image](https://hackmd.io/_uploads/SkYw7LOIGl.png)
> ns1.hans.hosteurope.de
### Q20 What is the number of the first VLAN to have a topology change occur?
STP (Spanning Tree Protocol) is a loop prevention protocol that operates at the Data Link layer (Layer 2) in the OSI model. In a Switch network, when a link is broken, a port changes state (such as from Blocking to Forwarding), or a new Switch joins/leaves the network, STP calls this a Topology Change (TC) event so I filter the it in Wireshark
![image](https://hackmd.io/_uploads/Sy_R4U_Ufe.png)
>20
### Q21 What is the port for CDP for CCNP-LAB-S2?
CDP traffic can reveal port information for specific devices so I filter this protocol and find an answer
![image](https://hackmd.io/_uploads/B1ySBUuLMg.png)
>GigabitEthernet0/2
### Q22 What is the MAC address for the root bridge for VLAN 60?
I filter `vlan.id==60`, In Root Identifier fields it shows the answer
![image](https://hackmd.io/_uploads/SkiaBUuUzx.png)
### Q23 What is the IOS version running on CCNP-LAB-S2?
![image](https://hackmd.io/_uploads/Hy6IUUO8zl.png)
### Q24 What is the virtual IP address used for HSRP group 121?
HSRP (Hot Standby Router Protocol) is a First Hop Redundancy Protocol (FHRP). This protocol allows multiple Layer 3 routers or switches to work together to create a virtual default gateway for devices in a LAN. I filter `hsrp2.group==121` to find the answer 
![image](https://hackmd.io/_uploads/SJ1Nw8_Ufx.png)
>192.168.121.1
### Q25 How many router solicitations were sent?
In IPv6 networks, devices use the Neighbor Discovery Protocol (NDP) protocol (running on top of ICMPv6) to automatically configure addresses and find other devices. This group message commonly uses the following icmpv6.type encoding:
|  `icmpv6.type` | Message Name | Function |
| :---: | :--- | :--- |
| **133** | **Router Solicitation (RS)** |The client (Host) sends a request to the routers in the network to **broadcast configuration messages**. |
| **134** | **Router Advertisement (RA)** | Routers periodically send RS packets in response to advertise Prefix/Gateway addresses. |
| **135** | **Neighbor Solicitation (NS)** | Find the Layer 2 (MAC) address of another device (similar to ARP Request in IPv4). |
| **136** | **Neighbor Advertisement (NA)** | MAC address response (similar to ARP Reply in IPv4). |

I apply the filter `icmpv6.type==133` to find the answer
![image](https://hackmd.io/_uploads/r1jTuId8fl.png)
>3
### Q26 What is the management address of CCNP-LAB-S2?
![image](https://hackmd.io/_uploads/rJXLtUuLfe.png)
>192.168.121.20
### Q27 What is the interface being reported on in the first SNMP query?
I filtered snmp in wireshark and found the answer
![image](https://hackmd.io/_uploads/H1i1qUOIzx.png)
### Q28 When was the NVRAM config last updated?
I find strings "NVRAM" in Wireshark 
![image](https://hackmd.io/_uploads/HkID5LuUzx.png)
![image](https://hackmd.io/_uploads/rJ1ccU_IMx.png)
> 2017-03-03 21:02
### Q29 What is the IPv6 of the RADIUS server?
I also find strings "radius server" in Wireshark and found
![image](https://hackmd.io/_uploads/Bk14j8OLGe.png)
>2001:DB8::1812
## https.pcapng
### Q30 What has been added to web interaction with web01.fruitinc.xyz?
I apply this file in TLS protocol to decrypt it
![image](https://hackmd.io/_uploads/BkVHhLOUzl.png)
then, I filter `http contains web01.fruitinc.xyz`  and follow its tls stream
![image](https://hackmd.io/_uploads/H1D3TL_Uze.png)
> y2*Lg4cHe@Ps
### Q31 What is the name of the photo that is viewed in slack?
![image](https://hackmd.io/_uploads/rJ1BC8u8fg.png)
>get_a_new_phone_today__720.jpg
### Q32 What is the username and password to login to 192.168.2.1?
I filter that ip address and know that it's fw01.fruitinc.xyz
![image](https://hackmd.io/_uploads/Bk2m1PO8Mx.png)
then, I follow tls stream and found
![image](https://hackmd.io/_uploads/SyYqywO8fe.png)
>admin:Ac5R4D9iyqD5bSh
### Q33 What is the certStatus for the certificate with a serial number of 07752cebe5222fcf5c7d2038984c5198?
![image](https://hackmd.io/_uploads/ryFdgDO8Ml.png)
>good
### Q34 What is the email of someone who needs to change their password?
I find strings "password" 
![image](https://hackmd.io/_uploads/BybZ-DOUfg.png)
>Jim.Tomato@fruitinc.xyz
### Q35 A service is assigned to an interface. What is the interface, and what is the service?
lan:ntp

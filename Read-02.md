### Network scanning with NMAP    

**Why does these topics matter and how does it relate to the studies?**

The reason to learn about the ports can help in making connections and to also help in troubleshooting if a problem may come up in trying to connect to a network with a certain application or even if trying to add an external device such as a scanner. If a configuration requires a port to be entered, as much do, then it is very important to learn which ports the scanner can communicate with. 

## What is a Port Scanner and How Does it Work?  

1. **What is a port? Describe it with an analogy that would help a family member understand.**

  "A port is a virtual location where communication begins and ends." (Petters) As I see it a port is similar to different doorways in a large building. At each doorway there is a bouncer and the bouncer is the thing that will let the person in depending on their purpose. Each door is indicated by a number for example port 80 is specifically for HTTP. Only websites that start with HTTP can go through the port 80 "door". 

2. **What does a port scanner send to a port to check the current status?**

  The port scanner would either send a TCP (Transmission Control Protocol) or a UDP (User Datagram Protocol) to the port to check the status. 

3. **When a port scanner sends a request to connect, what are the three possible responses? Describe them.**

  The 3 different responses are: 
   1. Open, Accepted - This is when the computer responds to either the TCP or UDP and asks if there is anything that it can do. 
   2. Closed, Not Listening - This response means that the computer heard the request but the port that is trying to be accessed is in use. 
   3. Filtered, Dropped, Blocked - This is when the computer ignores the request and doesn't respond at all. 

4. **What is the difference between TCP and UDP?**

  TCP is a more orderly way of making the connections. It will activate the 3-way handshake by asking for permission, communicate, and confirming connection. This will also process the packets in order. This process is better used for websites and to workflow. 
UDP is a bit faster because it doesn't require a connection protocol. It will just send packets in a spit fire kind of way so if a packet is missed in the communication, then it will not go back to resend it, it will be completely lost. This is a better way to process and run videogames or stream movies. 

## Common Ports

1. **List and describe the ports used for the following:**

* Talnet (telecommunication network protocol) - Port 23 over TCP: This allows access to remote to another device for example RDP. 
* SSH (Secure Shell) - Port 22 over TCP: this is similar to Talnet where you would be able to connect to another device or computer remotely, but this is a more secure connection.
* DNS (Domain Name System) - Port 53 over UDP: DNS is used to translate what we would see such as the name, Google.com, while the computer sees the IP address. 
* SMTP (Simple Mail Transfer Protocol) - TCP port 25: SMTP is used to send messages or emails through the internet. This communicates from server to server. 
* HTTP (Hypertext Transfer Protocol) - TCP port 80: This is what you would use to communicate with the web server to access a website. 
* HTTPS (Hypertext Transfer Protocol Secure) - TCP port 443: This is similar to HTTP, but this is a more secure way to communicate with the web server. 
* RDP (Remote Desktop Protocol) - TCP port 3389: This allows you to connect and view another PC's desktop. 
* Ping - There is no specific port that Ping would use to test network connectivity. Ping uses ICMP (Internet Control Message Protocol), Although ICMP runs on Port 1. 

(Messer)

## Work Cited

Messer, Professor. “Common Ports - N10-008 CompTIA Network+ : 1.5.” Professor Messer IT Certification Training Courses, 22 Sept. 2021, www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/. Accessed 28 Nov. 2023.

Petters, Jeff. “What Is a Port Scanner and How Does It Work?” Www.varonis.com, 23 Nov. 2020, www.varonis.com/blog/port-scanning-techniques.

## Things I want to know more about
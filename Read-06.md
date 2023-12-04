### Network Address Translation    

* Why this topic matters as it relates to what you are studying in this module.

 Learning about the network and how NAT is used and the different advantages and disadvantages of NAT can help in understanding the different aspects of the network and how they work with each other. 

1. **What is the main purpose for implementing NAT on a network?**

This is when more or one IP address is translated and goes through one or more global address. 

2. **At what layer of the OSI model does NAT happen?**
 
This happens on level 3, which is the Network level of the OSI.

3. **What happens to packets when NAT runs out of addresses in the pool of available IPs?**

The packets will be dropped and it will be picked up by ICMP. "If NAT runs out of addresses, i.e., no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent." (Sharma, 2018)

4. **What disadvantage does using NAT pose for routers?**
 
Routers are not meant to be used to mess with the port numbers. This is done on the Transport layer (Layer 4). Routers are part of a layer 3 device. Because of the NAT this is forcing the routers to deal with different port numbers.


## Work Cited

Sharma, S. (2018, May 7). _Network Address Translation (NAT)_ - GeeksforGeeks. GeeksforGeeks. https://www.geeksforgeeks.org/network-address-translation-nat/

## Things I want to know more about
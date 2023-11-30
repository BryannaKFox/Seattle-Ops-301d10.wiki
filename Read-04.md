### Routing  

* Why this topic matters as it relates to what you are studying in this module.

This is very important to learn because it is best to know how to configure the networking settings when creating or setting up different VMs. This can make the difference when building the network. 

1. **Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?**

In the settings of the VM, you would go into the network section and selecting the adapter that the VM is connected to. In the "attached to:" sections select the "Not attached". "When you disable the Not Attached mode by switching to another network mode, the network connection becomes available again." (Bose, 2019)

2. **Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?**
 
To accomplish this you would select "Bridged" in the network settings of the VM. "When using the bridged network mode in VirtualBox, you can access a host machine, hosts of the physical network and external networks, including internet from a VM." (Bose, 2019)

3. **What are the three options of promiscuous mode and what does each do?**

The three options are deny, allow vms, and allow all. 

 * Deny - The traffic is hidden from the VM. 
 * Allow VM's - All traffic is hidden except for the traffic that is coming from other VM's
 * Allow all - This is where all traffic is seen by the network adapter. 

4. **What is Port Forwarding?**
 
This is when you redirect the traffic to another port and IP address as opposed to the originally assigned port and IP Address. 

## Work Cited

Bose, M. (2019, July 16). VirtualBox Network Settings: All You Need to Know. Official NAKIVO Blog. https://www.nakivo.com/blog/virtualbox-network-setting-guide/

## Things I want to know more about
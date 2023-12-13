### Active Directory

* Why this topic matters as it relates to what you are studying in this module.

Active Directory is very important because it is being used by many different companies as a way to organize their employees and to keep track and control the usage and permissions. 

1. **What exactly is “Active Directory” and are the key services it provides?**

It is an identity management service that was created and introduced by Microsoft. (_What Is Active Directory (AD)?_, n.d.)

2. **What are the differences between a domain, forest, and tree in Active Directory?**
 
 The domain consists of multiple users, devices, and group information. A tree consists of a collection of more than one domain that share the dame DNS root name. A forest is a collection of one or more trees that share the same schema but not the same DNS root name. 

3. **How can objects (e.g. users, devices) within a domain be grouped?**

They can be grouped in the same OU (Organizational Units) this will help implement the group policies and in that case, there can be different group policies for different OU. When a new user or device is added to Active Directory you would just need to place them in that OU and submit a GPUPDATE /FORCE and the new group policies will then be applied to the device.  

4. **Explain the benefits of Active Directory, as you would to a family member.**

Active Directory is like an agenda where you can create sections for certain people and devices. With in each section is a set of rules and wherever that person is placed they would have to abide by the rules in that specific section. 

## Work Cited

_What is Active Directory (AD)?_ (n.d.). CyberArk. https://www.cyberark.com/what-is/active-directory/

## Things I want to know more about
### RADIUS Authentication    

* Why this topic matters as it relates to what you are studying in this module.

Learning about the process of AAA and how it helps process the information from the user to the server is great to know for troubleshooting and to also help set up a more secure network. 

## Computer Network - AAA 

1. **Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.**

Authentication is similar to when you go to a library. The library is usually open to the public and everyone is authenticated to go in. Authorization is the act of someone going through the library to browse, but they are only authorized to access certain parts of the library. Places like the employee break room or the back of the library is not authorized for the public to access. Last, accounting is similar to checking out a book. This captures and tracks what books you are borrowing and it also tracks when you return the book. 

2. **What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?**

 The administrator should use the local database as a backup. _(Computer Network | AAA (Authentication, Authorization and Accounting)_, 2018)

3. **What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.**

 The NAS takes the information that is sent from the user and sends it to the ACS server to go through the AAA process. 

     +---------------------+
     |    User Device      |
     +---------------------+
              |
              | Requests Access
              |
     +---------------------+
     |        NAS          |
     | (Network Access     |
     |      Server)        |
     +---------------------+
              |
              | Forwards AAA Requests
              | (Authentication, Authorization, Accounting)
              |
     +---------------------+
     |        ACS          |
     | (Access Control     |
     |      Server)        |
     +---------------------+
              |
              | Processes AAA Requests
              | Enforces Policies
              | Sends Responses
              |
     +---------------------+
     |      Network        |
     |     Resources       |
     +---------------------+


## RADIUS Concepts  

1. **What are the benefits of using RADIUS for authentication and authorization?**

This provides a central place that all remote servers can share. This will give the user easier access to secure the network and also a central location to set up company policy.

2. **What is RADIUS and what does it stand for?**

Remote Authentication Dial-In User Service (Loshin, 2021)

3. **Research: What encryption algorithms does RADIUS use?**

RADIUS uses protocols, the PAP (Password Authentication Protocol) and CHAP (Challange Handshake Authentication Protocol). 

## Work Cited

_Computer Network | AAA (Authentication, Authorization and Accounting)_. (2018, June 26). GeeksforGeeks. https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/

Loshin, P. (2021, September). RADIUS _(Remote Authentication Dial-In User Service)_. Archive.today. https://archive.is/27Y19#selection-665.0-665.51

## Things I want to know more about
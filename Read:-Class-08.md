# Readings: RADIUS Authentication

[Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

## Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
    Authentication (Who are you?): Think of authentication like a secret handshake. When you want to enter 
                                   a special club, you must show that you know the unique, secret handshake 
                                   only members know. In the computer world, it's like entering a password 
                                   or using a fingerprint to prove you're the right person.

    Authorization (What can you do?): Once you're inside the club, there are different areas you can 
                                      access. Authorization is like having a membership card that says 
                                      which rooms you're allowed to enter. For example, some members might 
                                      have access to the swimming pool, while others can only go to the 
                                      library.

    Accounting (What did you do?): Imagine the club wants to keep track of what everyone does inside. 
                                   Accounting is like having a record of the activities – how long you 
                                   stayed, what rooms you visited, and what you did there. It's a way to 
                                   make sure everyone is using the club's facilities appropriately.

## What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
    If the ACS server fails to authenticate a user, the administrator should have a backup plan. In the 
    method list (a set of instructions for AAA), the administrator should specify that if the ACS server 
    fails, the device should use its own local database for authentication. It's like having a spare key to 
    your house in case the main/primary key doesn't work.

## What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
    The Network Access Server (NAS) acts as the gatekeeper between users and the network resources. In the 
    AAA implementation using an ACS server, the NAS is responsible for handling user authentication 
    requests and interacting with the ACS server to determine whether a user should be granted access.

    +-------------------+           +-------------------+
    |                   |           |                   |
    |   User Device     | --------- |   Network Access  |
    |                   |    |      |       Server      |
    +-------------------+    |      |                   |
                             |      +-------------------+
                             |
                             |
                             |
                             V
                   +-------------------+
                   |                   |
                   |  ACS Server       |
                   |                   |
                   +-------------------+


[RADIUS Concepts](https://archive.is/27Y19)
    The user device connects to the Network Access Server (NAS), which then forwards the authentication request to the ACS server. The ACS server 
    decides whether to allow or deny access based on the provided credentials. If access is granted, the NAS permits the user to connect to the 
    network resources. The NAS plays a crucial role in facilitating communication between the user and the ACS server during the AAA process. The 
    user device connects to the Network Access Server (NAS), which then forwards the authentication request to the ACS server. The ACS server
    decides whether to allow or deny access based on the provided credentials. If access is granted, the NAS permits the user to connect to the 
    network resources. The NAS plays a crucial role in facilitating communication between the user and the ACS server during the AAA process.

## What are the benefits of using RADIUS for authentication and authorization?
    Centralized Management: RADIUS allows for centralized management of user profiles in a database shared among remote access servers. This 
                            It provides better security by applying policies at a single network point and makes tracking usage and maintaining 
                            statistics easier.

    Flexibility Across Networks: Originally designed for dial-in users, RADIUS is now widely used for various remote access scenarios, including 
                                 wireless and Ethernet networks. It offers flexibility in supporting different types of network access.

    Industry Standard: RADIUS is a widely adopted industry standard, ensuring compatibility and interoperability among different networking 
                       products. It provides a standardized way for network access servers and authentication servers to communicate.

    Scalability: RADIUS supports large numbers of users, making it suitable for scenarios where many users need remote access to networks, such as 
                 in corporate environments or internet service providers (ISPs).

    Secure Authentication Methods: RADIUS supports secure authentication methods like Challenge Handshake Authentication Protocol (CHAP), enhancing 
                                   the overall security of the authentication process.

## What is RADIUS and what does it stand for?
    RADIUS stands for Remote Authentication Dial-In User Service. It is a client-server protocol and software that facilitates communication 
    between remote access servers and a central server. The primary purpose of RADIUS is to authenticate dial-in users and authorize their access 
    to a network or service.
## Research: What encryption algorithms does RADIUS use?
    RADIUS itself does not specify the use of specific encryption algorithms for securing the authentication process. Instead, the choice of 
    encryption depends on the specific authentication method being employed. In the case of RADIUS, two common authentication protocols are 
    mentioned:

    Password Authentication Protocol (PAP): This method involves sending the user's ID and password in a clear, unencrypted form to the RADIUS 
    server. It does not provide encryption for the authentication exchange.

    Challenge Handshake Authentication Protocol (CHAP): CHAP is considered more secure than PAP because it involves a three-way handshake and 
    relies on an encrypted shared secret between the client and server. The encryption used in CHAP enhances the security of the authentication 
    process.

    It's important to note that while RADIUS itself may not mandate specific encryption algorithms, the security of the authentication process 
    depends on the methods chosen, and modern implementations often use strong encryption techniques to ensure the confidentiality and integrity of 
    user credentials.
Videos

    [Authentication Methods](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)
    [Defense in Depth](https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/)
    [RADIUS and TACACS](https://www.professormesser.com/security-plus/sy0-401/radius-and-tacacs-2/)
    [Kerberos](https://www.professormesser.com/security-plus/sy0-401/kerberos-2/)
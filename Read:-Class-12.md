Readings: Domain Controller

[What is a Windows Domain and How Does It Affect My PC?](https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/)

## Explain the role of a Domain Controller?
    A Domain Controller is a server that manages security authentication requests within a Windows domain. Its primary 
    role is to authenticate and authorize users, computers, and services within the domain. The Domain Controller holds a 
    centralized database of user accounts, passwords, and security-related information. It authenticates users logging 
    into computers within the domain and enforces security policies, ensuring that only authorized users can access 
    network resources.
## What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?

### Benefits:

    User Convenience: Users can move between different computers within the domain and log in using their credentials, 
                      providing a seamless and consistent experience.
    Centralized Management: Administrators can manage user accounts, passwords, and permissions centrally on the Domain 
                            Controller, making it easier to control access and implement security policies.
### Security Risks:

    Single Point of Failure: If the Domain Controller becomes unavailable, users may face difficulty logging in and 
                             access to resources could be disrupted.
    Security Vulnerabilities: Compromising the Domain Controller could result in unauthorized access to the entire 
                              domain. Therefore, protecting the Domain Controller is crucial for overall security.

## Describe how group policies are used in domains?
    Group policies in domains allow administrators to centrally manage and enforce specific settings, configurations, and 
    restrictions across all computers within the domain. Group policies are applied to users and computers based on their 
    organizational units (OU) in Active Directory. Some use cases of group policies include:

    Security Policies: Enforcing password policies, account lockout policies, and other security configurations.
    Desktop Configurations: Controlling desktop appearance, screensaver settings, and control panel access.
    Software Installation: Remotely installing, updating, or uninstalling software on domain-joined computers.
    Network Configurations: Managing network settings, drive mappings, and firewall rules.

## In what other ways can you think of that domains could be used beyond what was presented in the reading?
    Domains can be utilized in various ways:
    Centralized File Sharing: Domains facilitate centralized file sharing, allowing users to access shared files and 
                              folders stored on network servers.
    Email and Collaboration: Integration with domain-based email servers and collaboration platforms for seamless 
                             communication and document sharing.
    Print Management: Centralized control over network printers, allowing administrators to manage and configure printers 
                      across the domain.
    Remote Desktop Services: Domains can be used to implement Remote Desktop Services (RDS), providing users with remote 
                             access to applications and desktops.
    Authentication for Web Services: Domains can extend their authentication services for web applications, ensuring a 
                                     single sign-on experience for users.
Skim

    [Top 10 Dangerous DNS Attacks Types and The Prevention Measures](https://cybersecuritynews.com/dns-attacks/)

Videos

    [Overview of DNS](https://www.professormesser.com/network-plus/n10-008/n10-008-video/an-overview-of-dns-n10-008/)
    [DNS Record Types](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dns-record-types-n10-008/)
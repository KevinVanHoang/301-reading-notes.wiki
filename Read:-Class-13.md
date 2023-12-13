Readings: Active Directory

[What is Active Directory?](https://www.cyberark.com/what-is/active-directory/)

## What exactly is “Active Directory” and are the key services it provides?
### Active Directory (AD) is Microsoft’s directory and identity management service for Windows domain networks. It serves as a centralized database to store information about network users, devices, and resources. The key services it provides include:

    Active Directory Domain Services (AD DS): Manages users and resources, authenticates users, and controls access to 
                                              network resources.

    Active Directory Lightweight Directory Services (AD LDS): A lightweight version for directory-enabled applications.

    Active Directory Certificate Services (AD CS): Issues and manages digital security certificates.

    Active Directory Federation Services (AD FS): Shares identity and access management information across organizations.

    Active Directory Rights Management Services (AD RMS): Manages information rights, controlling document access 
                                                          permissions.

### Key features include a schema defining object classes, a global catalog for detailed information, a query and index mechanism for efficient data retrieval, and a replication service for data dissemination across the network.

## What are the differences between a domain, forest, and tree in Active Directory?
    Domain: A collection of objects (users, devices) sharing the same AD database, identified by a DNS name (e.g., 
            company.com).

    Tree: One or more domains with a contiguous namespace (common DNS root name), forming a hierarchical structure (e.g., 
          marketing.company.com, engineering.company.com).

    Forest: One or more trees sharing a common schema, global catalog, and directory configuration but not part of a 
            contiguous namespace. It serves as the security boundary for an enterprise network.

## How can objects (e.g. users, devices) within a domain be grouped?
    Objects within a domain can be grouped into organizational units (OUs). OUs simplify administration and policy 
    management. Administrators can create arbitrary OUs to mirror functional, geographical, or business structures and 
    apply group policies to OUs for streamlined administration. OUs also facilitate the delegation of control over 
    resources to various administrators.

## Explain the benefits of Active Directory, as you would to a family member.
    Security: Active Directory helps businesses enhance security by controlling access to network resources, ensuring 
              that only authorized users can access sensitive information.

    Extensibility: Companies can easily organize Active Directory data to align with their organizational structure and 
                   business needs, adapting it as the organization evolves.

    Simplicity: Administrators can centrally manage user identities and access privileges across the enterprise, reducing 
                complexity and operational expenses.

    Resiliency: Active Directory supports redundant components and data replication, ensuring high availability and 
                business continuity, so even if one part fails, the network remains accessible.

Videos

    [DHCP Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dhcp-overview-n10-008/)
    [Configuring DHCP](https://www.professormesser.com/network-plus/n10-008/n10-008-video/configuring-dhcp-n10-008/)
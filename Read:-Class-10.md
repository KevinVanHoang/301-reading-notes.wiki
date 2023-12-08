# Readings: VPC

## How can one host within a VPC any services that need to be public?
    To host services within a VPC that need to be public, you can leverage features like Network Address Translation (NAT) 
    to map private IP addresses to public IP addresses. Additionally, you can configure specific subnets or VLANs within 
    the VPC to be publicly accessible, allowing external traffic to reach the hosted services.

## What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
### Publicly-Accessible Part:
    Public Websites: Websites or applications meant for public access, such as e-commerce sites, blogs, or 
                     informational pages.
    API Endpoints: Publicly accessible APIs that external developers or applications can consume.
    Load Balancers: Public-facing load balancers distributing traffic to backend services.

### Privately-Accessible Part:
    Database Servers: Databases storing sensitive information accessed only by internal applications.
    Internal APIs: APIs serving communication between internal systems.
    Development Environments: Environments used for testing and development, not meant for public access.


## What are the trade-offs of using a VPC vs traditional infrastructure?
### Advantages of VPCs:
    Scalability: VPCs offer the scalability of public cloud services, allowing users to scale resources as needed.
    Hybrid Cloud Deployment: Easy integration with public clouds and on-premises infrastructure through VPNs facilitates 
                             hybrid cloud deployment.
    Better Performance: Cloud-hosted services often provide better performance compared to on-premises servers.
    Better Security: Public cloud providers invest in robust security measures, benefiting smaller businesses or those 
                     with stringent security requirements.
### Trade-offs of VPCs:
    Dependency on Internet Connectivity: VPCs rely on internet connectivity, which can pose challenges if there are 
                                         issues with the internet connection.
    Cost Considerations: While scalability is an advantage, it can lead to increased costs, especially if resources are 
                         not optimized.
    Potential Limited Control: Some organizations may prefer traditional infrastructure for greater control over physical 
                               servers and network components.
    Security Concerns: Despite advancements in cloud security, some organizations may have reservations about entrusting 
                       critical data to external cloud providers.

## Advantages of Traditional Infrastructure:
    Control: Organizations have direct control over hardware, network configuration, and security measures.
    Predictable Costs: Traditional infrastructure may offer more predictable costs without the variability of cloud 
                       pricing.

## Trade-offs of Traditional Infrastructure:
    Limited Scalability: Scaling traditional infrastructure can be slower and may require significant upfront investment.
    Maintenance Challenges: Organizations bear the responsibility of maintaining and updating hardware, which can be 
                            resource-intensive.
    Flexibility: Traditional infrastructure may lack the flexibility and agility offered by cloud-based solutions.

Reading

[What is a Virtual Private Cloud(VPC)](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)
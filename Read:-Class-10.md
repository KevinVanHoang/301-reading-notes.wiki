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

## What are the trade-offs of using a VPC vs traditional infrastructure?

Reading

[What is a Virtual Private Cloud(VPC)](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)
Readings: Network Address Translation


[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

## What is the main purpose for implementing NAT on a network?
    To allow multiple devices to access the Internet through a single public address.

## At what layer of the OSI model does NAT happen?
    NAT primarily operates at the OSI model's Network Layer (Layer 3). It involves translating IP
    addresses (source and destination) in the packet headers, a function of the Network Layer.

## What happens to packets when NAT runs out of addresses in the pool of available IPs?
    When NAT runs out of addresses in the pool of available IPs, it will drop incoming packets. If 
    no more available addresses are in the pool, the NAT device cannot assign a public IP to a new 
    internal device trying to access the Internet. This situation can lead to connectivity issues for 
    that device.
## What disadvantage does using NAT pose for routers?
    The disadvantage of using NAT for routers is that it introduces delays in the switching path. NAT
    involves rewriting IP addresses and port numbers in packets, which adds processing overhead.
    Additionally, specific applications and protocols may not work correctly with NAT enabled, and it
    can complicate the implementation of tunneling protocols like IPsec, as routers are primarily
    designed to work at the network layer and not tamper with transport layer (port) information.
Videos

    [Network Address Translation (NAT)](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)
    [Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)
    [IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)                                                                                                                                                                                                                                                                
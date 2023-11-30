Reading

[VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

## Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
    By using a Host-Only Adapter, you can simulate a scenario where the virtual machine is disconnected
    from the external network, similar to unplugging the Ethernet cable.
 
## Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
    If you want to run a server on a virtual machine that should be fully accessible from your physical
    local area network (LAN), the best network mode in VirtualBox would be `Bridged Adapter`.

## What are the three options of promiscuous mode and what does each do?
    
    Deny - Any traffic that is not intended for the virtual network adapter of the VM is hidden from the 
           Virtual Machine.
    Allow VMs - All traffic is hidden from the Virtual Machine network adapter except the traffic
                transmitted to and from other Virtual Machines.
    Allow All - There are no restrictions in this mode.

## What is Port Forwarding?
    Port forwarding is a process of intercepting traffic addressed to the appropriate IP address and port
    and redirecting that traffic to a different IP address and/or port.
Videos

    [Network Topologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)
    [Routing Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)
    [Dynamic Routing](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)
    [Network Switching Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/)
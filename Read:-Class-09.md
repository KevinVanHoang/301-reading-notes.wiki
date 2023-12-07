# Readings: Traffic Mirroring



[How to capture network traffic? SPAN vs TAP](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)

## What are the differences between SPAN and TAP?
### Port Mirroring (SPAN)
    Method: Copies packets from selected source ports to a destination port for analysis.
    Configuration: Inexpensive, flexible, and remotely configurable.
    Commonly Used For: Capturing intra-switch traffic monitoring several ports simultaneously.
    Advantages: Low cost, remote configuration, suitable for capturing intra-switch traffic.
    Drawbacks: CPU resource consumption, risk of packet loss, potential impact on switch performance.
### Network TAP (Terminal Access Point)
    Method: Passively captures traffic by replacing the network cable between two points with a TAP device.
    Configuration: Hardware device with at least three ports (A, B, and monitor), not as flexible as SPAN.
    Commonly Used For: Monitoring traffic between two points, providing full visibility.
    Advantages: No risk of dropped packets, monitoring all packets, full visibility.
    Drawbacks: Costly, may require two listening interfaces, not suitable for intra-switch traffic observation.
## What types of network devices can support network traffic mirroring?
    Port Mirroring (SPAN): Supported by most switches.
    Network TAP: A dedicated hardware device with at least three ports (A, B, and monitor).
## How can network traffic mirroring be used for network security?
    Port Mirroring (SPAN): Supported by most switches.
    Network TAP: A dedicated hardware device with at least three ports (A, B, and monitor).
## Are there any legal or ethical considerations when using network traffic mirroring?
    Privacy: Ensure that the monitoring complies with privacy regulations and policies.
    Access Authorization: Only authorized personnel should have access to the mirrored traffic.
    Data Protection: Take measures to protect sensitive information captured during monitoring.
    Notification: Inform network users about the existence of monitoring practices.
Videos

[Logs and Monitoring](https://www.professormesser.com/network-plus/n10-008/n10-008-video/logs-and-monitoring-n10-008/)
# Readings: Web Server Deployment



Review the Submission Instructions for guidance on completing and submitting this assignment.
Reading

[What is NGINX?](https://www.nginx.com/resources/glossary/nginx/)

## What are some common use cases for NGINX?
    Web Server: NGINX serves as a high-performance web server, handling static content efficiently and
                offloading dynamic content to application servers.
    Reverse Proxy: It acts as a reverse proxy, distributing client requests among multiple servers,
                   enhancing load balancing and improving overall system performance.
    Load Balancing: NGINX distributes incoming network traffic across multiple servers, ensuring optimal
                    resource utilization and preventing overload on a single server.
    SSL/TLS Termination: NGINX can handle SSL/TLS termination, offloading the encryption/decryption process
                         from application servers and enhancing security.
    Caching: It provides caching capabilities, reducing the load on backend servers by serving cached
             content and improving response times.
    API Gateway: NGINX is an API gateway that manages and secures API traffic between clients and
                 backend services.

## How does NGINX handle tasks that could slow down the web server?
    
    Event-Driven Architecture: NGINX uses an event-driven architecture, allowing it to handle a large
                               number of connections concurrently without needing a separate thread or 
                               process per connection.
    Asynchronous Processing: NGINX utilizes asynchronous processing, enabling it to handle multiple tasks
                             simultaneously without waiting for one task to be completed before starting
                             another.
    Efficient Resource Utilization: NGINX is designed for efficiency, utilizing resources such as CPU and
                                    memory judiciously to maximize performance.
    Connection Pooling: NGINX efficiently manages and reuses connections, reducing the overhead associated
                        with opening and closing connections for each client request.
    Load Balancing: NGINX's load balancing capabilities distribute incoming requests across multiple 
                    servers, preventing overload on a single server and improving overall system 
                    performance.

## Describe, as if to a non-technical friend how to actually pronounce “NGINX”, and why an org might choose to use it.
    Engin-ex, engines are often associated with speed, so it would help you remember what they can do. 
    NGINX keeps evolving and ensures you’ll stay at the cutting edge of web performance.
Videos

    [Network Architectures](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-architectures-n10-008/)
    [Network Devices](https://www.professormesser.com/network-plus/n10-008/n10-008-video/networking-devices-n10-008/)
    [Network Connectors](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-connectors-2/)
    [Ethernet Standards](https://www.professormesser.com/network-plus/n10-008/n10-008-video/ethernet-standards-n10-008/)
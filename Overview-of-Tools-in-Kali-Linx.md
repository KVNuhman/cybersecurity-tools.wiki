## Information Gathering Tools
### I. NMAP

High level summary
> Nmap is a popular open-source tool used for network exploration, management, and security auditing. It is designed to scan IP addresses and ports in a 
> network and detect installed applications 1. Nmap can help network administrators find which devices are running on their network, discover open ports 
> and services, and detect vulnerabilities . It is also used by penetration testers to map an entire network and find its open ports and services.

Recommendation
> * Network impact: Nmap scanning can generate significant network traffic, especially during intensive scans. Be mindful of the impact on network performance and availability.
> * Targeted scanning: Avoid indiscriminate scanning of networks. Customize scans based on specific requirements, such as scanning specific ports or targeting a subset of hosts.
> * Data protection: When scanning networks, be cautious not to expose sensitive information. Ensure that the data collected is protected and used only for its intended purpose.

### Methodologies
> It's a free tool available in Kali Linux.

`nmap 192.168.1.0/24` : This enables us to scan all the host in the network and see which are the ones up and running.
 



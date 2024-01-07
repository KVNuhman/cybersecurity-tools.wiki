# I. Information Gathering Tools
## 1. NMAP

High level summary
> Nmap is a popular open-source tool used for network exploration, management, and security auditing. It is designed to scan IP addresses and ports in a 
> network and detect installed applications 1. Nmap can help network administrators find which devices are running on their network, discover open ports 
> and services, and detect vulnerabilities . It is also used by penetration testers to map an entire network and find its open ports and services.

Recommendation
> * Network impact: Nmap scanning can generate significant network traffic, especially during intensive scans. Be mindful of the impact on network performance and availability.
> * Targeted scanning: Avoid indiscriminate scanning of networks. Customize scans based on specific requirements, such as scanning specific ports or targeting a subset of hosts.
> * Data protection: When scanning networks, be cautious not to expose sensitive information. Ensure that the data collected is protected and used only for its intended purpose.

Methodologies
> It's a free tool available in Kali Linux.

`nmap 192.168.1.0/24` : This enables us to scan all the host in the network and see which are the ones up and running.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/3004b51b-dfbe-4aad-8695-2dc445e8e8d4)

`nmap -sn 192.168.1.100`: Used to perform a ping scan (also known as a "ping sweep") on the specified IP address range.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/5f9c92bb-7a6c-47eb-aac9-d7b1b3f503b6)

`nmap -sV 192.168.1.100` : This flag is used to probe open ports and determine the service/version information

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/9defb807-7cb9-4f9f-b40e-da54a5d260a5)

`sudo nmap -O 192.168.1.100` : It used to perform OS fingerprinting on the specified IP address.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/e1e07e9a-40b8-4def-ace9-83e9564cc400)


## 2. Netcat
High-Level Summary
> Netcat functions as a back-end tool that allows for port scanning and port listening. In addition, you can actually transfer files directly through Netcat or use it as a backdoor into other networked systems

Recommendations
> * Get Permission : Always get permission before using Netcat on any system or network.
> * Use Encryption : Prefer secure protocols like SSH to keep communications encrypted.
> * Mind Firewalls : Respect firewall rules on both client and server sides to avoid security alerts.
> * Document Activities : Document why and how you're using Netcat, and be aware that activities may be logged.
> * Be Careful with Daemons : Avoid running Netcat as a daemon unless necessary, as it can pose security risks.
> * Secure File Transfers : Verify sources and destinations when using Netcat for file transfers.
> * Limit Listening : Limit Netcat listening to specific IPs or networks instead of all interfaces.
> * Keep Software Updated : Keep Netcat updated to fix bugs and address security issues.
> * Know Network Ownership : Understand who owns the network and ensure you have the right to test it.
> * Educate Team : Educate your team about Netcat's proper usage and potential risks.
> * Consider Alternatives : For specific tasks, consider using more secure alternatives like SSH.

Methodologies
> Netcat methodologies include port scanning, listening on ports, file transfer, chat, remote shell, banner grabbing, and custom scripting for targeted tests

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/a6b874ab-fd94-4d64-bc45-0e9e8d97fa5e)


# 3. Dmitry

High-Level Summary
> Dmitry is a tool that quickly gathers basic information about a website or domain, like who owns it, what servers it uses, and related details, helping security professionals in early stages of investigation.

Recommendations
> Information Gathering Tool through which we can get all basic required information of it

 Methodologies
> In Kali Linux only it is pre defined tool which can be used for Information Gathering Scope of this Tool is to scan possible subdomains, email addresses, tcp port scan of a host, lookup on the IP address of a host.

`dmirty -i google.com` : Dmitry will perform various queries and lookups to collect information about the domain "google.com." The gathered information may include WHOIS data, DNS details, network-related information, and more.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/9ef267a1-4f38-466a-9d4a-757254ddf465)

`dmitry -s google.com` : Dmitry will conduct a more extensive analysis, which may include additional domain-related details such as subdomains, network infrastructure, and other relevant information. This goes beyond the basic WHOIS lookup and provides a more in-depth view of the target domain

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/a3f6fd94-e9f5-4710-8080-d69527940f5b)

`dmitry -e amrita.edu` : Performs a search for possible email addresses.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/364f26a9-3802-4b15-8e9d-9972ec567f1b)

# II. Vulnerability Analysis Tools

## 1. Legion

High-Level Summary
> Legion tool is a super-extensible and semi-automated network penetration testing framework. GUI with panels and a long list of options that allow pentesters to quickly find and exploit attack vectors on hosts. It has the feature of real-time auto-saving of project results and tasks. Legion also provides services like Automatic recon and scanning with NMAP, whataweb, sslyzer, Vulners, webslayer, SMBenum, dirbuster, nikto, Hydra, and almost 100 auto-scheduled scripts are added to it. Modular functionality of Legion Tool allows users to easily customize Legion. 

Recommendation
> Automatic detection of CVEs (Common Vulnerabilities and Exposures and CPEs (Common Platform Enumeration).

Methodologies
> Its free utility tool available in Kali Linux which is GUI Based and also we can customize it.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/fde90820-e7f8-4aa4-9fad-29fb647f402f)

Ip address or url can be used to check for vulnerabilities

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/7fb49249-ba1c-415f-958d-c0d010eb079e)

Several tools will be used for information gathering and find out the CVEs(Common Vulnerability and exposure of the url or ip address)

A picture captured by the screenshot tool
![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/217a58b6-4efb-4298-a1ba-7a2c51ca687f)

## 2. Nikto

High-Level Summary
> Nikto is an open-source web server scanner which performs comprehensive tests against web servers for multiple items. You can use Nikto with any web servers like Apache, Nginx, IHS, OHS, Litespeed, and so on. Nikto can check for server configuration items such as the presence of multiple index files, HTTP server options, and will attempt to identify installed web servers and software. Items and plugins scanned by Nikto are frequently updated and can be automatically updated.

Recommendation
> This Tool is majorly used in port scanning and security auditing.

Methodologies
> Nikto employs methodologies such as server identification, directory enumeration, SSL/TLS assessment, CGI vulnerability scanning, and authentication checks to comprehensively analyze web servers, detecting outdated software, known vulnerabilities, and potential security risks for effective security assessments.

`nikto -h amrita.edu` : Nikto performs a web server scan on the domain "amrita.edu," conducting various tests to identify potential vulnerabilities, outdated software, misconfigurations, and security risks associated with the web server hosted at that domain. The scan results provide valuable information to assess and improve the security posture of the web server.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/2ca6d32f-cc95-4a5a-89c7-a996388dfab4)

`nikto -h google.com -p 80` : Nikto performs a web server scan on "google.com" specifically targeting port 80. Nikto will analyze the web server on port 80 for potential vulnerabilities, misconfigurations, and security risks, providing a detailed report of its findings.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/77785b61-4d57-4b7c-ae00-468dafcff514)

## 2. Lynis

High-Level Summary
> Lynis is a security auditing tool for Linux systems, including Kali Linux, that scans for vulnerabilities, provides compliance checks, and offers recommendations for system hardening through detailed reports.

Recommendations
> Regularly run Lynis, address identified vulnerabilities and implement recommended hardening measures to ensure ongoing security compliance on your Linux system.

Methodologies
> Lynis utilizes a combination of methodologies for security auditing, including vulnerability scanning, compliance checks based on industry standards, and the evaluation of system configurations to provide actionable recommendations for system hardening.

`lynis audit system -Q` : The lynis audit system -Q command is used to perform a quick system audit with Lynis, focusing on essential checks. The -Q option stands for "Quick Audit," and it is designed to provide a faster overview of the system's security status with less detailed output compared to a full audit.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/35b13824-82bc-40a5-b81c-e0a14d5fbe6e)

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/e5b7399f-0261-40b5-b8f5-1d92ebf0492f)

# III. Web Application Analysis Tools in kali Linux

## 1. Burp Suite

High-Level Summary
> Burp Suite is a cybersecurity tool designed for web application security testing. It is help in finds bugs in the websites and is gui based tool. There are 3 additions of burp suite
> * Burp suite community (Free)
> * Burp suite professional
> * Burp suite Enterprise

Recommendation
> It is used to perform security testing in web application and also finding exploits in that surface.

Methodology
> It contain many features some them are
> * Proxy: Burp Suite acts as a proxy server between the user's browser and the target web application. It allows the user to intercept and modify the communication between the two, enabling the analysis and manipulation of HTTP requests and responses.
> * Intruder: Burp Intruder is a powerful tool for performing automated attacks against web applications. It can be used to test the susceptibility of an application to different types of attacks, such as brute force and parameter tampering.

Burp suite is set up so that we are able to intercept the requests and manipulate them accordingly.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/1e505a62-0f5b-409e-9545-0b8b11fd6c13)

## 2. Wpscan

High-Level Summary
> WordPress is known to have many flaws and vulnerabilities. WPScan will scan the WordPress website for its version, plugins, users and also has an in-built password cracker.

Recommendations
> This Tool is majorly used in port scanning and security auditing.

Methodology
> Its free utility tool available in kali Linux.



## 3. WhatWeb

High-Level Summary
> WhatWeb identifies websites. It recognizes web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices..

Recommendations
> WhatWeb is recommended for use in situations where there's a need for quick and automated identification of web technologies and frameworks utilized by a given website.

Methodology
> This tool can identify and recognize all the web technologies available on the target website. This tool can identify technologies used by websites such as blogging, content management system, all JavaScript libraries. 





 



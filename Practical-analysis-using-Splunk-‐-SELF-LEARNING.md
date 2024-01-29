# ARP, DNS Spoofing

## TOOL USED HERE
### ETTERCAP
> Ettercap is a comprehensive, open-source network security tool used for analyzing, monitoring, and manipulating network traffic in a computer network. Originally developed for Unix-like operating systems, it has since been adapted for Windows as well. Ettercap operates as a man-in-the-middle (MITM) attack tool, allowing cybersecurity professionals, penetration testers, and ethical hackers to inspect and modify data as it passes through a network.

### Familiarization with tool
> So here we set the interface on which have to start sniffing and related attacks. Then we start sniffing on the interface.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/675f3ac8-3f5a-4da7-9244-7e73ad01c3bb)


## ARP SPOOFING
> ARP spoofing is the process of linking an attacker’s MAC address with the IP address of a legitimate user on a local area network using fake ARP messages. As a result, data sent by the user to the host IP address is instead transmitted to the attacker.

### CAUSE OF ATTACK
> The main cause of ARP spoofing attacks is the fundamental trust issue within the Address Resolution Protocol (ARP) itself. ARP is a network communication protocol that helps devices translate IP addresses, which are easy for humans to remember, into MAC addresses, which are the unique identifiers used by network devices.

### PREVENTION
> We can prevent it by implementing the IDS(Intrusion detection system).
Using the Arp-spoof detecting software.

### PERFORMING THE ATTACK
> First we discover all the hosts and choose the target on which we want to perform ARP spoofing attack.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/1d24f2e9-a5cd-4f02-aeb0-c3b563457a5a)

> To find the Victim gateway.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/708eb37d-f329-4fff-bee6-894e246e3a84)

> So here the target is 192.168.213.131 and the target gateway is 192.168.213.2
Then we perform the ARP poisoning attack

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/b5d6b820-6e10-4734-9937-dd91bedd04ff)

> Now we can see that we are able to see the traffic. So our attack is successful.

![WhatsApp Image 2024-01-29 at 23 10 14_c760f3e2](https://github.com/KVNuhman/cyber-tools/assets/46161259/cc74b798-8e94-49fa-8e04-5686725efb0f)


### Splunk Logs
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/dc4b46be-fbf2-4ec9-abe9-7459360862de)

> When analyze the Splunk reports we can see that http request was successful but there was no sign of showing ARP spoof.

## DNS SPOOFING
> In a DNS spoofing attack, the attacker exploits vulnerabilities in the DNS resolution process to provide false information to a DNS resolver, which is responsible for translating domain names into IP addresses. The goal of DNS spoofing is to redirect users to a fraudulent website or to intercept sensitive information.

### CAUSE OF ATTACK
> 1. Weaknesses in DNS Protocol: The DNS protocol itself can have vulnerabilities that attackers exploit. For example, if the DNS messages are not adequately protected, an attacker might inject false DNS responses into the system.
> 2. Lack of DNS Security Extensions (DNSSEC): DNSSEC is a suite of extensions to DNS designed to add an additional layer of security by signing DNS data with cryptographic signatures. If DNSSEC is not implemented or configured incorrectly, it can leave the DNS system susceptible to spoofing attacks.

### PREVENTION
> To prevent DNS spoofing, organizations and individuals should implement several key measures. Firstly, deploy DNS Security Extensions (DNSSEC) to authenticate and verify the integrity of DNS data through cryptographic signatures. Additionally, configure DNS resolvers to limit open access, ensuring they respond only to authoritative queries.

### PERFORMING THE ATTACK
> So to perform the attack we will be using the dns spoof plugin that is available in Ettercap that we previously used. And we also have to modify `/etc/ettercap/etter.conf` file and `/etc/ettercap/etter.dns` to change to perform the dns spoofing attack.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/c4a1eb5e-bcb6-4e03-a9b7-a64f462d5bf8)

> we will turn on the redirection and which website we spoof the DNS. So first start the dns spoofing using the plugin in the Ettercap plugins.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/22659bd6-93dd-4f3f-b4bf-bbfb538cecda)

> So we can see that we have dns_spoof plugin. After starting the dns spoofing we will use Arp poisoning again to make the attack successful. We will add all the gate way as the first target and others host as the second target. Now if we try to navigate to the specified website it should go to Apache server running on the attacker machine.

![image](https://github.com/KVNuhman/cyber-tools/assets/46161259/dc096df0-ffc4-402f-8c62-a0bd5ff73de6)

> When searched for `www.amrita.edu` the victim is being redirected to a custom Apache server.

### Splunk Logs
> So we can see in the splunk logs that we were redirected to other website that is a Apache server.

![WhatsApp Image 2024-01-29 at 22 37 34_a051090e](https://github.com/KVNuhman/cyber-tools/assets/46161259/bbe65d0b-e6c8-4ac9-a78b-b4a14e1cbb3f)



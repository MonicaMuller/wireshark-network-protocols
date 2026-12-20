<p align="center">
<img src="https://i.imgur.com/Pe5GT2M.png" height="40%" width="60%"/>
</p>

# Network Protocol Analysis & Connectivity Troubleshooting with Wireshark
In this project, I configured a Microsoft Azure lab environment using Windows and Linux virtual machines, captured and analyzed ICMP, SSH, DHCP, DNS, and RDP traffic with Wireshark, and simulated and resolved a network connectivity issue by modifying Azure Network Security Group rules.

## Skills Demonstrated

- Network packet capture, protocol analysis, and display filtering using Wireshark
- ICMP connectivity testing and troubleshooting through baseline testing, configuration changes, and verification
- Azure virtual machine deployment and virtual network and subnet configuration
- Network traffic filtering using Azure Network Security Groups (NSGs)
- DHCP lease renewal and DNS name resolution analysis
- Remote system access using SSH and RDP

## Lab Environment & Technologies

- **Cloud Platform:** Microsoft Azure
- **Operating Systems:** Windows 10 (21H2) and Ubuntu Server 20.04
- **Network Analysis:** Wireshark
- **Network Infrastructure:** Azure Virtual Network (VNet), subnets, and Network Security Groups (NSGs)
- **Remote Access:** Remote Desktop Protocol (RDP) and Secure Shell (SSH)
- **Command-Line Tools:** Windows PowerShell, ping, ipconfig, and nslookup
- **Protocols Analyzed:** ICMP, SSH, DHCP, DNS, and RDP

## Protocols, Commands & Wireshark Filters

| Protocol | Purpose | Command or Tool | Display Filter |
| --- | --- | --- | --- |
| ICMP | Connectivity testing and network diagnostics | `ping -t` | `icmp` |
| SSH | Secure remote command-line access | `ssh` | `ssh` |
| DHCP | Automatic IP configuration | `ipconfig /renew` | `dhcp` |
| DNS | Domain name resolution | `nslookup` | `dns` |
| RDP | Remote graphical desktop access | Remote Desktop Connection | `tcp.port == 3389` |

## Topology
<p>
<img src="https://i.imgur.com/QJJ5a5C.png" height="70%" width="70%"/>
</p>

## High-Level Steps

1. Deploy Windows 10 and Ubuntu Server virtual machines in Microsoft Azure.
2. Establish an RDP connection to the Windows VM and install Wireshark.
3. Capture ICMP traffic and establish a baseline for network connectivity.
4. Simulate a connectivity issue by configuring an inbound NSG rule to deny ICMP traffic.
5. Modify the NSG rule to allow ICMP traffic and verify restored connectivity.
6. Establish an SSH connection to the Ubuntu VM and analyze SSH traffic.
7. Renew the Windows VM's DHCP configuration and analyze DHCP traffic.
8. Perform a DNS lookup and analyze DNS queries and responses.
9. Analyze ongoing RDP traffic using port-based filtering.
10. Delete the Azure resource group and associated resources.

## What I Did

### 1. Configure the Azure Lab Environment
<p>
<img src="https://i.imgur.com/PuaPt3D.png" height="100%" width="100%"/>
</p>

I deployed two virtual machines in Microsoft Azure: VM1 running Windows 10 and VM2 running Ubuntu Server. I then used Azure Network Watcher to verify that both virtual machines were connected to the same virtual network (VNet) and subnet.

<br />

<img width="1350" height="676" alt="Wireshark Pic 2" src="https://github.com/user-attachments/assets/11a265d1-2b6e-4ca5-9cf4-99dae2c22674" />

I retrieved VM1's public IP address from the Azure portal and used Remote Desktop Connection to establish an RDP session from my physical computer. This allowed me to access the Windows virtual machine and conduct the remainder of the lab.

<br />

### 2. Capture and Analyze ICMP Traffic

<img width="1614" height="933" alt="Wireshark Pic 3" src="https://github.com/user-attachments/assets/f12963fc-2d9e-4144-ab18-2c5c0c4add15" />

After connecting to VM1, I installed Wireshark and began capturing network traffic. I applied the `icmp` display filter and used Windows PowerShell to initiate a continuous ping to VM2 using its private IP address. In Wireshark, I observed ICMP Echo Requests traveling from VM1 to VM2 and ICMP Echo Replies traveling in the opposite direction, establishing a baseline for successful network connectivity.

<br />

### 3. Simulate a Network Connectivity Issue
<p>
<img src="https://i.imgur.com/r2sTBjV.png" height="100%" width="100%"/>
</p>

After establishing successful connectivity between the two virtual machines, I created an inbound security rule in VM2's Network Security Group (NSG) to deny ICMP traffic. This allowed me to simulate a network connectivity issue and observe how the security rule affected communication between the virtual machines.

<br />

<img width="1619" height="942" alt="Wireshark Pic 5" src="https://github.com/user-attachments/assets/cf7b9bd9-2bfa-44ba-a1d8-3748ccc148b4" />

After applying the deny rule, I observed that the ping requests began timing out in PowerShell. Wireshark continued to capture outgoing ICMP Echo Requests from VM1 but no longer showed corresponding Echo Replies from VM2. Comparing these results with the earlier successful communication demonstrated the impact of the NSG rule on network connectivity.

<br />

### 4. Restore and Verify Network Connectivity
<p>
<img src="https://i.imgur.com/jDPXYbg.png" height="15%" width="15%"/>
</p>

I returned to VM2's Network Security Group and modified the inbound ICMP rule, changing its action from Deny to Allow to restore ICMP communication between the virtual machines.

<br />

<img width="1671" height="941" alt="Wireshark Pic 7" src="https://github.com/user-attachments/assets/9d726642-07ed-4286-a163-fda2f95486f2" />

After modifying the security rule, I confirmed that ICMP Echo Replies resumed in both PowerShell and Wireshark. This verified that changing the NSG rule had restored connectivity. I then stopped the continuous ping.

<br />

### 5. Capture and Analyze SSH Traffic
<img width="1675" height="938" alt="Wireshark Sec 5 Pic" src="https://github.com/user-attachments/assets/151a6075-b102-4361-a994-2d8d2b4f3936" />

I applied the `ssh` display filter in Wireshark and used PowerShell to establish an SSH connection from VM1 to VM2. I observed packets associated with establishing the SSH session, including protocol identification and key exchange, followed by encrypted SSH traffic generated during the active session. I then used the `exit` command to terminate the SSH connection and return to PowerShell.

<br />

### 6. Capture and Analyze DHCP Traffic
<img width="1718" height="962" alt="Wireshark Sec 6 Pic" src="https://github.com/user-attachments/assets/9fc67db5-98d6-475d-b856-44a122cf9aa4" />

I applied the `dhcp` display filter in Wireshark and executed `ipconfig /renew` in PowerShell to renew VM1's DHCP configuration. Although the private IP address remained unchanged, Wireshark captured a DHCP Request and DHCP Acknowledgment (ACK), demonstrating communication between the DHCP client and server during the renewal process.

<br />

### 7. Capture and Analyze DNS Traffic
<img width="1718" height="966" alt="Wireshark Sec 7 Pic" src="https://github.com/user-attachments/assets/373b4e1a-e52b-403f-947a-e9e846eabd29" />

I applied the `dns` display filter in Wireshark and used `nslookup www.google.com` in PowerShell to perform a DNS lookup. I observed DNS queries and responses in Wireshark, including A and AAAA records corresponding to the IPv4 and IPv6 addresses returned in the terminal. This demonstrated how DNS resolves domain names to IP addresses.

<br />

### 8. Capture and Analyze RDP Traffic + Clean Up Azure Resources
<img width="1716" height="968" alt="Wireshark Sec 8 Pic" src="https://github.com/user-attachments/assets/de52829a-92ad-44ec-9aa6-95da79486776" />

Since my physical computer was already connected to VM1 through Remote Desktop, RDP-related network traffic was actively being generated without requiring an additional PowerShell command. Rather than filtering by protocol name, I applied the `tcp.port == 3389` display filter to observe TCP traffic associated with the active RDP session. This demonstrated another method of filtering network traffic in Wireshark based on port numbers.

After completing the lab, I deleted the Azure resource group containing the virtual machines and associated networking resources to prevent unnecessary cloud resource consumption and ongoing charges.

<br />


✨ This was my first time using Wireshark, and I really enjoyed being able to see what was happening behind the scenes during network communication. I particularly enjoyed observing how changing a network security rule affected connectivity and being able to verify those changes at the packet level. It was a fun way to connect networking concepts with hands-on experience!

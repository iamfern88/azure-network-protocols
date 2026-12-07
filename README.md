<p align="center">
<img src="https://i.imgur.com/Ua7udoS.png" alt="Traffic Examination"/>
</p>

<h1>Azure Network Protocols and Traffic Analysis
Project</h1>
This project demonstrates how to configure Azure virtual machines, analyze network traffic using Wireshark, test communication between Windows and Ubuntu virtual machines, and troubleshoot connectivity using Azure Network Security Groups (NSGs).
The lab focuses on ICMP, SSH, and DNS traffic to demonstrate how network communication works and how security rules affect connectivity. <br />


<h2>Lab Environment</h2>

Tools and technolgies

- Microsoft Azure (Virtual Machines/Compute)
- Windows 10 virtual machine
- Ubuntu Linux virtual machine
- PowerShell
- SSH
- DNS
- ICMP
- Azure Network Security Groups

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)
- Ubuntu Server 20.04

<h2>High-Level Steps</h2>

- Create a Network Security Group (NSG)
- Associate the NSG
- Define Security Rules to Inspect Traffic
- Traffic Evaluation and Logging

<h2>Network diagram</h2>
  
<p><img width="1674" height="1218" alt="image" src="https://github.com/user-attachments/assets/1eac38c2-db76-47c9-8e81-dbf848737cff" />
</p>

- The diagram above shows my networking lab environment. I used my MacBook to remotely connect to a Windows 10 virtual machine through Microsoft Remote Desktop. From Windows, I communicated with an Ubuntu virtual machine using its private IP address. I used Wireshark to capture and analyze network traffic, including ICMP, SSH, and DNS.</h4>
  
<h2>Step 1: Create the Azure Resource Group</h2>

Create a resource group to organize the Azure resources used in this lab.

- Sign in to the Microsoft Azure Portal.
- Search for <b>Resource groups</b>.
- Select <b>Create</b>.
- Select the subscription used for the lab.
- Enter the resource group name and select the Azure region.
- Review the configuration and select <b>Create</b>.
- Open the resource group to verify that it was created.

-Screenshot 1: Resource group creation settings.

-Screenshot 2: Resource group used in the lab.

The resource group provides a central location for organizing and managing the Azure resources used in the lab.

<h2>Step 2: Create the Windows 10 Virtual Machine</h2>

Deploy a Windows virtual machine to run network tests and capture traffic with Wireshark.

- In the Azure portal, search for <b>Virtual machines</b>.
- Select <b>Create</b> and choose <b>Azure virtual machines</b>.
- Select the subscription and resource group created for the lab.
- Enter the virtual machine name and select the appropriate region.
- Choose the Windows image used in the lab.
- Configure the VM size, administrator credentials, and required network settings.
- Review the configuration and select <b>Create</b>.
- Wait for deployment to finish.
- Open the VM overview and record its private IP address.

-Screenshot 3: Windows VM configuration

-Screenshot 4: Windows VM deployment or overview.

-Screenshot 5: Windows VM networking details showing its private IP address.

The Windows VM provides the environment used to initiate connectivity tests and inspect network traffic.

<h2>Step 3:Create the Ubuntu Virtual Machine</h2>

Deploy a Linux virtual machine to act as the destination for connectivity and SSH tests. 

- Return to <b>Virtual machines</b> in the Azure portal.
- Select <b>Create</b> and choose <b>Azure virtual machine</b>.
- Select the same subscription and lab resource group.
- Enter the Ubuntu VM name and select the appropriate region.
- Choose the Ubuntu image used in the lab.
- Configure the VM size, authentication method, and network settings.
- Verify the virtual network and subnet configuration required for private communication with the Windows VM.
- Review and create the VM.
- Open the Ubuntu VM overview and record its private IP address.
- Verify that both VMs are deployed and note their private IP addresses.

-Screenshot 6: Ubuntu VM configuration.

-Screenshot 7: Ubuntu VM overview and private IP address.

-Screenshot 8: Both VMs listed in Azure.

Both virtual machines are deployed and ready for the network tests. Their private IP addresses will be used to identify the source and destination of the traffic.

<h2>Step 4:Install and Open Wireshark</h2>

Capture and inspect network packets generated during the lab.

- Connect to the Windows VM using Microsoft Remote Desktop.
- Open a web browser inside the Windows VM.
- Navigate to the official Wireshark download website and download the appropriate Windows Installer.
- Run the installer and follow the installation prompts.
- Open Wireshark.
- Select the network interface that carries the VM's network traffic.
- Start a packet capture.
- Generate network traffic in PowerShell while the capture is running.

-Screenshot 9: Wireshark installed and open in the windows VM.

-Screenshot 10: Available network interfaces before selecting the capture interface.

-Screenshot 11: Live packet capture in progress.

Wireshark captures network packets so that protocols, source and destination addresses, and communication patterns can be examined.

<h2>Step 5: Test ICMP Connectivity Between the VMs</h2>

Verify whether the Windows VM can communicate with Ubuntu VM using ICMP echo requests and replies.

- Connect to the Windows Vm.
- Open PowerShell.
- Enter the following command, replacing the placeholder with the Ubuntu VM's private IP address: ping <Ubuntu-private-IP>
- Observe whether the Ubuntu VM reponds.
- Open Wireshark and enter the following display filter: icmp
- Press Enter to apply the filter.
- Examine the captured ICMP packets.
- Select an echo request or echo reply and inspect its source and destination addresses.

-Screenshot 12: PowerShell showing the ping command and its results.

-Screenshot 13: Wireshark showing the icmp display filter and captured packets.

-screenshot 14: Packet details showing the source and destination IP addresses.

Successful ping responses indicate that ICMP communication is working between the VMs. Wireshark provides packet-level evidence of the requests and replies. If the ping fails, document the actual result and investigate the VM networking and security rules rather than assuming connectivity succeeded.

<h2>Step 6: Block and Restore ICMP using a Network Security Group</h2>

Demonstrate how an Azure Network Security Group rule can block and restore ICMP connectivity.

<b>Part A: Block ICMP Traffic</b>

- In Azure, open the Ubuntu VM.
- Navigate to its networking settings and identify the associated Network Security Groups.
- Open the NSG's inbound security rules.
- Create or modify an appropriate rule to deny inbound ICMP traffic from the Windows VM's source network or IP address.
- Ensure the rule has the correct priority and that no higher-priority rule overrides it.
- Return to the Windows VM.
- Start a continuous ping test: ping
- Observe whether the ping requests stop receiving replies.
- In Wireshark, keep the icmp filter active and examine the packets during the test.

-Screenshot 15: NSG inbound rule showing the ICMP restriction.

-Screenshot 16: PowerShell showing the ping test after the rule is applied.

-Screenshot 17: Wireshark showing the ICMP packets during the blocked test.

<b>Part B: Restore ICMP traffic</b>

- Return to the Ubuntu VM's associated NSG.
- Disable or remove the test deny rule, or restore the appropriate allow configuration.
- Verify that the required ICMP traffic is permitted.
- Return to PowerShell and observe whether ping replies resume.
- Examine the new ICMP traffic in Wireshark.

-Screenshot 18: NSG rule after restoring the configuration.

-Screenshot 19: PowerShell showing successful ping replies.

-Screenshot 20: Wireshark showing the restored ICMP communication.

Compare the connectivity results before, during, and after the rule change. This demonstrates how NSG rules affect network communication. Document the actual results you observed. If the traffic does not behave as expected, investigate the rule priority, source and destination, protocol, and other network controls.

<h2>Step 7: Establish an SSH Connection to Ubuntu</h2>

Connect remotely to the Ubuntu VM and identify SSH traffic in Wireshark

- Connect to the Windows VM and open PowerShell.
- Enter the following command, replacing the private IP address with the Ubuntu VM's actual address: ssh labuser@Ubuntu-private-IP
- If prompted, verify the host fingerprint before accepting it.
- Enter the required authentication credentials.
- After connecting, run a simple command such as: hostname
- Observe the returned hostname to verify that commands are running on the remote Ubuntu VM.
- Open another PowerShell window or return to Wireshark.
- Enter the following display filter: ssh
- Examine the captured packets and inspect the source and destination addresses.
- Type exit in the SSH session to disconnect.

-Screenshot 21: PowerShell showing the SSH command.

-Screenshot 22: Successful remote session and hostname output.

-Screenshot 23: Wireshark displaying SSH traffic with the ssh filter.

The Successful SSH session demonstrates remote access to Linux. Wireshark can identify SSH traffic, while the contents of the encrypted session are not ordinarily readable as plaintext.

<h2>Step 8: Analyze DNS Queries</h2>

Observe how DNS queries are generated when domain names are resolved to IP addresses.

- In the Windows VM, open PowerShell.
- Open Wireshark and begin capturing traffic on the appropriate interface.
- Enter the following display filter: dns
- In PowerShell, query a domain name: nslookup disney.com
- Run a second query: nslookup pixar.com
- Observe the DNS server and the returned IP addresses in the command output.
- Return to Wireshark and inspect the DNS queries and responses.
- Select a DNS packet to examine its detail, including the queries name, query type, and response information where available.

<img width="1970" height="1390" alt="image" src="https://github.com/user-attachments/assets/51f57151-7ccb-4178-b55c-3ce3dd67546b" />

-Screenshot 24: PowerShell showing the Disney DNS lookup.

-Screenshot 25: PowerShell showing the Pixar DNS lookup.

-Screenshot 26: Wireshark displaying DNS packets with the dns filter.

-Screenshot 27: Expanded packets details showing a DNS query or reponse.

DNS tranlates domain names into IP addresses. The nslookup results demonstrate name resolution, while Wireshark shows the DNS traffic generated during the tests.

<h2>Project Evidence Checklist</h2>
  
  - Resource group creation
  - Windows VM configuration and overview
  - Ubuntu VM configuration and overview
  - Both VMs and their private IP addresses
  - Wireshark installation and live capture
  - ICMP ping command and packets details
  - NSG rule blocking ICMP and the observed result
  - Restored ICMP connectivity
  - SSH command, remote session, and packet capture
  - DNS lookup commands, results, and packet details

# HomeLab Windows Server 2025 Active Directory
The goal for this home lab is to create a simulated business network through virtual machines to give me hands on IT experience. I also did the Windows Server 2025 essentials training through LinkedIn Learning

What I have used to build this Home Lab.

- Windows Server 2025.
- Windows 11 (modified to work on a Dell T1700 and iMac 2013)
    - Used Chris Titus WinUtl to remove all the AI, unwanted apps, and telemetry.  
- Linux Mint.
- VMWare Workstation.
- VirtualBox.


I know this looks like a tutorial, but I'm writing it as a story you can follow along to.

# Table of Contents

- [Windows Server 2025 Setup](#1-windows-server-2025)
- [Setup before installing Active Directoy](#setup-before-installing-active-directory)
- [Setting up Active Directory](#setting-up-active-directory)
- [Creating Userss and Computers](#creating-users-and-computers)
- [Connecting to the Domain Controller](#connecting-to-the-domain-controller)
- [Setting up a DCHP server](#setting-up-a-dhcp-server)
- [Configuring virtual network adapters](#configuring-virtual-network-adapters)

## 1. Windows Server 2025 <img src="https://windowsicons.alexmeub.com/icons/win98/png/computer_explorer-3.png" width="25">
<details>
<summary>Expand to see more.</summary>

My current VMWare VM setup:


I have 2 network adapters for the Windows Server.
First one using bridged mode to be able to get static ip from my router to access the internet.
The second adapter, which the other virtual machines would connect to the Windows Server to get a DHCP address.

Here is a diagram of how my setup should work:

![Virtual system layout](photos/VM%20layout.drawio.png)
</details>

## Setup before installing Active Directory
### Quick overview:
My first step was to setup my first network adapter to use a static IP address from my router, so I am able to install and setup Active Directory. I went through the process of finding out what my current IP address/MAC address is through the command prompt using *ipconfig /all* so I am able to reserve my current address on my routers DHCP server. In the network adapter properties I changed the *TCP/IPv4* settings to use my static IP that I just reserved. I pinged google.com to make sure that I was able to commutate with the outside world.

<details>
<summary>Click to expand too see my process💻</summary>

![Virtual system layout](photos/Pasted%20image%2020260916203156.png)

I rename both network adapters, so it is easier to distinguish their purpose.
The first adapter is for the internet.
The second adapter is for the VLAN, which I will setup later.

![Virtual system layout](photos/Pasted%20image%2020260916203256.png)

I use the command *ipconfig /all* in command prompt to see what ip address my dhcp router gave my virtual Windows Server 2025. I also wanted to see what my MAC address.

![Virtual system layout](photos/Pasted%20image%2020260916203535.png)
I entered the DHCP settings on my router. I click *view connected devices* and cross reference the MAC address from the command prompt from the list of devices on the router.

![Virtual system layout](photos/Pasted%20image%2020260916203550.png)

Made sure my static IP status was on.

![Virtual system layout](photos/Pasted%20image%2020260916203911.png)

I entered in my static ip and the DNS to the first network adapter.

![Virtual system layout](photos/Pasted%20image%2020260916203846.png)

Used the command prompt to *ping google.com* to make sure that I had access to the internet.

</details>

## Setting up Active Directory
### Quick Overview
Installed *Active Directory Domain Services* and *DHCP Server*. The DHCP Server I'll set up later Created the domain name *homelab.local*. I didn't see any results that AD DS was installed successful. I checked Local Server in Server Manager to see if my domain name was here, and it was.

<details>
<summary>Click to expand too see my process💻</summary>

![Virtual system layout](photos/Pasted%20image%2020260917132450.png)

Within the Server Manager I went to **Add roles and features**.

![Virtual system layout](photos/Pasted%20image%2020260917132544.png)

In the *Add Roles and Features* I installed *Active Directory Domain Services* and *DHCP Server*. DHCP i will get to later.

![Virtual system layout](photos/Pasted%20image%2020260917133200.png)

Installation was a success.

![Virtual system layout](photos/Pasted%20image%2020260917161834.png)

Went to the notification area in the *Server Manager* to promote the server to a domain controller.

![Virtual system layout](photos/Pasted%20image%2020260917162012.png)

Went through the process of promoting the server to a domain controller with the domain name *homelab.local*.

![Virtual system layout](photos/Pasted%20image%2020260917163144.png)

After the setup, I didn't get an results that the installation was successful. I went to confirm in the Local Server.

</details>

## Creating Users and Computers
### Quick Overview
I created the user "John Smith" and also the computer "hl-1". I didn't want to have complex passwords for this home lab, so I ended up disabling it in the group policy for the entire domain.

<details>
<summary>Click to expand too see my process💻</summary>

![Virtual system layout](photos/Pasted%20image%2020260917163421.png)

![Virtual system layout](photos/Pasted%20image%2020261006151538.png)

![Virtual system layout](photos/Pasted%20image%2020261006151636.png)

![Virtual system layout](photos/Pasted%20image%2020261006151731.png)

For this demo, I decided that I didn't want to use the default password length.

![Virtual system layout](photos/Pasted%20image%2020261006151821.png)

![Virtual system layout](photos/Pasted%20image%2020261006152041.png)

![Virtual system layout](photos/Pasted%20image%2020261006152145.png)

![Virtual system layout](photos/Pasted%20image%2020261006153103.png)

Finished the process of not have a complex password just for this homelab, but I know in the real world it is nessesary. Restarted the server, but I forgot that I could run the *gpupdate /force* in the command prompt. 

![Virtual system layout](photos/Pasted%20image%2020261006154055.png)

![Virtual system layout](photos/Pasted%20image%2020261006154148.png)

![Virtual system layout](photos/Pasted%20image%2020261006154200.png)

</details>


## Connecting to the Domain Controller
Im on my Linux Mint machine running VirtualBox with a modified version of Windows 11 to work on a system with tpm 1.1. I tired to connect the virtual machine to my domain controller but ending up failing. Looks like a dns issue. 

<details>
<summary>Click to expand too see my process💻</summary>

![Virtual system layout](photos/Screenshot%20from%202026-10-07%2013-39-55%201.png)
![Virtual system layout](photos/2026-10-07_15-38.png)
![Virtual system layout](photos/2026-10-07_15-39.png)

![Virtual system layout](photos/2026-10-07_15-40.png)

I should have installed the DHCP Server and configured it first before trying to connect my client virtual machine to the domain controller. 

</details>

## Configuring virtual network adapters <img src="https://windowsicons.alexmeub.com/icons/win98/png/inetcpl_4652.png" width="25">


<img src="photos/network_adapter_vmware.png" width="500">

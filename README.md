# 01-My-Plan

<h2>Intro</h2>
Hello, my name is Joe. I have been working towards getting into IT for a while now and I want to showcase everything that I have learned on this journey. In order to do that, I have chosen to build a 
very ambitious lab of a mock virtual network for a small company to show my understanding of IT infrastructure and trouble shooting. I will document my process of doing that here.
<br /> 

<h2>Virtual Network Layout</h2>

<img width="1129" height="546" alt="Vnet set up" src="https://github.com/user-attachments/assets/6eb032f3-bee7-436c-8d9f-86c6f7aa775b" />

<h2>Scenario</h2>

For this Lab, I have made up a small car dealership with 5 salesmen and 1 IT admin. 

The salesmen need computers to do their work and the IT admin needs tools to properly maintain their IT infrastructure. 

<h2>Requirements</h2>  

I will use Microsoft Azure to make virtual network for this company with the Virtual Machines that they need. 

Here is what will go on the virtual network: 

- 2 Computers for the salesmen to share between them with their own user accounts 
- 1 Domain Controller with Active Directory for the IT admin to manage the IT infrastructure 
- 1 IT workstation for the IT admin to work from with RSAT to manage Active Directory
- 1 Jump host for the admin to access the network
- 1 osTicket server for salemen to make tickets and for the IT admin to work on them
- 1 Firewall to control outbound traffic

<h2>Subnetting</h2>  

For better management and security, I will break the Vnet up into subnets. I will also make all the Virtual Machines on the Vnet have Private IP's except for the firewall and jump host. 

Private IP range: 10.0.0.0/16 

The Different Subnets:  

- Firewall-Subnet: 1.0.10.0/26
- Server-Subnet: 1.0.1.0/24
- Jumpbox-Subnet: 1.0.2.0/24
- Admin-Subnet: 1.0.3.0/24
- Client-Subnet: 1.0.4.0/24

<h2>Security</h2>  

To make the network more secure, I will add a firewall that will block all inbound traffic from the outside internet while controlling any outbound traffic. I will also add NSG (Network Security Groups) to each subnet, 
along with an addtional NSG on the NIC's of the Domain Controller and osTciket Server for extra internal security.




  
  






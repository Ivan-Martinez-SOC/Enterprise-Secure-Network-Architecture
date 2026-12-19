# Enterprise Secure Network Architecture

In this project, I will briefly showcase my secure network architecture plan for an enterprise to build its network foundation from and highlight key logical controls I recommend any secure network plan to have in place.

## Table of Contents
[Initial Overview](#initial-overview) <br>
[VLANs](#vlans) <br>
[NAC](#nac) <br>
[Firewalls](#firewalls) <br>
[IPS and IDS](#ips-and-ids) <br>
[VPN](#vpn) <br>
[Backups and Redundancy](#backups-and-redundancy) <br>
[Resources](#resources) <br>

## Initial Overview

A Secure Network design plan is important for the foundation of any network being built. Building something without laying out all the needs and requirements will lead to financial loss, legal issues, and slowdown in business operations. To prevent this, it is important to understand the organizations operations and what needs to stay protected.

In the following diagram, I demonstrate all the logical controls needed for the foundation of a secure network architecture. In this document, I will explain why they are important. Every organization has different financial spending, different assets to protect and different methods of operations. Therefore not all logical controls will be applicable such as VPNs. However, I highly recommended to have a sort of implementation that fits more in the needs of your organization.

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/82545e3c-5402-4e5a-8229-bf07a0d080a9" />
<p><i>Enterprise Secure Network Architecture Plan Diagram</i></p>

## VLANs
<p align="justify">
Virtual Local Area Network (VLAN) is a technology used to segment the network
logically. This technology is configured on all the network switches of the organization and it allows the 
organization to separate its departments and resources into
separate segmented networks where they cannot access other segmented networks unless they are
configured to. Using this technology, the organization can separate the departments into separate
VLANs. For example, VLAN 2 is for the accounting department and VLAN 3 is for the sales department.
Having these departments be separated into different VLANs prevents communication from
happening in the sales department to the accounting department. This helps with Confidentiality
where all communications in the sales VLAN only can access resources available for salespeople
and the accounting VLAN only can only access to resources available for accounting people.
</p>

<img width="446" height="212" alt="image" src="https://github.com/user-attachments/assets/79422832-153d-4463-844d-fe406a65f513" />




## NAC
<p align="justify">
A device the organization should use to ensure authentication into the network from within
the internal network is to use a network access control (NAC) device. For the organization, there
should be a documented list of all devices that are going to be connected to the internal network
and the list will have all the MAC addresses for the devices. The organization will put this MAC
address list onto the NAC device and when a device connects to the internal network, it will
have be checked with the NAC device and confirm that the device is allowed to connect to the
network. If the device is an unknown device, the device will be connected to an isolated network
where it can have a connection to the internet but not to any of the internal devices.
</p>

## Firewalls

<p align="justify">
A firewall is a device that lets you filter traffic coming into the organization network and
leaving the organization network. This device is your front line defense from the internet that is a
untrusted network where malicious adversaries can easily enter and attack the internal network. The
organization should set up the firewalls to filter out all traffic by default and deny it by exception.
By doing this configuration, it allows the organization to manage what traffic can come in and out
of the network easier. 
</p>



<p align="justify">Now the placement of the firewalls is important to consider for the organizations. 
One of the firewalls is placed on the edge facing the internet and one will be placed at the
end of the Demilitarized Zone (DMZ) where the edge of the internal network is. If one layer of firewall gets compromised, we
still have the other layer of firewalls in place for organizations’ functions. This placement is most effective
to reduce the attack surface for the organizations network from outside threats. It is important that
a firewall is in place for any connectivity to the internet. If all firewalls are down, all connectivity
to the internet should be shutdown until a firewall is up and running. Continuing operations without
a firewall will put the internal network at risk to all external networks on the internet.
</p>


<p align="justify">
The Demilitarized Zone (DMZ) is a network segment that is at the edge of an organization’s
network and facing the internet. The DMZ would be in between your public facing firewall and your internal firewall. The reason we use the DMZ is to create a buffer between the internet and the organizations internal network. This zone allows the organization to have two layers of defense between the internet and the internal network and allows the organization to have public devices accessible in this segment of the network. For example, if the organization has a public web server that needs to send and receive traffic from
and to the internet, placing it in the internal network puts the organization at risk. To mitigate this, the organization should put their public web server in the DMZ that way it allows the public to access the organizations website but not allowing that traffic into the internal network.
</p>
<img width="540" height="246" alt="image" src="https://github.com/user-attachments/assets/67571033-b36c-4dde-be52-fafe5afade95" />

## IPS and IDS


<p align="justify">
An Intrusion Prevention System (IPS) is a security device that actively monitors the
network for malicious traffic and stops that traffic. This device will be placed at the edge of the
internal network but before the firewall so that it can monitor all network traffic that is entering
and leaving the organization. An IPS is recommended as an additional layer of security for the
organization to make sure no malicious activity is happening in the organization’s network
communications
</p>

<p align="justify">
An Intrusion Detection System (IDS) is a security device that scans network traffic for
any malicious activity and alerts the organization. An IDS is similar to an IPS where they both
look at the organizations’ network traffic for malicious activity, but an IDS is not actively
monitoring the network traffic and is instead more involved into looking at the details of the
traffic that the network is and notifying the organization. For this plan, I recommend the
organization to have both devices in place where the IPS is actively in place to stop any attacks
from potentially happening an IDS allows a more in depth analysis of the traffic and notifies the
organization of potential threats.</p>

## VPN
<p align="justify">
A Virtual Private Network (VPN) is a technology that allows devices to access the internal
network from a remote location while keeping the integrity and confidentiality of the data in transit.
This technology is useful when employees need to work remotely
from home or are on travel and need to access internal resources. Not only does this allow
employees to access the internal resources remotely, but it also allows employees to do it using a
secure connection using VPN technology called IPsec.
</p>
<p align="justify">
IPsec is a VPN technology where remote employees are going to need to have the VPN
installed on their devices to access company resources. This plan revolves around having
employees be issued company devices where we can ensure that the device employees will be
using for accessing the organization’s network remotely is acceptable to the company standards
for a device to be accessing the organization’s internal network and services. When they need to
connect to the organization network, the software will scan the employee’s device and check for
updates, malware, and block other network connections so that it can ensure that the device is not
compromised and we can ensure that the user is connecting to the internal network without conflict.
This plan also includes a policy which only allows company issued devices to connect to the VPN.
This prevents employees from using personal devices to connect to the network and potentially
spready malware into internal networks. IPsec does not support NAT by default however, so we
will need to make sure we configure the VPN server to be compatible with our NAT configuration
in the network. Implementing IPsec and VPN technology into this plan will help prevent
confidential information from being accessed, modified and leaked from external attackers which
will cause operational risk, financial risk and legal risk for the organization
</p>

## Backups and Redundancy
<p align="justify">
Backups are important for an organization to recover operations. It is important to have
two onsite backups and one offsite backup. The offsite backup will need to be outside of the
organization’s location and in another facility in another state. It is also important to test these
backups frequently in a test environment similar to the organizations. Having these backups are
important for the organization’s recovery and availability for incase a natural disaster happens or
a malicious attack compromises the internal network.
</p>

<p align="justify">
Redundancy is a strategy used to make sure availability is always in place for the
organization so that the organization can avoid having a single point of failure in its network
design. It is important that the organization has standby routers, switches, firewalls, and other
technologies in place so that operations can continue even if one of these devices goes offline. If
we only had one of each device in place, the moment one starts having issues or breaks, the entire
network would be compromised from availability. As shown in Figure 1, the network diagram
demonstrates the organizations network and all the green devices are redundant devices ready to
take over if any of the devices go offline. Redundancy is important to meet organizations’ goals
for availability.
</p>

## Resources
<p>Stewart, J. M., & Kinsey, D. (2021). Network security, firewalls, and VPNS.</p>




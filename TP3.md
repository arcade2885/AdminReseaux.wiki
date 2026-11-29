# TP3 - Active Directory Lab Report

Authors: Baptiste and Rayan  
Group: 13

## VM subnets

Based on the network setup documented in TP1 and [TP2](TP2.md), use the VLAN-aware VM bridge for the lab VMs. Place the Domain Controller and Windows client on separate VLANs and subnets:

| Purpose | VLAN tag | Subnet | pfSense gateway |
| --- | ---: | --- | --- |
| Domain Controller | 130 | `10.13.0.0/24` | `10.13.0.254` |
| Windows client | 131 | `10.13.1.0/24` | `10.13.1.254` |

TP1 documents VLAN 130 and connectivity to `10.13.0.254`. VLAN 131 and `10.13.1.0/24` are proposed additions for the second subnet; they are not specified in TP1 or TP2.

## Configuration steps

1. In pfSense, configure VLANs 130 and 131 on the interface connected to `VmNET`. Assign the gateway addresses shown above and enable routing between the VLANs.
2. Configure DHCP for the client subnet as described in the DHCP section below.
3. In Proxmox, connect both VMs to the VLAN-aware `VmNET` bridge. Set VLAN tag `130` on the Domain Controller VM and `131` on the client VM. Keep the bridge name consistent across cluster nodes; it is case-sensitive.
4. Give the Domain Controller a static address, for example `10.13.0.10/24`, with gateway `10.13.0.254`.
5. Give the client an address in `10.13.1.0/24`, either by DHCP or with a static address. Its gateway is `10.13.1.254`.
6. Set the client's DNS server to the Domain Controller's IP address (`10.13.0.10`) so it can locate and join the domain. Do not use a public DNS server as the client's DNS.
7. Ensure pfSense firewall rules allow the client subnet to reach the Domain Controller for required Active Directory services.

Keep these VM subnets separate from the hypervisor management, migration, and SAN networks described in TP2.

## Implemented network configuration

- On pfSense, VLANs 130 and 131 were created on `vtnet2 (OPT1)`.
- VLAN 130 is described as `networkVM` and assigned to `OPT2`.
- VLAN 131 is described as `vlan subnet` and assigned to `OPT3` (`CLIENTNET`).
- The Proxmox Domain Controller network device is VirtIO, attached to bridge `VmNet`, with VLAN tag 130.
- The bridge spelling shown in Proxmox (`VmNet`) differs from TP2 (`VmNET`). Confirm the exact bridge name on each node and standardize it before moving VMs between nodes.
- pfSense DHCP Relay is configured to forward requests from `CLIENTNET` to the Windows DHCP server at `10.13.0.10`. pfSense DHCP must be disabled on all interfaces while DHCP Relay is in use.

![pfSense VLAN interfaces](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/Screenshot%202026-11-22%20155513.png)
![pfSense interface assignments](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image3.png)

## Domain Controller configuration

The Windows Server network adapter was configured manually with:

| Setting | Value |
| --- | --- |
| IPv4 address | `10.13.0.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.13.0.254` |
| DNS server | `10.13.0.10` |

![Windows Server static network configuration](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image5.png)

The Active Directory Domain Services promotion wizard was configured to create the new forest `group13.lab`. The DNS delegation warning was expected because no parent DNS zone exists for this standalone lab forest, and the prerequisite checks passed.

Required server roles for the lab are **Active Directory Domain Services**, **DNS Server**, **DHCP Server**, and **File Server**. The client later joined the `group13.lab` domain.

The VirtIO guest driver installer was running during setup; complete the installation and restart the VM if prompted.

![VirtIO driver installation in progress](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image.png)

## Active Directory objects

The `students` group is a Global Security group in the `Groups` OU. Its pre-Windows 2000 name is `students`, and its distinguished name is `CN=students,OU=Groups,DC=group13,DC=lab`.

The client successfully joined `group13.lab`. Its computer object is named `CLIENT01`, with DNS name `Client01.group13.lab`.

![Successful domain join](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image9.png)
![CLIENT01 computer object properties](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image10.png)

The Group Policy Management view shows custom OUs named `Groups`, `user`, and `Computer`. The lab specifies `Groups`, `users`, and `Computers`; rename the singular OUs if exact names are required, and ensure the client object is placed in the custom Computers OU rather than the built-in container.

![Domain and OU tree in Group Policy Management](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image11.png)

## DHCP configuration

The lab requires the Windows DHCP Server role. To serve clients on VLAN 131 from the Domain Controller on VLAN 130:

1. On Windows Server, create and activate a scope for `10.13.1.0/24`, for example `10.13.1.100` through `10.13.1.200`, with subnet mask `255.255.255.0`.
2. Set the scope options to router `10.13.1.254`, DNS server `10.13.0.10`, and DNS domain `group13.lab`.
3. Disable the pfSense DHCP server on **all interfaces**, including `OPT2`. pfSense does not allow DHCP Relay to run while its DHCP server is enabled on any interface. The Domain Controller uses a static address, so it does not need DHCP on VLAN 130.
4. DHCP Relay is configured on pfSense with `CLIENTNET` as the downstream interface and `10.13.0.10` as the upstream DHCP server.
5. On the Windows client, select automatic IPv4 and DNS assignment, then renew its lease. Confirm it receives an address in the scope, gateway `10.13.1.254`, and DNS `10.13.0.10`.

The client received `10.13.1.100/24` with gateway `10.13.1.254`. A ping to the Domain Controller at `10.13.0.10` succeeded with no packet loss. Verify the DNS server address with `ipconfig /all`; it is not visible in the captured output.

![Client DHCP lease and connectivity test](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image7.png)

## Firewall and remaining verification

A pass rule was visible on `CLIENTNET`; the screenshot showed protocol `IPv4 TCP`, with any source and destination. Confirm the rules also permit the UDP and other traffic needed for Active Directory and RDP.

![CLIENTNET firewall rule](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image4.png)

An earlier screenshot labels VM 103 as `WIN-SERV` in Proxmox, while the guest's Server Manager identifies it as `Client01` in `WORKGROUP`, with a DHCP-assigned address and Remote Desktop disabled. The later domain-join confirmation shows that the client joined `group13.lab`; recheck RDP after the GPO is applied.

![Windows guest local server status](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image8.png)

## Group Policy setup

The **Domain Password Policy** GPO has **Password must meet complexity requirements** enabled. Other password policy settings shown in the editor are not configured.

![Password complexity policy](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image12.png)

The Windows Time policy editor shows **Configure Windows NTP Client** and **Enable Windows NTP Client** enabled. The screenshot does not show the configured NTP server or client type; verify those values and the GPO's link to the Domain Controllers OU.

![Windows NTP client policy settings](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image13.png)

The **Students RDP Access** GPO has **Allow users to connect remotely by using Remote Desktop Services** enabled.

![Remote Desktop policy setting](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image14.png)

Its Local Users and Groups preference uses the **Update** action for the local **Remote Desktop Users** group, with `GROUP13\students` added as a member. This adds the domain group without replacing other local group members.

![Remote Desktop Users group preference](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp3/image15.png)

Verify that **Students RDP Access** is linked to the custom `Computers` OU, that the inbound Remote Desktop firewall rules are enabled, and that the client applies the policy. Confirm that the domain user is a member of `students` before testing RDP.

Remaining checks:

1. Verify the client's DNS server is `10.13.0.10` and move its computer object into the custom `Computers` OU.
2. Confirm the domain user is a member of `students` and test a domain sign-in.
3. Verify the NTP server/type values and the GPO links, then run `gpupdate /force` and `gpresult /r` on the client.
4. Confirm the Remote Desktop firewall rule is enabled and test an RDP sign-in with a `students` group member.
# TP3 - Active Directory Lab Report

## VM subnets

Based on the network setup documented in [TP1](AdminReseaux.wiki/TP1.md) and [TP2](AdminReseaux.wiki/TP2.md), use the VLAN-aware VM bridge for the lab VMs. Place the Domain Controller and Windows client on separate VLANs and subnets:

| Purpose | VLAN tag | Subnet | pfSense gateway |
| --- | ---: | --- | --- |
| Domain Controller | 130 | `10.13.0.0/24` | `10.13.0.254` |
| Windows client | 131 | `10.13.1.0/24` | `10.13.1.254` |

TP1 documents VLAN 130 and connectivity to `10.13.0.254`. VLAN 131 and `10.13.1.0/24` are proposed additions for the second subnet; they are not specified in TP1 or TP2.

## Configuration steps

1. In pfSense, configure VLANs 130 and 131 on the interface connected to `VmNET`. Assign the gateway addresses shown above and enable routing between the VLANs.
2. Configure DHCP scopes on each subnet if DHCP is being used.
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

## Domain Controller configuration

The Windows Server network adapter was configured manually with:

| Setting | Value |
| --- | --- |
| IPv4 address | `10.13.0.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.13.0.254` |
| DNS server | `10.13.0.10` |

The Active Directory Domain Services promotion wizard was configured to create the new forest `group13.lab`. The DNS delegation warning was expected because no parent DNS zone exists for this standalone lab forest, and the prerequisite checks passed.

Required server roles for the lab are **Active Directory Domain Services**, **DNS Server**, **DHCP Server**, and **File Server**. After promotion and restart, verify DNS and AD DS before joining the client.

## Firewall and remaining verification

A pass rule was visible on `CLIENTNET`; the screenshot showed protocol `IPv4 TCP`. Active Directory also needs UDP traffic, so ensure the client VLAN's firewall rules permit the required AD traffic to the Domain Controller. For a temporary lab rule, allow IPv4 traffic from `CLIENTNET net` to the Domain Controller; restrict it further as appropriate after testing.

Remaining checks:

1. Assign the Windows client to bridge `VmNet` with VLAN tag 131 and configure its gateway as `10.13.1.254`.
2. Set the client's DNS server to `10.13.0.10`.
3. Configure DHCP for `10.13.1.0/24`. If Windows DHCP on the Domain Controller serves this subnet, configure DHCP relay on pfSense.
4. Verify the client can reach the Domain Controller, resolve `group13.lab`, and join the domain.
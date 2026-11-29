Welcome to the AdminReseaux wiki!


Get-NetFirewallRule -DisplayName 'Active Directory Domain Controller (RPC)' |
  Get-NetFirewallAddressFilter | Format-List

Get-NetFirewallRule -DisplayName 'Active Directory Domain Controller (RPC)' |
  Get-NetFirewallPortFilter | Format-List
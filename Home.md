Welcome to the AdminReseaux wiki!


Get-NetFirewallRule -PolicyStore ActiveStore -Direction Inbound |
  Where-Object { $_.DisplayName -match 'Active Directory|RPC' } |
  Format-Table DisplayName,Enabled,Profile,Action -AutoSize
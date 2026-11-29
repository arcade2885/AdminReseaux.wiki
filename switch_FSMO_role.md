# Procedure: Transfer FSMO Roles Between Domain Controllers

Authors: Baptiste and Rayan  
Group: 13

## Purpose and scope

Use this procedure for a planned transfer of one or more Flexible Single Master Operations (FSMO) roles from a current role holder to another domain controller. A transfer is performed while the current role holder is online and healthy. It is not the same as seizing a role after a permanent server failure.

The five roles are:

| Role | Scope |
| --- | --- |
| Schema Master | Forest-wide |
| Domain Naming Master | Forest-wide |
| PDC Emulator | One per domain |
| RID Master | One per domain |
| Infrastructure Master | One per domain |

## Prerequisites

1. Approve the change and identify the role or roles to move, the current owner, and the target DC.
2. Confirm the target is a healthy, writable domain controller in the appropriate forest/domain. Do not select a read-only domain controller.
3. Confirm both the current owner and target are online, have working DNS and network connectivity, and have healthy Active Directory replication.
4. Confirm the operator has the required rights:
   - Domain Admin rights in the affected domain for the domain-wide roles.
   - Enterprise Admin rights for the Domain Naming Master.
   - Schema Admin rights for the Schema Master.
5. Record the current FSMO owners and ensure a current, tested system-state backup is available.

Do not begin a planned transfer while the current role owner is offline. Restore it first and verify replication.

## Identify the current role owners

Run these commands from an elevated PowerShell session with the Active Directory module, or use `netdom`:

```powershell
Import-Module ActiveDirectory
netdom query fsmo
```

The AD PowerShell module can also show the role owners by scope:

```powershell
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
```

Save the output in the change record.

## Planned transfer with PowerShell

1. Confirm the target DC's fully qualified domain name and verify replication:

   ```powershell
   repadmin /replsummary
   ```

   Resolve any replication failures before proceeding.

2. Transfer the selected role or roles. Replace the example target and role names with the approved values:

   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity "DC02.example.com" -OperationMasterRole PDCEmulator,RIDMaster
   ```

   Supported role names are `SchemaMaster`, `DomainNamingMaster`, `PDCEmulator`, `RIDMaster`, and `InfrastructureMaster`. Confirm the prompts for the requested transfer.

3. Verify ownership:

   ```powershell
   netdom query fsmo
   ```

   Confirm that only the requested roles moved to the target DC and that the other roles remain with their expected owners.

4. Verify replication again:

   ```powershell
   repadmin /replsummary
   repadmin /showrepl
   ```

   Confirm there are no new failures. For a PDC Emulator transfer, also verify that the domain time service follows the organization's approved time source.

5. Update the change record with the date/time, operator, old and new role owners, command output, replication result, and any follow-up actions. Monitor AD DS, DNS, authentication, and dependent services.

### Example for this lab

With both lab DCs online and replication healthy, the PDC Emulator and RID Master can be transferred from `WIN-5CKAJEQ1LPH.group13.lab` to `WIN-6IR3E5FU30T.group13.lab`:

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "WIN-6IR3E5FU30T.group13.lab" -OperationMasterRole PDCEmulator,RIDMaster
```

Verify that `netdom query fsmo` lists the new DC for those two roles. The Schema Master, Domain Naming Master, and Infrastructure Master should remain on the original DC unless they are separately selected.

## Transfer using Active Directory consoles

The AD PowerShell method above supports all five roles. If organizational procedure requires the graphical consoles, connect each snap-in to the intended target DC first, then use the Operations Master interface for the role:

- **PDC Emulator, RID Master, Infrastructure Master:** In Active Directory Users and Computers, right-click the domain and choose **Operations Masters**. Use the corresponding tab and select **Change**.
- **Domain Naming Master:** In Active Directory Domains and Trusts, right-click the console root and choose **Operations Master**, then select **Change**.
- **Schema Master:** In the Active Directory Schema snap-in, right-click **Active Directory Schema** and choose **Operations Master**, then select **Change**.

Verify the result afterward with `netdom query fsmo` and `repadmin /replsummary`.

## Emergency seizure

Seize a role only when the current role holder has permanently failed and cannot be restored as a functioning DC. First determine whether the server can be recovered; a normal transfer is preferred whenever both DCs are available.

Seizure is not automatic failover. If a role is seized, do not bring the former role holder back online with its old AD database. Rebuild or properly demote it, perform any required metadata cleanup, and verify replication before returning it to service. Follow the organization's disaster-recovery procedure and Microsoft guidance for the specific failure.

## Change record

| Item | Record |
| --- | --- |
| Change/request reference | |
| Date and operator | |
| Forest/domain | |
| Roles transferred | |
| Previous role owner(s) | |
| New role owner(s) | |
| `netdom query fsmo` result | |
| Replication verification | |
| Follow-up/rollback notes | |
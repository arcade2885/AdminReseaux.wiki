# TP4 - Active Directory FSMO

Authors: Baptiste and Rayan  
Group: 13

## Objective

This lab investigates the five Flexible Single Master Operations (FSMO) roles in the `group13.lab` forest. The exercises require a second domain controller so the domain can still be managed while one server is offline. The lab also requires two domains in the forest for the cross-domain object-move exercise.

The report will record the setup, the operation attempted while each role holder is unavailable, the observed result, and the explanation. Results below are marked pending until they have been tested.

## Second domain controller

The new server is being configured as an additional domain controller for the existing `group13.lab` domain, not as a new forest. The promotion wizard selections shown in the screenshots are:

| Setting | Selected value |
| --- | --- |
| IPv4 address | `10.13.0.11` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.13.0.254` |
| Deployment operation | Add a domain controller to `group13.lab` |
| Read-only domain controller | No |
| Global Catalog | Yes |
| DNS Server | Yes |

![Second server IPv4 settings](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp4/image1.png)
![Additional domain controller promotion selections](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp4/image2.png)
![DNS and database configuration summary](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp4/image3.png)

The promotion completed. Active Directory lists both domain controllers:

| Hostname | IPv4 address | Global Catalog |
| --- | --- | --- |
| `WIN-5CKAJEQ1LPH.group13.lab` | `10.13.0.10` | Yes |
| `WIN-6IR3E5FU30T.group13.lab` | `10.13.0.11` | Yes |

An earlier `repadmin /replsummary` showed a failed replication attempt (1/5, 20%) and error `1908`: “Could not find the domain controller for this domain.” An earlier detailed `repadmin /showrepl` also showed a failure for the second DC's inbound **Schema** partition replication.

A subsequent `repadmin /replsummary` run at 15:56:54 on 2026-11-29 showed **0 failures out of 5** for both domain controllers in both the source and destination summaries. The largest reported delta was about 1 minute. This later result confirms replication was healthy at the time of that check.

The first `ipconfig /all` screenshots showed DNS client addresses that pointed only to each server itself:

| Domain controller | DNS servers shown |
| --- | --- |
| `10.13.0.10` | `::1`, `127.0.0.1` |
| `10.13.0.11` | `10.13.0.11`, `127.0.0.1` |

Later `ipconfig /all` screenshots show both DCs listing `10.13.0.10` and `10.13.0.11` as DNS servers. The DNS client configuration now includes the peer DC as well as the local DC. This does not yet verify that the AD DNS zones and DC-locator records resolve correctly. The earlier `repadmin /showrepl` screenshots showed substantially different attempt times; compare the server clocks and time zones if this discrepancy persists.

On 2026-11-29, `dcdiag` DNS tests on both DC01 (`WIN-5CKAJEQ1LPH`) and DC2 (`WIN-6IR3E5FU30T`) reported **PASS** for the listed DNS tests. DC2's output also stated that name resolution is functional and the forest-root `_ldap._tcp` SRV record is registered. Separate `nslookup` queries to both DNS servers (`10.13.0.10` and `10.13.0.11`) returned SRV records for both DCs on port 389, with their expected hostnames and IP addresses. The `Server: Unknown` label in `nslookup` did not prevent successful answers; it indicates the DNS server's name was not displayed. `LocatorCheck` and `Intersite` were omitted by the user request.

The `nltest /dsgetdc:group13.lab /force` command succeeded on both servers, returning DC2 (`10.13.0.11`) when run on DC2 and DC01 (`10.13.0.10`) when run on DC01. The user confirmed the servers were accidentally configured with different time zones, explaining the earlier difference in displayed local times. Subsequent UTC readings were `16:43:58` and `16:44:30`, only 32 seconds apart, so no significant UTC clock skew was evident in those samples. However, earlier W32Time status still needs rechecking: DC2 reported Leap Indicator 3 (not synchronized) and source DC01, while DC01 reported Leap Indicator 0 but source `Local CMOS Clock`.

Verification status:

1. Both domain controllers appear in Active Directory Users and Computers and in `Get-ADDomainController -Filter *`; both report `IsGlobalCatalog = True`. **Confirmed.**
2. Replication health. **Latest check healthy:** the supplied `repadmin /showrepl` output from DC2 showed all five inbound naming contexts succeeding, and the latest `repadmin /replsummary` showed 0/5 failures for both DCs. Earlier failures in Configuration and Schema are documented below; continue monitoring to confirm the recovery persists.
3. DNS client settings on both DCs list `10.13.0.10` and `10.13.0.11`. **Confirmed.** The listed `dcdiag` DNS tests on both DCs passed, SRV lookups against both DNS servers returned both DCs with expected addresses, and `nltest /dsgetdc` succeeded on each DC. `LocatorCheck` and `Intersite` were omitted. UTC readings were within 32 seconds, but the earlier W32Time status should be rechecked.
4. FSMO owners before the planned transfer were confirmed with `netdom query fsmo`: all five roles were on `WIN-5CKAJEQ1LPH.group13.lab` (`10.13.0.10`). After the transfer, PDC Emulator and RID Master are on `WIN-6IR3E5FU30T.group13.lab`; the other three roles remain on DC01.

| FSMO role | Owner before transfer |
| --- | --- |
| Schema Master | `WIN-5CKAJEQ1LPH.group13.lab` |
| Domain Naming Master | `WIN-5CKAJEQ1LPH.group13.lab` |
| PDC Emulator | `WIN-5CKAJEQ1LPH.group13.lab` |
| RID Master | `WIN-5CKAJEQ1LPH.group13.lab` |
| Infrastructure Master | `WIN-5CKAJEQ1LPH.group13.lab` |

The second domain controller's hostname and address are recorded above. Re-run `repadmin /replsummary` if failures return, and record the current FSMO owners before starting the outage exercises.

## FSMO outage exercises

All five FSMO roles are currently on the first domain controller. Shutting down `WIN-5CKAJEQ1LPH` as-is will make all five roles unavailable at once, not just the role named in an exercise. To isolate one role's impact, transfer only that role to `WIN-6IR3E5FU30T`, shut down the second DC for the test, then bring it back and transfer the role back before testing another role. If following the lab literally without redistributing roles, document that all five role holders were offline during each test.

Before each exercise, confirm the second domain controller is healthy and replication succeeds. Perform the operation against the remaining domain controller, and restore the offline server before moving to the next exercise.

| FSMO role | Exercise | Observation |
| --- | --- | --- |
| Schema Master | With the role holder offline, try adding a schema attribute in ADSI Edit. | DC01 remains listed as the role owner while offline; ADSI Edit result pending. |
| Domain Naming Master | With the role holder offline, try adding a domain to the forest in Active Directory Domains and Trusts. | The tool reported that the PDC Emulator could not be contacted while DC01 was offline. This does not isolate a Domain Naming Master failure because the PDC Emulator was also on DC01. |
| RID Master | With the role holder offline, try creating ten users in Active Directory Users and Computers. | Ten test users were created on DC2 without an error while DC01 was offline. |
| PDC Emulator | With the role holder offline, change a user's password and test the change. | DC2 confirmed the password reset for `test4 User4`; a subsequent sign-in attempt reported that the domain was unavailable. |
| Infrastructure Master | With the role holder offline, move an object between the two forest domains and inspect its references in ADSI Edit. | Skipped; no cross-domain move or ADSI Edit observation was performed. |

### Schema Master

**What was observed?** DC01 (`WIN-5CKAJEQ1LPH.group13.lab`, `10.13.0.10`) was shut down. Running `netdom query fsmo` from DC2 still listed DC01 as the Schema Master. FSMO ownership does not automatically transfer when its owner goes offline. The result of attempting the schema edit in ADSI Edit has not yet been recorded; add the exact message after performing that step.

**Why can't schema changes be made?** The Schema Master is the single writable authority for forest schema updates. DC2 can use its replicated copy of the schema, but it cannot commit schema changes while the Schema Master is unavailable. The role must be available or deliberately transferred to a functioning DC before a schema update can be written.

**Steps and results observed:**

1. Checked the role owners with `netdom query fsmo`; all five roles were assigned to DC01.
2. Shut down DC01, leaving DC2 available.
3. Checked `netdom query fsmo` on DC2; it still listed DC01 as Schema Master, confirming there was no automatic transfer.
4. Attempted schema attribute creation in ADSI Edit: **result not yet provided**. Record the exact error or behavior here.

Because all five FSMO roles were assigned to DC01, shutting it down made all five roles unavailable during this test; the outage did not isolate the Schema Master role.

### Domain Naming Master

**What was observed?** With DC01 offline, the Active Directory Domains and Trusts tool displayed: “You cannot modify domain or trust information because a Primary Domain Controller (PDC) emulator cannot be contacted.” The attempted domain operation was blocked at this step.

**Why did the new-domain operation fail?** The observed message identifies the unavailable PDC Emulator as the immediate blocker. The Domain Naming Master is also required to add a domain to the forest, but this attempt does not isolate that role: both the PDC Emulator and Domain Naming Master were assigned to the offline DC01. Therefore, the screenshot does not prove that the Domain Naming Master alone caused the failure.

**Steps and results observed:**

1. Checked the FSMO owners with `netdom query fsmo`; all five roles were assigned to DC01.
2. Shut down DC01, leaving DC2 available.
3. Opened Active Directory Domains and Trusts and attempted to modify domain/forest information.
4. The tool reported that the PDC Emulator could not be contacted. No new domain was created.

To isolate the Domain Naming Master, bring both DCs online and confirm replication, transfer only the Domain Naming Master to DC2, then shut down DC2. DC1 will retain the PDC Emulator role; retry the domain-creation operation and record the exact result. Restore DC2 after the test.

### RID Master

**What was observed?** Ten test user accounts were created successfully in Active Directory Users and Computers on DC2 while DC01 was offline. The screenshot shows the accounts in the selected OU and no creation error.

**Why might new users fail?** The RID Master allocates blocks of relative IDs (RIDs) to domain controllers. A DC can continue assigning RIDs from its local pool while the RID Master is unavailable. If that pool is exhausted, the DC cannot obtain another block until the RID Master is available, so creating new security principals may then fail.

**Steps and results observed:**

1. Checked the role owners with `netdom query fsmo`; the RID Master was assigned to DC01.
2. Shut down DC01, leaving DC2 available.
3. Opened Active Directory Users and Computers on DC2 and created ten test users.
4. All ten accounts appeared in the OU without an error. This indicates DC2 still had RIDs in its local pool; it does not mean the RID Master role automatically moved to DC2.
5. Restore DC01 and verify replication before continuing with another outage test.

Because all five FSMO roles were assigned to DC01, they were all unavailable during this test, even though user creation succeeded.

### PDC Emulator

**What was observed?** In Active Directory Users and Computers on DC2, a password reset for `test4 User4` completed and the console confirmed that the password had been changed. A subsequent sign-in attempt displayed: “We can't sign you in with this credential because your domain isn't available.” This message indicates that the client could not contact the domain; it does not by itself prove that the new password was rejected.

**Why might password changes or sign-ins fail?** A writable DC can accept a password reset even when the PDC Emulator is offline. The PDC Emulator normally receives prompt password-change notifications and helps other DCs validate recent password changes. If a client cannot contact a DC, or if another DC has not yet received the change, a sign-in may fail or temporarily accept only the previous password. The observed message specifically points to domain connectivity/DC discovery, so verify the client's network and DNS before attributing it to password replication.

**Steps and results observed:**

1. Checked the FSMO owners with `netdom query fsmo`; the PDC Emulator was assigned to DC01.
2. Shut down DC01, leaving DC2 available.
3. Reset the password for `test4 User4` in Active Directory Users and Computers on DC2. The console confirmed the password was changed.
4. Attempted a domain sign-in. Windows reported that the domain was unavailable.
5. Record a successful sign-in test after restoring DC01 and confirming domain connectivity and replication.

All five FSMO roles were assigned to DC01, so they were all unavailable during this test; the result does not isolate the PDC Emulator role.

### Infrastructure Master (skipped)

**What would be observed?** This exercise was skipped, so no object was moved and no cross-domain reference was inspected. In a completed test, a reference to an object in another domain might remain stale while the Infrastructure Master is unavailable; the actual result depends on the domain and Global Catalog configuration.

**Why might references not update correctly?** The Infrastructure Master maintains references (phantom objects) to objects in other domains and updates them when those objects are renamed, moved, or deleted. If the role holder is unavailable, those references may not be refreshed until the role is available and replication can converge. If every DC in the domain is a Global Catalog, the Infrastructure Master does not perform this update because the Global Catalogs already contain the relevant forest-wide information.

**Steps and results:** The planned test was to move a test object between two domains in the forest and inspect its cross-domain references in ADSI Edit while the Infrastructure Master was unavailable. The test was skipped; the two-domain setup and object move were not performed, so there are no observed results to report.

The Domain Naming Master exercise must be attempted while its role holder is offline; restore the server afterward before any further forest changes.

## Transferring FSMO roles

The **PDC Emulator** and **RID Master** roles were transferred from DC01 to DC2 while the role owners were available. This was a planned transfer, not a seizure.

### Procedure

1. Start both domain controllers and confirm they are online, DNS is working, and `repadmin /replsummary` reports no failures. Do not attempt a transfer while the current role owner is offline.
2. Record the current role owners with `netdom query fsmo`.
3. Sign in with an account authorized to transfer domain FSMO roles. On either DC, open PowerShell as Administrator and transfer the RID Master:

   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity WIN-6IR3E5FU30T -OperationMasterRole RIDMaster
   ```

4. Confirm the prompt. Repeat for the PDC Emulator:

   ```powershell
   Move-ADDirectoryServerOperationMasterRole -Identity WIN-6IR3E5FU30T -OperationMasterRole PDCEmulator
   ```

   ![RID Master transfer confirmation](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp4/image16.png)
   ![PDC Emulator transfer confirmation](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp4/image17.png)

5. Verify the role owners:

   ```powershell
   netdom query fsmo
   ```

   The command output showed **PDC Emulator** and **RID pool manager** on `WIN-6IR3E5FU30T.group13.lab`; Schema Master, Domain Naming Master, and Infrastructure Master remain on DC01.
6. Run `repadmin /replsummary` again and record the result. Save the command output or a screenshot as evidence.

The `netdom query fsmo` output confirms that the PDC Emulator and RID pool manager now belong to DC2; the other three roles remain on DC01.

![FSMO role owners after the transfer](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp4/image15.png)

| Role | Original owner | Expected new owner | Result |
| --- | --- | --- | --- |
| PDC Emulator | `WIN-5CKAJEQ1LPH.group13.lab` | `WIN-6IR3E5FU30T.group13.lab` | Transferred and verified with `netdom query fsmo` |
| RID pool manager | `WIN-5CKAJEQ1LPH.group13.lab` | `WIN-6IR3E5FU30T.group13.lab` | Transferred and verified with `netdom query fsmo` |

**Historical replication failures after transfer:** The `repadmin /replsummary` run at 17:20 on 2026-11-29 reported 2/5 failures (40%) for each DC, with errors `1722` (RPC server unavailable) and `1908` (could not find the domain controller); the largest delta was about 1 hour 24 minutes. Subsequent `repadmin /showrepl` outputs showed the domain, DomainDnsZones, and ForestDnsZones naming contexts succeeding, while **Configuration** and **Schema** failed. Later checks narrowed the failures to DC2 inbound from DC1. These are historical results; see the latest successful verification below.

The 17:49 `repadmin /replsummary` screenshot showed 2/5 failures (40%) for source DC1 (`WIN-5CKAJEQ1LPH`) and 0/5 for source DC2 (`WIN-6IR3E5FU30T`); the destination summary showed matching failures on DC2 and none on DC1. The error was `1722`; `1908` was no longer present in that check. Port 135 tests succeeded in both directions, but these test only the RPC endpoint mapper and do not verify the dynamic RPC connection used for replication.

The 17:48 `repadmin /showrepl` output from DC2 showed inbound replication from DC1 (`WIN-5CKAJEQ1LPH`): the domain naming context succeeded at 17:48:26, and DomainDnsZones and ForestDnsZones succeeded at 17:30:06. Configuration and Schema failed with error `1722` (last attempts at 17:00:58 and 17:00:40); their last successful replication was 15:58:34, with five consecutive failures reported. At that time, the failures were limited to these two naming contexts for DC2's inbound replication from DC1.

The `repadmin /showrepl` output from DC1 at 17:51:11 showed all five inbound naming contexts from DC2 succeeding. At that time, the failure was asymmetric: DC1 could replicate inbound from DC2, while DC2 still had Configuration and Schema failures inbound from DC1.

The DC1 firewall-rule screenshot shows the built-in inbound `Active Directory Domain Controller (RPC)`, `Active Directory Domain Controller (RPC-EPMAP)`, `RPC Endpoint Mapper (TCP, Incoming)`, and `RPC (TCP, Incoming)` rules enabled with Allow action. The RPC rule's filters show `RemoteAddress: Any`, `Protocol: TCP`, and `LocalPort: RPC`, with no remote-port restriction. This makes a disabled or IP-scoped local Windows Firewall RPC rule less likely as the cause. It does not rule out network-level filtering, third-party security software, or another dynamic RPC issue.

**Latest replication verification (2026-11-29, around 19:45):** DC2's `repadmin /showrepl` output showed successful inbound replication from DC1 for all five naming contexts: Domain at 19:39:32, and Configuration, Schema, DomainDnsZones, and ForestDnsZones at 18:58:43. The latest `repadmin /replsummary` showed 0/5 failures for both DCs in both the Source DSA and Destination DSA summaries. Replication was healthy at the time of this check; continue monitoring to confirm this remains stable. The earlier W32Time status should still be rechecked separately, and `LocatorCheck` and `Intersite` were omitted. Do not disable the firewall; no additional firewall change is indicated by the successful replication results.

![Final replication summary showing zero failures](https://raw.githubusercontent.com/arcade2885/admin/main/image/tp4/image18.png)

## Questions and conclusions

### Impact of each FSMO role becoming unavailable

FSMO roles are single-writer responsibilities, but their loss does not stop every Active Directory operation. The impact depends on the role and how long it remains unavailable.

| Role | Impact when unavailable |
| --- | --- |
| Schema Master | Schema changes cannot be committed, so schema extensions and operations that require a schema update must wait. Existing authentication and ordinary directory reads/writes generally continue. |
| Domain Naming Master | Forest topology changes that require this role, such as adding or removing a domain, cannot complete. Existing domains continue to function. |
| RID Master | DCs can continue creating security principals from RIDs already assigned to their local pools. Once a DC exhausts its pool and cannot contact the RID Master for another block, creating users, groups, or computers can fail. |
| PDC Emulator | Other DCs can still process many logons and password resets, but password-change notification and fallback validation may be delayed. Domain time hierarchy, account-lockout coordination, and some legacy compatibility functions are also affected. |
| Infrastructure Master | In a multi-domain forest, references to objects in other domains may become stale after those objects are renamed, moved, or deleted. This usually has little or no visible impact in a single-domain forest; it also has no update work when every DC in the domain is a Global Catalog. |

These are role-specific impacts; a DC hosting several FSMO roles makes several of these functions unavailable at the same time if that DC fails. FSMO roles do not automatically move to another DC.

**Observed in this lab:** DC2 created ten users while the RID Master was unavailable, consistent with an available local RID pool. DC2 also confirmed a password reset while the PDC Emulator was unavailable; the later sign-in screen reported that the domain was unavailable, so it did not establish that the password itself was rejected. The Domain Naming Master attempt was blocked by a PDC Emulator connectivity message, so its independent effect was not isolated. The Schema Master edit result remains unrecorded, and the Infrastructure Master test was skipped.

### Strategies to minimize impact

1. Maintain multiple healthy, writable DCs in each domain, with resilient DNS, Global Catalog availability, network paths, and AD replication.
2. Place FSMO roles on reliable, monitored DCs and consider distributing roles so one server failure does not make all five roles unavailable at once. Remember that distribution does not provide automatic failover.
3. Monitor DC health, replication, DNS/DC locator records, event logs, RID-pool health, and the PDC Emulator's time service. Alert on replication failures and prolonged role-holder unavailability.
4. Keep tested system-state backups and a documented forest/domain recovery plan. Protect domain-controller backups and practice recovery procedures.
5. Use planned role transfers before maintenance whenever possible. Document current and new owners, verify replication after the transfer, and use role seizure only for a permanently failed role holder. Do not return a seized former DC to service with its old AD database.

## Remaining work

1. Monitor replication after the successful check; rerun `repadmin /replsummary` and confirm zero failures persist. Recheck W32Time status separately.
2. Record the exact ADSI Edit outcome for the Schema Master test and, if required, repeat the Domain Naming Master test with only that role unavailable.
3. Infrastructure Master exercise is skipped.
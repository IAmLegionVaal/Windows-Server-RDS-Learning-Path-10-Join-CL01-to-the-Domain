# Windows Server RDS Learning Path 10 — Join CL01 to the Domain

**Level:** Beginner · **Module:** 10/70

## Goal
Join `CL01` to `corp.lab` and validate membership, secure channel, Kerberos and DC discovery.

## Prerequisites
- Healthy DC01
- CL01 uses DNS `10.30.30.10`
- Time synchronized
- Authorized join credential

## Setup
1. Resolve the domain and LDAP SRV records.
2. Compare client time with DC01.
3. Join `corp.lab` using an interactive credential.
4. Restart and sign in with a normal RDS test user.
5. Validate the computer object, secure channel, Kerberos ticket and DC locator.

```powershell
Resolve-DnsName corp.lab
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.lab
w32tm.exe /stripchart /computer:dc01.corp.lab /samples:5 /dataonly
$Cred=Get-Credential
Add-Computer -DomainName corp.lab -Credential $Cred -Restart

# After restart
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
Test-ComputerSecureChannel -Verbose
nltest.exe /dsgetdc:corp.lab
klist.exe
```

## Evidence
Save pre-join DNS/time tests, domain membership, secure-channel output, DC locator, Kerberos tickets and the AD computer object under `evidence/`.

## Troubleshooting
“Domain not found” is usually DNS. Clock skew must be corrected before Kerberos troubleshooting. Investigate duplicate computer names before resetting objects.

## Security
Use a delegated join account where possible; do not distribute Domain Admin credentials.

## Rollback
Unjoin to WORKGROUP only when intentionally rebuilding, then clean up the stale AD computer object.

## Next
`Windows-Server-RDS-Learning-Path-11-Install-Windows-Server-for-RDS01`

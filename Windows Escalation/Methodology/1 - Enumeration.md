# Privilege Enumeration
```
whoami /priv
whoami /groups
```

# Directory Privilege Enumeration
Get the groups of the user as directories may allow members of certain groups:
```
whoami /groups
```
Get environment variables:
```
set
```
# Process / Service Activity
List all processes:
```
wmic process list /format:list
```
Dump information about any system accounts that are being used as service accounts:
```
wmic sysaccount list /format:list
```

# Kernel Exploit Enumeration
## System Information Enumeration
Get drivers:
```
driverquery.exe /fo table /si
```
Get report of system information:
```
systeminfo
```
Get system information from WMI:
```
wmic computersystem get Name,Domain,Manufacturer,Model,Username,Roles /format:List
```
Get the OS Version:
```
[System.Environment]::OSVersion.Version
```
Get patches and hotfixes
```
wmic qfe get Caption,Description,HotFixID,InstalledOn
```
## Kernel Exploit Table

| Security Bulletin                                                                             | KB        | Description                                      | Operating System                    |     |
| --------------------------------------------------------------------------------------------- | --------- | ------------------------------------------------ | ----------------------------------- | --- |
| [MS17-017](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS17-017)           | KB4013081 | GDI Palette Objects Local Privilege Escalation   | Windows 7/8                         |     |
| [CVE-2017-8464](https://github.com/SecWiki/windows-kernel-exploits/tree/master/CVE-2017-8464) | -         | LNK Remote Code Execution Vulnerability          | Windows 10/8.1/7/2016/2010/2008     |     |
| [CVE-2017-0213](https://github.com/SecWiki/windows-kernel-exploits/tree/master/CVE-2017-0213) | -         | Windows COM Elevation of Privilege Vulnerability | Windows 10/8.1/7/2016/2010/2008     |     |
| [CVE-2018-0833](https://github.com/SecWiki/windows-kernel-exploits/tree/master/CVE-2018-0833) | -         | SMBv3 Null Pointer Dereference Denial of Service | Windows 8.1/Server 2012 R2          |     |
| [CVE-2018-8120](https://github.com/SecWiki/windows-kernel-exploits/tree/master/CVE-2018-8120) | -         | Win32k Elevation of Privilege Vulnerability      | Windows 7 SP1/2008 SP2, 2008 R2 SP1 |     |
| [MS17-010](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS17-010)           | KB4013389 | Windows Kernel Mode Drivers                      | Windows 7/2008/2003/XP              |     |
| [MS16-135](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS16-135)           | KB3199135 | Windows Kernel Mode Drivers                      | 2016                                |     |
| [MS16-111](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS16-111)           | KB3186973 | Kernel API                                       | Windows 10 10586 (32/64)/8.1        |     |
| [MS16-098](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS16-098)           | KB3178466 | Kernel Driver                                    | Windows 8.1                         |     |
| [MS16-075](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS16-075)           | KB3164038 | Hot Potato                                       | 2003/2008/7/8/2012                  |     |
| [MS16-034](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS16-034)           | KB3143145 | Kernel Driver                                    | 2008/7/8/10/2012                    |     |
| [MS16-032](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS16-032)           | KB3143141 | Secondary Logon Handle                           | 2008/7/8/10/2012                    |     |
| [MS16-016](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS16-016)           | KB3136041 | WebDAV                                           | 2008/Vista/7                        |     |
| [MS16-014](https://github.com/SecWiki/windows-kernel-exploits/tree/master/MS16-014)           | KB3134228 | Remote Code Execution                            | 2008/Vista/7                        |     |
| [MS03-026](https://www.exploit-db.com/exploits/66)                                            | KB823980  | Buffer Overrun In RPC Interface                  | NT/2000/XP/2003                     |     |
|                                                                                               |           |                                                  |                                     |     |
## Tools
Windows Kernel Exploit Suggester
# Driver Exploits

* ACIDDAMAGE - [CVE-2021-35449](https://nvd.nist.gov/vuln/detail/CVE-2021-35449) - Lexmark Universal Print Driver LPE
* RADIANTDAMAGE - [CVE-2021-38085](https://nvd.nist.gov/vuln/detail/CVE-2021-38085) - Canon TR150 Print Driver LPE
* POISONDAMAGE - [CVE-2019-19363](https://nvd.nist.gov/vuln/detail/CVE-2019-19363) - Ricoh PCL6 Print Driver LPE
* SLASHINGDAMAGE - [CVE-2020-1300](https://nvd.nist.gov/vuln/detail/CVE-2020-1300) - Windows Print Spooler LPE
## Tools
https://www.loldrivers.io/
https://github.com/matterpreter/OffensiveCSharp/tree/master/DriverQuery

# Network Information
Get the machines hostname:
```
hostname
```
Get network adapter state and configurations:
```
ipconfig /all
```
Get ARP table:
```
arp -a
```
Get routes
```
route print
```
Get firewall status:
```
netsh advfirewall show allprofiles
```



# Enumerate Insecure GUI apps

Application running as SYSTEM allowing an user to spawn a CMD, or browse directories.

Example: "Windows Help and Support" (Windows + F1), search for "command prompt", click on "Click to open Command Prompt"


# Enumerate lolbins & Cmdlets
https://lolbas-project.github.io/#

































# System Version & Configuration
```powershell
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
```

Extract patchs and updates

```powershell
wmic qfe
```

Architecture

```powershell
wmic os get osarchitecture || echo %PROCESSOR_ARCHITECTURE%
```

List all env variables

```powershell
set
Get-ChildItem Env: | ft Key,Value
```

List all drives

```powershell
wmic logicaldisk get caption || fsutil fsinfo drives
wmic logicaldisk get caption,description,providername
Get-PSDrive | where {$_.Provider -like "Microsoft.PowerShell.Core\FileSystem"}| ft Name,Root
```

# User Enumeration

Get current username

```powershell
echo %USERNAME% || whoami
$env:username
```

List user privilege

```powershell
whoami /priv
whoami /groups
```

List all users

```powershell
net user
whoami /all
Get-LocalUser | ft Name,Enabled,LastLogon
Get-ChildItem C:\Users -Force | select Name
```

List logon requirements; useable for bruteforcing

```powershell
$env:usernadsc
net accounts
```

Get details about a user (i.e. administrator, admin, current user)

```powershell
net user administrator
net user admin
net user %USERNAME%
```

List all local groups

```powershell
net localgroup
Get-LocalGroup | ft Name
```

Get details about a group (i.e. administrators)

```powershell
net localgroup administrators
Get-LocalGroupMember Administrators | ft Name, PrincipalSource
Get-LocalGroupMember Administrateurs | ft Name, PrincipalSource
```

Get Domain Controllers

```powershell
nltest /DCLIST:DomainName
nltest /DCNAME:DomainName
nltest /DSGETDC:DomainName
```

# Network Enumeration

List all network interfaces, IP, and DNS.

```powershell
ipconfig /all
Get-NetIPConfiguration | ft InterfaceAlias,InterfaceDescription,IPv4Address
Get-DnsClientServerAddress -AddressFamily IPv4 | ft
```

List current routing table

```powershell
route print
Get-NetRoute -AddressFamily IPv4 | ft DestinationPrefix,NextHop,RouteMetric,ifIndex
```

List the ARP table

```powershell
arp -A
Get-NetNeighbor -AddressFamily IPv4 | ft ifIndex,IPAddress,LinkLayerAddress,State
```

List all current connections

```powershell
netstat -ano
```

List all network shares

```powershell
net share
powershell Find-DomainShare -ComputerDomain domain.local
```

SNMP Configuration

```powershell
reg query HKLM\SYSTEM\CurrentControlSet\Services\SNMP /s
Get-ChildItem -path HKLM:\SYSTEM\CurrentControlSet\Services\SNMP -Recurse
```

# Antivirus Enumeration

Enumerate antivirus on a box with `WMIC /Node:localhost /Namespace:\\root\SecurityCenter2 Path AntivirusProduct Get displayName`

# Default Writable Folders

```powershell
C:\Windows\System32\Microsoft\Crypto\RSA\MachineKeys
C:\Windows\System32\spool\drivers\color
C:\Windows\System32\spool\printers
C:\Windows\System32\spool\servers
C:\Windows\tracing
C:\Windows\Temp
C:\Users\Public
C:\Windows\Tasks
C:\Windows\System32\tasks
C:\Windows\SysWOW64\tasks
C:\Windows\System32\tasks_migrated\microsoft\windows\pls\system
C:\Windows\SysWOW64\tasks\microsoft\windows\pls\system
C:\Windows\debug\wia
C:\Windows\registration\crmlog
C:\Windows\System32\com\dmp
C:\Windows\SysWOW64\com\dmp
C:\Windows\System32\fxstmp
C:\Windows\SysWOW64\fxstmp
```

# Privilege Enumeration

```
whoami /priv
```
Feel free to contribute and/or discuss presented ideas.
## Privilege Table

| Privilege                                 | Impact       | Tool                    | Execution path                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Remarks                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ----------------------------------------- | ------------ | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SeAssignPrimaryToken`                    | ***Admin***  | 3rd party tool          | *"It would allow a user to impersonate tokens and privesc to nt system using tools such as potato.exe, rottenpotato.exe and juicypotato.exe"*                                                                                                                                                                                                                                                                                                                                                                                                                          | Thank you [Aurélien Chalot](https://twitter.com/Defte_) for the update. I will try to re-phrase it to something more recipe-like soon.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `SeAudit`                                 | **Threat**   | 3rd party tool          | Write events to the Security event log to fool auditing or to overwrite old events.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Writing own events is possible with [`Authz Report Security Event`](https://learn.microsoft.com/en-us/windows/win32/api/authz/nf-authz-authzreportsecurityevent) API.<br> - see [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeAuditPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeBackup`                                | ***Admin***  | 3rd party tool          | 1. Backup the `HKLM\SAM` and `HKLM\SYSTEM` registry hives <br> 2. Extract the local accounts hashes from the `SAM` database <br> 3. Pass-the-Hash as a member of the local `Administrators` group <br><br> Alternatively, can be used to read sensitive files.                                                                                                                                                                                                                                                                                                         | For more information, refer to the [`SeBackupPrivilege` file](SeBackupPrivilege.md).<br> - see [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeBackupPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeChangeNotify`                          | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Privilege held by everyone. Revoking it may make the OS (Windows Server 2019) unbootable.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `SeCreateGlobal`                          | ?            | ?                       | ?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeCreatePagefile`                        | None         | ***Built-in commands*** | Create hiberfil.sys, read it offline, look for sensitive data.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Requires offline access, which leads to admin rights anyway.<br> - See [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeCreatePagefilePrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeCreatePermanent`                       | ?            | ?                       | ?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeCreateSymbolicLink`                    | ?            | ?                       | ?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeCreateToken`                           | ***Admin***  | 3rd party tool          | Create arbitrary token including local admin rights with `NtCreateToken`.<br> - see [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeCreateTokenPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeDebug`                                 | ***Admin***  | **PowerShell**          | Duplicate the `lsass.exe` token.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Script to be found at [FuzzySecurity](https://github.com/FuzzySecurity/PowerShell-Suite/blob/master/Conjure-LSASS.ps1).<br> - See [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeDebugPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `SeDelegateSession-`<br>`UserImpersonate` | ?            | ?                       | ?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Privilege name broken to make the column narrow.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `SeEnableDelegation`                      | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | The privilege is not used in the Windows OS.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `SeImpersonate`                           | ***Admin***  | 3rd party tool          | Tools from the *Potato family* (potato.exe, RottenPotato, RottenPotatoNG, Juicy Potato, SweetPotato, RemotePotato0), RogueWinRM, PrintSpoofer, etc.                                                                                                                                                                                                                                                                                                                                                                                                                    | Similarly to `SeAssignPrimaryToken`, allows by design to create a process under the security context of another user (using a handle to a token of said user). <br><br> Multiple tools and techniques may be used to obtain the required token.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeIncreaseBasePriority`                  | Availability | ***Built-in commands*** | `start /realtime SomeCpuIntensiveApp.exe`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | May be more interesting on servers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `SeIncreaseQuota`                         | Availability | 3rd party tool          | Change cpu, memory, and cache limits to some values making the OS unbootable.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | - Quotas are not checked in the safe mode, which makes repair relatively easy.<br> - The same privilege is used for managing registry quotas.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `SeIncreaseWorkingSet`                    | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Privilege held by everyone. Checked when calling fine-tuning memory management functions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `SeLoadDriver`                            | ***Admin***  | 3rd party tool          | 1. Load buggy kernel driver such as `szkg64.sys`<br>2. Exploit the driver vulnerability<br> <br> Alternatively, the privilege may be used to unload security-related drivers with `fltMC` builtin command. i.e.: `fltMC sysmondrv`                                                                                                                                                                                                                                                                                                                                     | 1. The `szkg64` vulnerability is listed as [CVE-2018-15732](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-15732)<br>2. The `szkg64` [exploit code](https://www.greyhathacker.net/?p=1025) was created by [Parvez Anwar](https://twitter.com/parvezghh)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `SeLockMemory`                            | Availability | 3rd party tool          | Starve System memory partition by moving pages.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | PoC published by [Walied Assar (@waleedassar)](https://twitter.com/waleedassar/status/1296689615139676160)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `SeMachineAccount`                        | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | The privilege is not used in the Windows OS.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `SeManageVolume`                          | ***Admin***  | 3rd party tool          | 1. Enable the privilege in the token<br>2. Create handle to \\.\C: with `SYNCHRONIZE \| FILE_TRAVERSE`<br>3. Send the `FSCTL_SD_GLOBAL_CHANGE` to replace `S-1-5-32-544` with `S-1-5-32-545`<br>4. Overwrite utilman.exe etc.                                                                                                                                                                                                                                                                                                                                          | `FSCTL_SD_GLOBAL_CHANGE` can be made with this [piece of code](https://github.com/gtworek/PSBits/blob/master/Misc/FSCTL_SD_GLOBAL_CHANGE.c).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `SeProfileSingleProcess`                  | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | The privilege is checked before changing (and in very limited set of commands, before querying) parameters of Prefetch, SuperFetch, and ReadyBoost. The impact may be adjusted, as the real effect is not known.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `SeRelabel`                               | **Threat**   | 3rd party tool          | Modification of system files by a legitimate administrator                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | See: [MIC documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control)<br> <br> Integrity labels provide additional protection, on top of well-known ACLs. Two main scenarios include:<br>- protection against attacks using exploitable applications such as browsers, PDF readers etc.<br>- protection of OS files.<br> <br>`SeRelabel` present in the token will allow to use `WRITE_OWNER` access to a resource, including files and folders. Unfortunately, the token with IL less than *High* will have SeRelabel privilege disabled, making it useless for anyone not being an admin already.<br> <br>See great [blog post](https://www.tiraniddo.dev/2021/06/the-much-misunderstood.html) by [@tiraniddo](https://twitter.com/tiraniddo) for details. |
| `SeRemoteShutdown`                        | Availability | ***Built-in commands*** | `shutdown /s /f /m \\server1 /d P:5:19`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | The privilege is verified when shutdown/restart request comes from the network. 127.0.0.1 scenario to be investigated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `SeReserveProcessor`                      | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | It looks like the privilege is no longer used and it appeared only in a couple of versions of winnt.h. You can see it listed i.e. in the source code published by Microsoft [here](https://code.msdn.microsoft.com/Effective-access-rights-dd5b13a8/sourcecode?fileId=58676&pathId=767997020).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `SeRestore`                               | ***Admin***  | **PowerShell**          | 1. Launch PowerShell/ISE with the SeRestore privilege present.<br>2. Enable the privilege with [Enable-SeRestorePrivilege](https://github.com/gtworek/PSBits/blob/master/Misc/EnableSeRestorePrivilege.ps1)).<br>3. Rename utilman.exe to utilman.old<br>4. Rename cmd.exe to utilman.exe<br>5. Lock the console and press Win+U                                                                                                                                                                                                                                       | Attack may be detected by some AV software.<br> <br>Alternative method relies on replacing service binaries stored in "Program Files" using the same privilege.<br> - see [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeRestorePrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `SeSecurity`                              | **Threat**   | ***Built-in commands*** | - Clear Security event log: `wevtutil cl Security`<br> <br>- Shrink the Security log to 20MB to make events flushed soon: `wevtutil sl Security /ms:0`<br> <br>- Read Security event log to have knowledge about processes, access and actions of other users within the system.<br> <br>- Knowing what is logged to act under the radar.<br> <br>- Knowing what is logged to generate large number of events effectively purging old ones without leaving obvious evidence of cleaning. <br> <br>- Viewing and changing object SACLs (in practice: auditing settings) | See [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeSecurityPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `SeShutdown`                              | Availability | ***Built-in commands*** | `shutdown.exe /s /f /t 1`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Allows to call most of NtPowerInformation() levels. To be investigated. Allows to call NtRaiseHardError() causing immediate BSOD and memory dump, leading potentially to sensitive information disclosure - see [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeShutdownPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `SeSyncAgent`                             | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | The privilege is not used in the Windows OS.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `SeSystemEnvironment`                     | _Unknown_    | 3rd party tool          | The privilege permits to use `NtSetSystemEnvironmentValue`, `NtModifyDriverEntry` and some other syscalls to manipulate UEFI variables.                                                                                                                                                                                                                                                                                                                                                                                                                                | The privilege is required to run sysprep.exe.<p>Additionally:<br>- Firmware environment variables were commonly used on non-Intel platforms in the past, and now slowly return to UEFI world. <br>- The area is highly undocumented.<br>- The potential may be huge (i.e. breaking Secure Boot) but raising the impact level requires at least PoC.<br> - see [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeSystemEnvironmentPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                             |
| `SeSystemProfile`                         | ?            | ?                       | ?                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeSystemtime`                            | **Threat**   | ***Built-in commands*** | `cmd.exe /c date 01-01-01`<br>`cmd.exe /c time 00:00`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | The privilege allows to change the system time, potentially leading to audit trail integrity issues, as events will be stored with wrong date/time.<br>- Be careful with date/time formats. Use always-safe values if not sure.<br>- Sometimes the name of the privilege uses uppercase "T" and is referred as `SeSystemTime`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `SeTakeOwnership`                         | ***Admin***  | ***Built-in commands*** | 1. `takeown.exe /f "%windir%\system32"`<br>2. `icacls.exe "%windir%\system32" /grant "%username%":F`<br>3. Rename cmd.exe to utilman.exe<br>4. Lock the console and press Win+U                                                                                                                                                                                                                                                                                                                                                                                        | Attack may be detected by some AV software.<br> <br>Alternative method relies on replacing service binaries stored in "Program Files" using the same privilege.<br> - See [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeTakeOwnershipPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `SeTcb`                                   | ***Admin***  | 3rd party tool          | Manipulate tokens to have local admin rights included.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Sample code+exe creating arbitrary tokens to be found at [PsBits](https://github.com/gtworek/PSBits/tree/master/VirtualAccounts).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `SeTimeZone`                              | Mess         | ***Built-in commands*** | Change the timezone. `tzutil /s "Chatham Islands Standard Time"`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SeTrustedCredManAccess`                  | **Threat**   | 3rd party tool          | Dumping credentials from Credential Manager                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Great [blog post](https://www.tiraniddo.dev/2021/05/dumping-stored-credentials-with.html) by [@tiraniddo](https://twitter.com/tiraniddo).<br> - see [PoC](https://github.com/daem0nc0re/PrivFu/tree/main/PrivilegedOperations/SeTrustedCredManAccessPrivilegePoC) by [@daem0nc0re](https://twitter.com/daem0nc0re)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `SeUndock`                                | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | The privilege is enabled when undocking, but never observed it checked to grant/deny access. In practice it means it is actually unused and cannot lead to any escalation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `SeUnsolicitedInput`                      | None         | -                       | -                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | The privilege is not used in the Windows OS.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

# Password Policy
## LAPS Settings

Extract `HKLM\Software\Policies\Microsoft Services\AdmPwd` from Windows Registry.

* LAPS Enabled: AdmPwdEnabled
* LAPS Admin Account Name: AdminAccountName
* LAPS Password Complexity: PasswordComplexity
* LAPS Password Length: PasswordLength
* LAPS Expiration Protection Enabled: PwdExpirationProtectionEnabled
# Credential Hunting
## Search for file contents

```powershell
cd C:\ & findstr /SI /M "password" *.xml *.ini *.txt
findstr /si password *.xml *.ini *.txt *.config 2>nul >> results.txt
findstr /spin "password" *.*
```
Also search in remote places such as SMB Shares and SharePoint:

* Search passwords in SharePoint: [nheiniger/SnaffPoint](https://github.com/nheiniger/SnaffPoint) (must be compiled first, for referencing issue see: [Pull #6](https://github.com/nheiniger/SnaffPoint/pull/6))

```powershell
# First, retrieve a token
## Method 1: using SnaffPoint binary
$token = (.\GetBearerToken.exe https://your.sharepoint.com)
## Method 2: using AADInternals
Install-Module AADInternals -Scope CurrentUser
Import-Module AADInternals
$token = (Get-AADIntAccessToken -ClientId "9bc3ab49-b65d-410a-85ad-de819febfddc" -Tenant "your.onmicrosoft.com" -Resource "https://your.sharepoint.com")

# Second, search on Sharepoint
## Method 1: using search strings in ./presets dir
.\SnaffPoint.exe -u "https://your.sharepoint.com" -t $token
## Method 2: using search string in command line
### -l uses FQL search, see: https://learn.microsoft.com/en-us/sharepoint/dev/general-development/fast-query-language-fql-syntax-reference
.\SnaffPoint.exe -u "https://your.sharepoint.com" -t $token -l -q "filename:.config"
```

* Search passwords in SMB Shares: [SnaffCon/Snaffler](https://github.com/SnaffCon/Snaffler)

### Search for a file with a certain filename

```powershell
dir /S /B *pass*.txt == *pass*.xml == *pass*.ini == *cred* == *vnc* == *.config*
where /R C:\ user.txt
where /R C:\ *.ini
```

### Search the registry for key names and passwords

```powershell
REG QUERY HKLM /F "password" /t REG_SZ /S /K
REG QUERY HKCU /F "password" /t REG_SZ /S /K

reg query "HKLM\SOFTWARE\Microsoft\Windows NT\Currentversion\Winlogon" # Windows Autologin
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\Currentversion\Winlogon" 2>nul | findstr "DefaultUserName DefaultDomainName DefaultPassword" 
reg query "HKLM\SYSTEM\Current\ControlSet\Services\SNMP" # SNMP parameters
reg query "HKCU\Software\SimonTatham\PuTTY\Sessions" # Putty clear text proxy credentials
reg query "HKCU\Software\ORL\WinVNC3\Password" # VNC credentials
reg query HKEY_LOCAL_MACHINE\SOFTWARE\RealVNC\WinVNC4 /v password

reg query HKLM /f password /t REG_SZ /s
reg query HKCU /f password /t REG_SZ /s
```

### Passwords in unattend.xml

Location of the unattend.xml files.

```powershell
C:\unattend.xml
C:\Windows\Panther\Unattend.xml
C:\Windows\Panther\Unattend\Unattend.xml
C:\Windows\system32\sysprep.inf
C:\Windows\system32\sysprep\sysprep.xml
```

Display the content of these files with `dir /s *sysprep.inf *sysprep.xml *unattended.xml *unattend.xml *unattend.txt 2>nul`.

Example content

```powershell
<component name="Microsoft-Windows-Shell-Setup" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS" processorArchitecture="amd64">
    <AutoLogon>
     <Password>U2VjcmV0U2VjdXJlUGFzc3dvcmQxMjM0Kgo==</Password>
     <Enabled>true</Enabled>
     <Username>Administrateur</Username>
    </AutoLogon>

    <UserAccounts>
     <LocalAccounts>
      <LocalAccount wcm:action="add">
       <Password>*SENSITIVE*DATA*DELETED*</Password>
       <Group>administrators;users</Group>
       <Name>Administrateur</Name>
      </LocalAccount>
     </LocalAccounts>
    </UserAccounts>
```

Unattend credentials are stored in base64 and can be decoded manually with base64.

```powershell
$ echo "U2VjcmV0U2VjdXJlUGFzc3dvcmQxMjM0Kgo="  | base64 -d 
SecretSecurePassword1234*
```

The Metasploit module `post/windows/gather/enum_unattend` looks for these files.

### IIS Web config

```powershell
Get-Childitem –Path C:\inetpub\ -Include web.config -File -Recurse -ErrorAction SilentlyContinue
```

```powershell
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Config\web.config
C:\inetpub\wwwroot\web.config
```

### Other files

```bat
%SYSTEMDRIVE%\pagefile.sys
%WINDIR%\debug\NetSetup.log
%WINDIR%\repair\sam
%WINDIR%\repair\system
%WINDIR%\repair\software, %WINDIR%\repair\security
%WINDIR%\iis6.log
%WINDIR%\system32\config\AppEvent.Evt
%WINDIR%\system32\config\SecEvent.Evt
%WINDIR%\system32\config\default.sav
%WINDIR%\system32\config\security.sav
%WINDIR%\system32\config\software.sav
%WINDIR%\system32\config\system.sav
%WINDIR%\system32\CCM\logs\*.log
%USERPROFILE%\ntuser.dat
%USERPROFILE%\LocalS~1\Tempor~1\Content.IE5\index.dat
%WINDIR%\System32\drivers\etc\hosts
C:\ProgramData\Configs\*
C:\Program Files\Windows PowerShell\*
dir c:*vnc.ini /s /b
dir c:*ultravnc.ini /s /b
```

### Wifi passwords

Find AP SSID

```bat
netsh wlan show profile
```

Get Cleartext Pass

```bat
netsh wlan show profile <SSID> key=clear
```

Oneliner method to extract wifi passwords from all the access point.

```batch
cls & echo. & for /f "tokens=4 delims=: " %a in ('netsh wlan show profiles ^| find "Profile "') do @echo off > nul & (netsh wlan show profiles name=%a key=clear | findstr "SSID Cipher Content" | find /v "Number" & echo.) & @echo on
```

### Sticky Notes passwords

The sticky notes app stores it's content in a sqlite db located at `C:\Users\<user>\AppData\Local\Packages\Microsoft.MicrosoftStickyNotes_8wekyb3d8bbwe\LocalState\plum.sqlite`

### Passwords stored in services

Saved session information for PuTTY, WinSCP, FileZilla, SuperPuTTY, and RDP using [SessionGopher](https://github.com/Arvanaghi/SessionGopher)

```powershell
https://raw.githubusercontent.com/Arvanaghi/SessionGopher/master/SessionGopher.ps1
Import-Module path\to\SessionGopher.ps1;
Invoke-SessionGopher -AllDomain -o
Invoke-SessionGopher -AllDomain -u domain.com\adm-arvanaghi -p s3cr3tP@ss
```

### Passwords stored in Key Manager

:warning: This software will display its output in a GUI

```ps1
rundll32 keymgr,KRShowKeyMgr
```

### Powershell History

Disable Powershell history: `Set-PSReadlineOption -HistorySaveStyle SaveNothing`.

```powershell
type %userprofile%\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
type C:\Users\swissky\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
type $env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
cat (Get-PSReadlineOption).HistorySavePath
cat (Get-PSReadlineOption).HistorySavePath | sls passw
```

### Powershell Transcript

```xml
C:\Users\<USERNAME>\Documents\PowerShell_transcript.<HOSTNAME>.<RANDOM>.<TIMESTAMP>.txt
C:\Transcripts\<DATE>\PowerShell_transcript.<HOSTNAME>.<RANDOM>.<TIMESTAMP>.txt
```

### Password in Alternate Data Stream

```ps1
PS > Get-Item -path flag.txt -Stream *
PS > Get-Content -path flag.txt -Stream Flag
```
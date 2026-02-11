
# System Information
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
Get environment variables:
```
set
```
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

# User / Activity Enumeration
Get information about your use:
```
net user %username%
```
List all local and domain accounts:
```
wmic useraccount list /format:list
```
List all local groups:
```
wmic group list /format:list
```
Get login sessions:
```
qwinsta
```
Dump information about any system accounts that are being used as service accounts:
```
wmic sysaccount list /format:list
```
# Group Enumeration
Get members of a localgroup:
```
Get-LocalGroupMember -Group "Administrators"
```
Get local groups:
```
net localgroup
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





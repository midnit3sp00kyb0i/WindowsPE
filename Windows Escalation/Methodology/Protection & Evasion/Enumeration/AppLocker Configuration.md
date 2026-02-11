
---

Get AppLocker policy:
```powershell-session
Get-AppLockerPolicy -Effective | select -ExpandProperty RuleCollections
```
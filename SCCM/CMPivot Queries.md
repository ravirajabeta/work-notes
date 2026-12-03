## 1. Find NextPoint Installed Version

#### CMPivot Query

```kusto
File('C:\NextPoint\version.txt')
| join (FileContent('C:\NextPoint\version.txt'))
| project Device, Content
```
#### Output:
<img width="157" height="118" alt="image" src="https://github.com/user-attachments/assets/7c03287c-201d-4e37-b67d-e9f263a77e62" />

## 2. Check NXP Components Status

#### CMPivot Query

```kusto
FileContent('C:\NextPoint\version.txt') | project Device, NXPVersion = Content
| join kind=leftouter (
FileContent('C:\NextPoint\InstallMode.txt') | project Device, InstallMode = Content
)
| join kind=leftouter (
Registry('HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\{DDC4222C-50B2-5B7C-8A92-67A61FB23206}') | where Property == 'DisplayVersion' | project Device, JDKVersion = Value
)
| join kind=leftouter (
Registry('HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\{1A2AC269-1CD5-40A4-9261-5F6A2837F60A}') | where Property == 'DisplayVersion' | project Device, ToshibaVersion = Value
)
| join kind=leftouter (
Registry('HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\{DA9B31B5-6849-4343-AF1B-0303B1CC93DC}') | where Property == 'DisplayVersion' | project Device, ZebraVersion=Value
)
```
#### Output:
<img width="547" height="201" alt="image" src="https://github.com/user-attachments/assets/b16a7c49-8487-41b9-ba7e-23dd0850e436" />

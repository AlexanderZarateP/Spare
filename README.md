# Identificar el equipo
hostname
whoami

# Comprobar estado de unión
dsregcmd /status

# Comprobar servicio de Intune
Get-Service -Name IntuneManagementExtension -ErrorAction SilentlyContinue

# Comprobar servicios de administración
Get-Service -Name dmwappushservice -ErrorAction SilentlyContinue

# Buscar tareas de administración MDM
Get-ScheduledTask |
Where-Object {$_.TaskPath -like "*EnterpriseMgmt*"} |
Format-Table TaskName, TaskPath, State -AutoSize






Get-CimInstance Win32_ComputerSystem |
Format-List Name,Domain,PartOfDomain



Get-Command Get-CimInstance



Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain


Get-CimInstance Win32_BIOS | Select-Object SerialNumber




nltest /dsgetdc:bns.bns






Test-ComputerSecureChannel -Verbose


gpupdate /force


schtasks /Query /TN "\Microsoft\Windows\Workplace Join\Automatic-Device-Join" /V /FO LIST

schtasks /Run /TN "\Microsoft\Windows\Workplace Join\Automatic-Device-Join"






Get-WinEvent -LogName "Microsoft-Windows-User Device Registration/Admin" -MaxEvents 20 |
Select-Object TimeCreated,Id,LevelDisplayName,Message |
Format-List

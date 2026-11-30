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








# ==============================================
# CORPORATE DEVICE JOIN RECOVERY
# Windows 11 - Hybrid Azure AD Join
# ==============================================

$Log = "$env:PUBLIC\DeviceJoin_Recovery.log"

Start-Transcript -Path $Log -Force

Write-Host "`n=== CORPORATE DEVICE JOIN RECOVERY ===" -ForegroundColor Cyan

# 1. Actualizar politicas corporativas
Write-Host "`n[1] Actualizando politicas..." -ForegroundColor Yellow

gpupdate /force

# 2. Verificar dominio
Write-Host "`n[2] Informacion del equipo..." -ForegroundColor Yellow

Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain

# 3. Verificar conectividad del dominio
Write-Host "`n[3] Comprobando controlador de dominio..." -ForegroundColor Yellow

nltest /dsgetdc:$env:USERDNSDOMAIN

# 4. Ejecutar tarea de registro automatico
Write-Host "`n[4] Ejecutando Automatic Device Join..." -ForegroundColor Yellow

$Task = "\Microsoft\Windows\Workplace Join\Automatic-Device-Join"

try {
    $TaskInfo = Get-ScheduledTask -TaskName "Automatic-Device-Join" -TaskPath "\Microsoft\Windows\Workplace Join\"

    if ($TaskInfo.State -ne "Disabled") {
        Start-ScheduledTask -TaskName "Automatic-Device-Join" -TaskPath "\Microsoft\Windows\Workplace Join\"
        Write-Host "Tarea ejecutada." -ForegroundColor Green
    }
    else {
        Write-Host "La tarea esta deshabilitada. Requiere revision de IT." -ForegroundColor Red
    }
}
catch {
    Write-Host "No fue posible ejecutar la tarea: $_" -ForegroundColor Red
}

# 5. Intentar registro de dispositivo
Write-Host "`n[5] Solicitando Hybrid Join..." -ForegroundColor Yellow

dsregcmd /debug /join

# 6. Diagnostico final
Write-Host "`n[6] Estado actual del dispositivo..." -ForegroundColor Cyan

dsregcmd /status

Write-Host "`nProceso terminado." -ForegroundColor Green
Write-Host "Log generado en: $Log" -ForegroundColor Cyan

Stop-Transcript

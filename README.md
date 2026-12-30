# Windows Security Monitoring Lab

## Project Overview
A beginner-level cybersecurity project demonstrating basic Windows security monitoring using Windows tools and PowerShell.

## Objectives
- Check Windows Defender Firewall status.
- Verify Microsoft Defender Antivirus.
- Review recent Windows System Event Logs.
- Document security observations.

## Tools Used
- Windows 11
- PowerShell
- Microsoft Defender Firewall
- Microsoft Defender Antivirus
- Windows Event Logs

## Key Findings
- All three firewall profiles are enabled.
- Microsoft Defender Antivirus is enabled.
- Real-Time Protection is enabled.
- Reviewed 10 recent System events.
- All 10 events showed Information severity.

## Project Structure
- Findings: Security check results.
- Reports: Project report.
- Documentation: Detailed project documentation.
- Screenshots: Project evidence.

## How to Run
Run these commands in PowerShell:

1. Check Firewall:
   Get-NetFirewallProfile | Select-Object Name, Enabled

2. Check Defender:
   Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled

3. Review System Events:
   Get-WinEvent -LogName System -MaxEvents 10

## Disclaimer
This is a beginner-level learning project, not a complete security audit.

## Author
Bukka Sony

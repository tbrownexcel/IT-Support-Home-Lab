
# 🖥️ Microsoft 365 — IT Support & Troubleshooting Lab

![Windows 11](https://img.shields.io/badge/Windows-11-blue)
![Microsoft 365](https://img.shields.io/badge/Microsoft-365-orange)
![IT Support](https://img.shields.io/badge/IT-Technical%20Support-green)
![PowerShell](https://img.shields.io/badge/PowerShell-Administration-blue)
![Help Desk](https://img.shields.io/badge/Help%20Desk-Tier%201%20%26%202-red)
![Lab](https://img.shields.io/badge/Project-Simulated%20Lab-purple)

---

## 📌 Project Overview

This project demonstrates a systematic approach to
installing, configuring, maintaining, administering,
and troubleshooting Microsoft 365 applications in
a Windows 11 business or educational environment.

The objective is to diagnose application errors,
resolve user access problems, restore productivity,
and provide reliable end-user technical support.

<p align="center">
  <img src="./Screenshots/01-microsoft-365-overview.png"
       alt="Microsoft 365 IT Support Lab Overview"
       width="100%">
</p>

> The screenshots in this project are AI-generated
> simulations for educational purposes. Example
> resolutions must be verified through hands-on testing.

### Project Objectives

- Troubleshoot Microsoft 365 desktop applications.
- Diagnose application freezing and startup errors.
- Resolve Outlook email connectivity problems.
- Troubleshoot Microsoft Teams meetings.
- Resolve OneDrive synchronization issues.
- Troubleshoot SharePoint document access.
- Manage Microsoft 365 user accounts and licenses.
- Perform authorized password resets.
- Diagnose application activation problems.
- Repair and update Microsoft 365 applications.
- Document technical support activities.

---

## 🖥️ Lab Environment

| Component | Description |
|---|---|
| Operating System | Windows 11 Pro |
| Productivity Suite | Microsoft 365 Apps |
| Word Processing | Microsoft Word |
| Spreadsheet Application | Microsoft Excel |
| Presentation Application | Microsoft PowerPoint |
| Email Platform | Microsoft Outlook |
| Communication Platform | Microsoft Teams |
| Cloud Storage | Microsoft OneDrive |
| Collaboration Platform | Microsoft SharePoint |
| Email Service | Exchange Online |
| Identity Management | Microsoft Entra ID |
| Administration | Microsoft 365 Admin Center |
| Network | Ethernet / Wi-Fi |
| Diagnostic Tools | CMD and PowerShell |
| Support Environment | Business / School IT Support |

Administrative exercises require an authorized
Microsoft 365 tenant, appropriate licenses,
and assigned administrative permissions.

---

## 🛠️ Tools & Commands Used

### Administrative and Diagnostic Tools

- Windows Settings
- Task Manager
- Event Viewer
- Reliability Monitor
- Microsoft 365 Admin Center
- Exchange Admin Center
- Microsoft Entra Admin Center
- Microsoft Teams Admin Center
- SharePoint Admin Center
- Microsoft Get Help
- Command Prompt
- Windows PowerShell

### Windows Commands

| Command | Purpose |
|---|---|
| `winword /safe` | Start Word in Safe Mode |
| `excel /safe` | Start Excel in Safe Mode |
| `powerpnt /safe` | Start PowerPoint in Safe Mode |
| `outlook /safe` | Start classic Outlook in Safe Mode |
| `taskmgr` | Open Task Manager |
| `eventvwr.msc` | Review Windows event logs |
| `perfmon /rel` | Open Reliability Monitor |
| `appwiz.cpl` | Open Programs and Features |
| `ipconfig /all` | Review network configuration |
| `ipconfig /flushdns` | Clear local DNS cache |
| `nslookup outlook.office.com` | Test DNS resolution |
| `ping 8.8.8.8` | Test external IP reachability |
| `dsregcmd /status` | Review device registration status |

### PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-Process` | Review running processes |
| `Get-NetAdapter` | Review network adapter status |
| `Get-NetIPConfiguration` | Review IP configuration |
| `Test-NetConnection` | Test network connectivity |
| `Resolve-DnsName` | Test DNS name resolution |
| `Get-WinEvent` | Review Windows event logs |

---

## 🔧 Step-by-Step Walkthrough

## 01 — Microsoft 365 Initial Diagnostics

### Scenario

An employee reports that Microsoft 365 applications
are not functioning correctly.

### Troubleshooting Steps

1. Interview the affected user.
2. Identify the affected Microsoft 365 application.
3. Record the displayed error message.
4. Determine when the problem started.
5. Identify whether multiple users are affected.
6. Verify network and internet connectivity.
7. Verify account and subscription status.
8. Check Microsoft 365 Service Health.
9. Review recent software updates.
10. Reproduce the reported issue.

### Network Diagnostics

Open Command Prompt:

```cmd
ipconfig /all
nslookup outlook.office.com
```

Open PowerShell:

```powershell
Test-NetConnection outlook.office.com -Port 443
```

### Expected Result

Determine whether the issue originates from the
workstation, application, user account, network,
or Microsoft 365 cloud service.

---

## 02 — Microsoft Word Troubleshooting

### Scenario

Microsoft Word freezes when the user attempts
to open or edit a document.

### Troubleshooting Steps

1. Check whether the issue affects one document
   or multiple documents.
2. Allow Word time to respond.
3. Attempt to save or recover unsaved work.
4. Open Task Manager if Word remains unresponsive.
5. End the Word process only if necessary.
6. Press Windows + R.
7. Start Word in Safe Mode.

```cmd
winword /safe
```

8. Navigate to File > Options > Add-ins.
9. Review COM Add-ins.
10. Disable suspected nonessential add-ins.
11. Restart Word normally.
12. Create and save a test document.

### Possible Root Causes

- Faulty COM add-in
- Corrupted document
- Damaged Word template
- Outdated application
- Insufficient system resources

<p align="center">
  <img src="./Screenshots/02-word-troubleshooting.png"
       alt="Microsoft Word Safe Mode Troubleshooting"
       width="100%">
</p>

### Expected Resolution

Microsoft Word opens normally and the user can
create, edit, and save documents.

---

## 03 — Microsoft Excel Troubleshooting

### Scenario

Microsoft Excel freezes or crashes when opening
a spreadsheet.

### Troubleshooting Steps

1. Determine whether the issue affects one workbook.
2. Check system memory and CPU utilization.
3. Test Excel with a blank workbook.
4. Start Excel in Safe Mode.

```cmd
excel /safe
```

5. Navigate to File > Options > Add-ins.
6. Review Excel and COM add-ins.
7. Disable suspected faulty add-ins.
8. Test a backup copy of the affected workbook.
9. Use Open and Repair if corruption is suspected.
10. Check for Microsoft 365 updates.
11. Restart Excel normally.
12. Verify formulas and workbook functionality.

### Possible Root Causes

- Corrupted workbook
- Faulty Excel add-in
- Excessive memory utilization
- Complex formulas
- Outdated application

<p align="center">
  <img src="./Screenshots/03-excel-troubleshooting.png"
       alt="Microsoft Excel Workbook Troubleshooting"
       width="100%">
</p>

### Expected Resolution

Excel opens successfully, formulas calculate
correctly, and the workbook can be saved.

---

## 04 — Microsoft PowerPoint Troubleshooting

### Scenario

Microsoft PowerPoint freezes when opening
a presentation or starting a slide show.

### Troubleshooting Steps

1. Verify whether other presentations work.
2. Create a blank presentation for testing.
3. Inspect available system resources.
4. Start PowerPoint in Safe Mode.

```cmd
powerpnt /safe
```

5. Review installed add-ins.
6. Check embedded media and linked files.
7. Verify external monitor or projector connectivity.
8. Check display configuration.
9. Install approved application updates.
10. Open a backup copy if corruption is suspected.
11. Test Slide Show mode.

### Possible Root Causes

- Corrupted presentation
- Faulty add-in
- Missing linked media
- Display configuration issue
- Graphics driver problem

<p align="center">
  <img src="./Screenshots/04-powerpoint-troubleshooting.png"
       alt="Microsoft PowerPoint Diagnostics"
       width="100%">
</p>

### Expected Resolution

PowerPoint opens correctly and the slide show
displays without freezing or errors.

---

## 05 — Microsoft Outlook Troubleshooting

### Scenario

An employee reports that Outlook is not sending
or receiving email messages.

### Troubleshooting Steps

1. Verify internet connectivity.
2. Confirm the user's Microsoft 365 account.
3. Check for Microsoft 365 service incidents.
4. Test Outlook on the web.
5. Inspect mailbox storage limits.
6. Review the Outbox for stuck messages.
7. Check message attachment sizes.
8. Verify account authentication.
9. In classic Outlook, check Work Offline status.
10. If classic Outlook freezes, use Safe Mode.

```cmd
outlook /safe
```

11. Review suspected Outlook add-ins.
12. Inspect the Outlook profile if necessary.
13. Create a replacement profile only after
    protecting local email data.
14. Send and receive a test email.

### Network Connectivity Test

```powershell
Test-NetConnection outlook.office.com -Port 443
```

### DNS Verification

```cmd
nslookup outlook.office.com
```

### Possible Root Causes

- Offline mode
- Network connectivity failure
- Expired authentication session
- Mailbox storage limit
- Corrupted Outlook profile
- Exchange Online service incident

<p align="center">
  <img src="./Screenshots/05-outlook-troubleshooting.png"
       alt="Microsoft Outlook Email Troubleshooting"
       width="100%">
</p>

### Expected Resolution

The user can send and receive email messages,
and Outlook connects to the mail service.

Note: Safe Mode, traditional profiles, and Work
Offline procedures apply primarily to classic
Outlook. New Outlook has different diagnostics.

---

## 06 — Microsoft Teams Troubleshooting

### Scenario

A user joins a Microsoft Teams meeting but
the microphone or camera does not function.

### Troubleshooting Steps

1. Verify network connectivity.
2. Confirm Teams account sign-in.
3. Check Microsoft 365 Service Health.
4. Verify microphone and camera connections.
5. Confirm the microphone is not muted.
6. Open Teams Settings.
7. Navigate to device, audio, or video settings.
8. Select the correct microphone.
9. Select the correct speaker.
10. Select the correct camera.
11. Verify Windows privacy permissions.
12. Close other applications using the camera.
13. Perform a test call or test meeting.
14. Restart Teams if necessary.

### Windows Privacy Settings

Settings > Privacy & security > Microphone

Settings > Privacy & security > Camera

### Possible Root Causes

- Incorrect audio input device
- Microphone muted
- Camera permissions disabled
- Outdated device drivers
- Network instability
- Authentication failure

<p align="center">
  <img src="./Screenshots/06-teams-troubleshooting.png"
       alt="Microsoft Teams Camera and Microphone Troubleshooting"
       width="100%">
</p>

### Expected Resolution

The user can successfully participate in a
Teams meeting with working audio and video.

---

## 07 — Microsoft OneDrive Synchronization

### Scenario

A user reports that documents are not
synchronizing to Microsoft OneDrive.

### Troubleshooting Steps

1. Check the OneDrive notification icon.
2. Review synchronization error messages.
3. Verify internet connectivity.
4. Confirm that OneDrive is signed in.
5. Check whether synchronization is paused.
6. Verify available cloud storage.
7. Verify local disk space.
8. Inspect file names and folder paths.
9. Check whether affected files are open.
10. Resume synchronization if paused.
11. Restart OneDrive if necessary.
12. Reset OneDrive only if simpler fixes fail.

### Reset OneDrive

Press Windows + R and enter:

```cmd
%localappdata%\Microsoft\OneDrive\onedrive.exe /reset
```

If Windows cannot locate the application,
verify its installed location or consult
Microsoft's official OneDrive reset procedure.

Restart OneDrive from the Start menu if needed.

Protect unsynchronized local work before
performing account or synchronization changes.

### Synchronization Status

| Icon / Status | Meaning |
|---|---|
| Blue Cloud | Online-only file |
| Green Check | Locally available file |
| Solid Green Check | Always available offline |
| Circular Arrows | Synchronization in progress |
| Red X | Synchronization problem |
| Pause Symbol | Synchronization paused |

<p align="center">
  <img src="./Screenshots/07-onedrive-sync.png"
       alt="Microsoft OneDrive Synchronization Troubleshooting"
       width="100%">
</p>

### Expected Resolution

The synchronization error is cleared, and
test documents are successfully synchronized
between the computer and OneDrive.

---

## 08 — Microsoft SharePoint Access Troubleshooting

### Scenario

An employee attempts to access a departmental
SharePoint document library and receives
an Access Denied message.

### Troubleshooting Steps

1. Verify the affected SharePoint site URL.
2. Confirm the user is using the correct account.
3. Verify internet connectivity.
4. Reproduce the access error.
5. Confirm the user has a legitimate business need.
6. Contact the site owner if authorization is required.
7. Review existing site and document permissions.
8. Review Microsoft 365 group membership.
9. Determine whether permissions are inherited.
10. Assign approved minimum required permissions.
11. Ask the user to sign in again.
12. Verify authorized document access.

### Common Permission Levels

| Permission | Description |
|---|---|
| Read | View permitted content |
| Contribute | Add, edit, and delete permitted items |
| Edit | Edit content and manage lists |
| Full Control | Administrative access |

Actual permission levels may be customized
by the organization.

### Security Requirements

- Follow the principle of least privilege.
- Obtain authorization before granting access.
- Do not bypass organizational access controls.
- Do not grant administrative access unnecessarily.
- Document all permission changes.

<p align="center">
  <img src="./Screenshots/08-sharepoint-permissions.png"
       alt="SharePoint Document Library Permission Troubleshooting"
       width="100%">
</p>

### Expected Resolution

The authorized user can access the required
SharePoint documents with appropriate permissions.

---

## 09 — Microsoft 365 Admin Center

### Scenario

A new employee requires a Microsoft 365 account,
application licensing, and initial sign-in support.

### Administrative Tasks

- Create an authorized user account.
- Assign an available Microsoft 365 license.
- Review account status.
- Reset user passwords.
- Review authentication requirements.
- Verify access to licensed services.
- Review Microsoft 365 Service Health.
- Document administrative changes.

### Access Microsoft 365 Admin Center

https://admin.microsoft.com

### Create a User Account

1. Sign in using an authorized administrative account.
2. Navigate to Users > Active users.
3. Select Add a user.
4. Enter the approved user information.
5. Configure the username and domain.
6. Configure initial password settings.
7. Assign the correct usage location.
8. Assign the appropriate available product license.
9. Keep administrative roles at the minimum required.
10. Review and complete account creation.
11. Verify the user's initial sign-in.

### Reset a User Password

1. Verify the user's identity according to policy.
2. Navigate to Users > Active users.
3. Select the affected user.
4. Select Reset password.
5. Generate or assign an approved temporary password.
6. Require a password change where applicable.
7. Deliver credentials through an approved secure method.
8. Verify successful user sign-in.
9. Document the password reset without recording
   the password itself.

### Example User Configuration

| Setting | Example |
|---|---|
| Display Name | Lab User 01 |
| Department | Information Technology |
| Username | labuser01@example.com |
| Account Status | Enabled |
| Product License | Microsoft 365 Business Premium |
| Administrative Role | Standard User |
| MFA | Required according to policy |

<p align="center">
  <img src="./Screenshots/09-admin-center.png"
       alt="Microsoft 365 Admin Center User Management"
       width="100%">
</p>

### Expected Resolution

The authorized user account is configured,
properly licensed, and able to access assigned
Microsoft 365 applications.

---

## 10 — Microsoft 365 Installation and Repair

### Scenario

Multiple Microsoft 365 desktop applications
fail to open or display activation errors.

### Troubleshooting Steps

1. Verify the Windows operating system version.
2. Check available disk space.
3. Verify internet connectivity.
4. Confirm the user has an eligible product license.
5. Verify the correct Microsoft 365 account.
6. Check Windows and Microsoft 365 updates.
7. Close all Microsoft 365 applications.
8. Protect unsaved documents.
9. Open Windows Settings.
10. Navigate to Apps > Installed apps.
11. Locate Microsoft 365.
12. Select Modify if available.
13. Select Quick Repair.
14. Test the affected applications.
15. Perform Online Repair if Quick Repair fails.
16. Restart Windows if required.
17. Sign in and verify application activation.
18. Test Word, Excel, PowerPoint, and Outlook.

### Alternative Access

Press Windows + R:

```cmd
appwiz.cpl
```

Select Microsoft 365 and choose Change,
if available.

### Repair Options

| Repair Option | Purpose |
|---|---|
| Quick Repair | Repair common local application issues |
| Online Repair | Perform a more comprehensive repair |
| Reinstallation | Replace the installation if repair fails |

Online Repair requires internet access and
may require additional setup or sign-in.

<p align="center">
  <img src="./Screenshots/10-microsoft-365-repair.png"
       alt="Microsoft 365 Quick Repair and Online Repair"
       width="100%">
</p>

### Expected Resolution

Microsoft 365 applications open correctly,
activation is verified, and the user can
resume normal work.

---

## 🔍 Advanced Microsoft 365 Diagnostics

### Check Network Connectivity

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Test-NetConnection outlook.office.com -Port 443
Resolve-DnsName outlook.office.com
```

### Check Device Registration

```cmd
dsregcmd /status
```

Review device registration and join status
when troubleshooting organizational sign-in
or authentication issues.

### Review Application Processes

```powershell
Get-Process -Name WINWORD,EXCEL,POWERPNT,OUTLOOK `
-ErrorAction SilentlyContinue
```

### Review Recent Application Errors

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Application'
    Level=2
    StartTime=(Get-Date).AddDays(-1)
} -MaxEvents 20
```

### Review Reliability Monitor

```cmd
perfmon /rel
```

Use Reliability Monitor to identify application
crashes, software failures, and update history.

---

## ✅ Expected Resolution Summary

| Application | Verification | Expected Result |
|---|---|---|
| Word | Create and save document | Passed |
| Excel | Open and calculate workbook | Passed |
| PowerPoint | Run slide show | Passed |
| Outlook | Send and receive email | Passed |
| Teams | Test microphone and camera | Passed |
| OneDrive | Synchronize test file | Passed |
| SharePoint | Verify authorized access | Passed |
| Admin Center | Verify account and license | Passed |
| Microsoft 365 Apps | Verify installation and activation | Passed |

These are expected outcomes for independent
training scenarios, not measured lab results.

Replace them with actual observations after
completing the hands-on exercises.

---

## 🎫 Example IT Support Ticket

| Field | Description |
|---|---|
| Ticket ID | INC-0007 |
| Category | Microsoft 365 Support |
| Application | Microsoft Outlook |
| Priority | Medium |
| Reported Issue | Unable to send or receive email |
| Example Root Cause | Work Offline mode enabled |
| Corrective Action | Disable Work Offline in classic Outlook |
| Verification | Send and receive test email |
| Expected Status | Resolved |

---

## ⚠️ Common Microsoft 365 Problems

| Problem | Possible Corrective Action |
|---|---|
| Application freezing | Safe Mode and add-in diagnostics |
| Application crashing | Review logs and repair application |
| Activation error | Verify account and product license |
| Email connectivity | Check network and Exchange service |
| Teams microphone issue | Verify audio device and permissions |
| Teams camera issue | Verify camera settings and drivers |
| OneDrive sync error | Inspect storage and synchronization |
| SharePoint Access Denied | Review authorized permissions |
| Password failure | Perform authorized password reset |
| MFA authentication issue | Review approved recovery options |
| Multiple users affected | Review Microsoft 365 Service Health |

---

## 🔄 Preventive Maintenance

- Maintain approved Windows updates.
- Maintain Microsoft 365 application updates.
- Monitor application performance.
- Review available disk space.
- Monitor OneDrive synchronization status.
- Review application event logs.
- Monitor Microsoft 365 Service Health.
- Maintain accurate license assignments.
- Review user permissions periodically.
- Enforce approved authentication policies.
- Maintain technical support documentation.

---

## 🚨 Escalation Procedures

Escalate unresolved issues to Level 2,
Level 3, or Microsoft 365 administrators.

### Potential Escalation Areas

- Exchange Online mail flow
- Microsoft Entra ID authentication
- Conditional Access policies
- Microsoft Intune device compliance
- SharePoint permission inheritance
- Microsoft 365 licensing
- Microsoft Teams service incidents
- Organization-wide application failures

### Required Escalation Information

- Affected user and device
- Microsoft 365 application
- Application version
- Error message or error code
- Date and time of failure
- Number of affected users
- Diagnostic command results
- Troubleshooting steps performed
- Corrective actions attempted

Remove sensitive credentials and personal
information before publishing documentation.

---

## 🎯 What This Demonstrates

This project demonstrates skills applicable to
IT Support, Desktop Support, Help Desk,
Microsoft 365 Support, and School Technology
Support positions.

### Technical Skills

- Microsoft 365 application troubleshooting
- Windows 11 administration
- Word, Excel, and PowerPoint support
- Outlook and Exchange Online fundamentals
- Microsoft Teams technical support
- OneDrive synchronization management
- SharePoint access management
- Microsoft 365 user administration
- Account and license management
- Password reset procedures
- Microsoft Entra ID fundamentals
- Application installation and repair
- Command Prompt diagnostics
- PowerShell troubleshooting
- Network connectivity diagnostics

### Professional Skills

- Root cause analysis
- Systematic troubleshooting
- End-user customer service
- Attention to detail
- Incident documentation
- Quality verification
- Information security awareness
- Preventive maintenance
- Technical escalation
- Corrective action

---

## 📚 Lessons Learned

Microsoft 365 problems can originate from
application configurations, user accounts,
licenses, authentication, network connectivity,
cloud services, or damaged software installations.

A structured troubleshooting methodology helps
isolate the root cause before corrective actions
are implemented.

Successful IT support requires technical knowledge,
customer communication, proper documentation,
security awareness, and verification of results.

---

## 📖 Official References

- [Microsoft 365 Support](https://support.microsoft.com)
- [Microsoft Learn](https://learn.microsoft.com)
- [Microsoft 365 Admin Center](https://admin.microsoft.com)
- [Microsoft Entra Admin Center](https://entra.microsoft.com)
- [Microsoft 365 Service Health](https://status.cloud.microsoft)

---

## 👨‍💻 Author

**Tbrownexcel**

IT Support | Desktop Support | Help Desk |
Microsoft 365 | Networking | Hardware Troubleshooting |
Data Center Fundamentals | Quality Assurance

[Visit My GitHub Profile](https://github.com/tbrownexcel)

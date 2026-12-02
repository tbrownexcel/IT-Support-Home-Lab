
# 🖨️ Printer Repair & Troubleshooting Lab

![Windows 11](https://img.shields.io/badge/Windows-11-blue)
![IT Support](https://img.shields.io/badge/IT-Technical%20Support-green)
![Networking](https://img.shields.io/badge/Networking-TCP%2FIP-orange)
![Lab](https://img.shields.io/badge/Project-Hands--On%20Lab-purple)

## 📌 Project Overview

This project demonstrates a systematic approach to 
diagnosing, troubleshooting, repairing, and maintaining 
printers in a Windows 11 network environment.

### Troubleshooting Scenario

An end user reports that their network printer is 
displaying an offline status and will not print documents.

The objective is to identify the root cause, restore 
printer functionality, verify network connectivity, 
and prevent recurring problems.

### Project Objectives

- Diagnose printer hardware and software problems.
- Inspect physical connections and printer components.
- Troubleshoot network connectivity.
- Identify and resolve print queue issues.
- Troubleshoot the Windows Print Spooler service.
- Install and update printer drivers.
- Configure printer TCP/IP settings.
- Verify successful printer operation.
- Document troubleshooting and repair activities.

---

## 🖥️ Lab Environment

| Component | Description |
|---|---|
| Operating System | Windows 11 Pro |
| Printer | Network-enabled printer |
| Computer | Desktop or laptop |
| Network | Local Area Network (LAN) |
| Connectivity | Ethernet, USB or Wi-Fi |
| Protocol | TCP/IP |
| Printer Port | Standard TCP/IP Port |
| Administrative Tools | Windows Settings, Services, Device Manager |
| Command-Line Tools | CMD and PowerShell |

---

## 🛠️ Tools & Commands Used

### Hardware Tools

- Ethernet patch cable
- USB printer cable
- Flashlight
- Manufacturer-approved cleaning supplies
- Network cable tester
- Replacement ink or toner cartridge
- Printer maintenance documentation

### Software Tools

- Windows Settings
- Device Manager
- Print Management (if available)
- Windows Services
- Event Viewer
- Command Prompt
- PowerShell
- Printer Embedded Web Server (EWS)

### Windows Commands

| Command | Purpose |
|---|---|
| `ipconfig /all` | Display network configuration |
| `ping 192.168.1.50` | Test printer network reachability |
| `arp -a` | Display cached IP and MAC addresses |
| `services.msc` | Manage Windows services |
| `devmgmt.msc` | Open Device Manager |
| `control printers` | Access printer settings |
| `eventvwr.msc` | Review Windows event logs |
| `net stop spooler` | Stop the Print Spooler service |
| `net start spooler` | Start the Print Spooler service |
| `Get-Printer` | Display installed printers |
| `Get-PrintJob` | Review print jobs for a specified printer |
| `Get-PrinterPort` | Display configured printer ports |
| `Get-Service Spooler` | Check Print Spooler status |

---

## 🔧 Step-by-Step Walkthrough

### Step 1: Identify the Problem

- Interview the end user.
- Determine when the printer stopped working.
- Identify any displayed error messages.
- Determine whether one or multiple users are affected.
- Check whether recent hardware or software changes occurred.
- Attempt to reproduce the reported problem.

**Expected finding:** Printer displays an offline status 
and documents remain in the print queue.

<!-- Insert Step 1 screenshot here -->

### Step 2: Perform Physical Hardware Inspection

- Verify the printer is powered on.
- Inspect the power cord and power connection.
- Inspect USB or Ethernet cable connections.
- Check the printer display for error messages.
- Inspect paper trays for proper paper alignment.
- Check for paper jams.
- Verify ink or toner levels.
- Inspect accessible rollers for damage or contamination.

Follow manufacturer instructions and allow hot 
components to cool before performing internal maintenance.

<!-- Insert Step 2 screenshot here -->

### Step 3: Verify Network Connectivity

Obtain the printer IP address from its control panel 
or network configuration report.

Open Command Prompt and run:

```cmd
ipconfig /all
```

Verify the computer has a valid IP address, subnet mask, 
and appropriate network configuration.

Test connectivity to the printer:

```cmd
ping 192.168.1.50
```

Replace the example IP address with the actual 
printer IP address.

Review the ARP cache:

```cmd
arp -a
```

If connectivity fails:

- Verify the Ethernet or Wi-Fi connection.
- Confirm the printer IP address.
- Check switch port link indicators.
- Verify VLAN and network configuration.
- Determine whether ICMP traffic is blocked.
- Test the configured printing protocol.

For printers configured to use RAW printing on TCP 9100:

```powershell
Test-NetConnection 192.168.1.50 -Port 9100
```

<!-- Insert Step 3 screenshot here -->

### Step 4: Check Printer Status

Navigate to:

**Settings > Bluetooth & devices > Printers & scanners**

- Select the affected printer.
- Open the print queue.
- Review the printer status.
- Verify printing is not paused.
- Disable Use Printer Offline if enabled and applicable.
- Review pending or failed print jobs.

<!-- Insert Step 4 screenshot here -->

### Step 5: Clear Stuck Print Jobs

- Open the printer queue.
- Identify pending or failed documents.
- Cancel affected print jobs with authorization.
- Verify that the print queue is empty.
- Attempt another print job.

<!-- Insert Step 5 screenshot here -->

### Step 6: Troubleshoot the Print Spooler

Open the Windows Services console:

```cmd
services.msc
```

Locate the Print Spooler service.

Verify that:

- Service status is Running.
- Startup type is Automatic.

If the service is not functioning properly, open 
Command Prompt as Administrator and run:

```cmd
net stop spooler
net start spooler
```

Alternatively, use PowerShell as Administrator:

```powershell
Get-Service Spooler
Restart-Service Spooler
```

Restarting the Print Spooler may temporarily interrupt 
printing for other users.

<!-- Insert Step 6 screenshot here -->

### Step 7: Verify Printer Port Configuration

Open the printer properties and select the Ports tab.

Verify that:

- The correct printer port is selected.
- The configured IP address matches the printer.
- The printing protocol matches the printer configuration.
- The printer IP address has not unexpectedly changed.

Display configured printer ports using PowerShell:

```powershell
Get-PrinterPort
```

Correct the printer port configuration if necessary.

<!-- Insert Step 7 screenshot here -->

### Step 8: Update or Reinstall Printer Drivers

- Identify the printer manufacturer and model.
- Obtain the appropriate Windows 11 printer driver 
  from the manufacturer's official website.
- Remove or update the incorrect driver if necessary.
- Install the correct printer driver.
- Verify that the printer is properly configured.

Use PowerShell to review installed printers:

```powershell
Get-Printer
```

<!-- Insert Step 8 screenshot here -->

### Step 9: Perform Preventive Maintenance

- Remove paper debris using approved procedures.
- Inspect accessible paper feed rollers.
- Check ink or toner cartridge condition.
- Inspect paper trays and guides.
- Check network and power connections.
- Review maintenance alerts.
- Perform manufacturer-recommended cleaning procedures.

<!-- Insert Step 9 screenshot here -->

### Step 10: Verify Printer Functionality

- Print a Windows test page.
- Print a sample document.
- Confirm the printer displays Ready status.
- Verify print quality.
- Confirm the print queue clears successfully.
- Verify the end user can print.
- Monitor for recurring errors.

<!-- Insert Step 10 screenshot here -->

### Step 11: Document and Close the Support Ticket

Record the following information:

- Printer manufacturer and model
- Asset identification number
- Reported problem
- Troubleshooting steps performed
- Hardware and software findings
- Confirmed root cause
- Corrective actions
- Final test results
- Preventive maintenance recommendations
- User confirmation

---

## ✅ Resolution Summary

### Example Lab Resolution

| Category | Result |
|---|---|
| Reported Issue | Printer offline and unable to print |
| Root Cause | Incorrect printer TCP/IP port configuration |
| Network Connectivity | Verified |
| Printer Port | Corrected |
| Print Queue | Cleared |
| Print Spooler | Verified operational |
| Printer Driver | Verified compatible |
| Test Page | Successfully printed |
| Final Status | Printer operational |

The printer's configured TCP/IP port contained an 
incorrect IP address. The port configuration was 
corrected, pending print jobs were cleared, and 
printer functionality was verified through a test page.

Replace this example resolution with the actual 
findings and results after completing the lab.

---

## 🎯 What This Demonstrates

This project demonstrates practical technical skills 
applicable to IT Support, Desktop Support, Help Desk, 
Field Service, and School Technology Support positions.

### Technical Skills

- Printer hardware troubleshooting
- Windows 11 administration
- TCP/IP network troubleshooting
- Printer driver installation
- Print Spooler management
- Printer port configuration
- Command Prompt and PowerShell
- Preventive maintenance
- Hardware and software diagnostics
- Technical documentation

### Professional Skills

- Systematic problem-solving
- Root cause analysis
- Attention to detail
- End-user technical support
- Support ticket documentation
- Quality verification
- Customer service
- Equipment maintenance

---

## 📷 Lab Screenshots

Screenshots will be added to document the following:

- Physical printer inspection
- Network connectivity testing
- Printer offline status
- Print queue troubleshooting
- Print Spooler service
- TCP/IP port configuration
- Driver installation
- Successful test page

---

## 📚 Lessons Learned

This lab reinforces the importance of following a 
structured troubleshooting methodology, starting with 
basic physical inspections before progressing to 
network, software, and operating system diagnostics.

Verifying the resolution and documenting corrective 
actions are essential to providing reliable IT support 
and preventing recurring technical problems.

---

## 👨‍💻 Author

**Tbrownexcel**

IT Support | Desktop Support | Networking | 
Hardware Troubleshooting | Quality Assurance

[Visit My GitHub Profile](https://github.com/tbrownexcel)

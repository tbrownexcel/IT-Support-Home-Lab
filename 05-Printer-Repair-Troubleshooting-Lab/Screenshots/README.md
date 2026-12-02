
## 📸 Printer Troubleshooting Lab Screenshots

> These AI-generated screenshots illustrate a simulated
> printer troubleshooting scenario for educational purposes.

---

### 01 — Printer Offline Status

The initial troubleshooting scenario shows an HP
LaserJet Pro M404dn displaying an offline status,
with documents unable to print.

<p align="center">
  <img src="Screenshots/01-printer-offline.png"
       alt="Printer Offline Status"
       width="100%">
</p>

---

### 02 — Network Connectivity Testing

Command Prompt and PowerShell are used to verify
network configuration, printer reachability,
and TCP port 9100 connectivity.

**Commands Used:**

- `ipconfig /all`
- `ping 192.168.1.50`
- `Test-NetConnection 192.168.1.50 -Port 9100`

<p align="center">
  <img src="Screenshots/02-network-connectivity.png"
       alt="Network Connectivity Testing"
       width="100%">
</p>

---

### 03 — Print Queue Troubleshooting

The print queue is inspected to identify failed
or pending print jobs. Affected documents are
canceled with authorization.

<p align="center">
  <img src="images/03-print-queue.png"
       alt="Print Queue Troubleshooting"
       width="100%">
</p>

---

### 04 — Print Spooler Service

The Windows Print Spooler service is inspected
and restarted when necessary to restore
normal print processing.

**PowerShell Commands:**

- `Get-Service Spooler`
- `Restart-Service Spooler`
- `Get-Service Spooler`

<p align="center">
  <img src="images/04-print-spooler.png"
       alt="Print Spooler Service Troubleshooting"
       width="100%">
</p>

---

### 05 — TCP/IP Port Configuration

The printer properties are inspected to verify
that the Standard TCP/IP Port matches the
printer's assigned IP address.

**Example Configuration:**

- Printer: HP LaserJet Pro M404dn
- IP Address: 192.168.1.50
- Port Type: Standard TCP/IP
- Protocol: RAW
- TCP Port: 9100

<p align="center">
  <img src="images/05-printer-port.png"
       alt="TCP/IP Printer Port Configuration"
       width="100%">
</p>

---

### 06 — Successful Test Page

The expected resolution is a printer displaying
Ready status, an empty print queue, and a
successfully printed Windows test page.

<p align="center">
  <img src="images/06-test-page.png"
       alt="Successful Printer Test Page"
       width="100%">
</p>

---

## ✅ Expected Resolution Summary

| Verification | Expected Result |
|---|---|
| Network Connectivity | Passed |
| TCP Port 9100 | Passed |
| Print Queue | Cleared |
| Print Spooler | Running |
| TCP/IP Configuration | Corrected |
| Printer Status | Ready |
| Test Page | Successfully Printed |

---

## 👨‍💻 Author

**Tbrownexcel**

IT Support | Desktop Support | Networking |
Hardware Troubleshooting | Quality Assurance

[Visit My GitHub Profile](https://github.com/tbrownexcel)

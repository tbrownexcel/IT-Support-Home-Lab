
# 🌐 Network Troubleshooting Lab

## 📋 Project Overview

This hands-on IT Support lab demonstrates the
process of diagnosing and resolving a Windows
network connectivity issue using standard
network troubleshooting tools.

## 🎯 Scenario

A user reports that their computer has no
internet connection.

## 🛠️ Tools and Technologies

- Windows 11
- Command Prompt (CMD)
- TCP/IP
- DNS
- DHCP
- Network Connections
- Ethernet Network Adapter

## 🔍 Step 1: Check IP Configuration

Command:

```cmd
ipconfig
```

Results:
- No valid IP address detected.
- Network connectivity unavailable.

## 🔍 Step 2: Test Network Connectivity

Command:

```cmd
ping 8.8.8.8
```

Results:
- Request timed out.
- 100% packet loss.

## 🔍 Step 3: Check DNS Resolution

Command:

```cmd
nslookup google.com
```

Results:
- DNS server not responding.
- Name resolution failed.

## ⚠️ Root Cause Analysis

The Ethernet network adapter was disabled,
preventing the computer from communicating
with the network.

## 🔧 Corrective Action

1. Press Windows + R.
2. Type ncpa.cpl.
3. Press Enter.
4. Locate the Ethernet network adapter.
5. Right-click the disabled adapter.
6. Select Enable.
7. Allow the network connection to initialize.

## ✅ Final Verification

Commands:

```cmd
ipconfig /all
ping 8.8.8.8
ping google.com
nslookup google.com
```

Results:

- Valid IP address assigned.
- Internet connectivity restored.
- Successful ping to google.com.


## 📸 Screenshots

### 1. Network Disconnected

Initial network connectivity issue.

![Network Disconnected](Screenshots/01-network-disconnected.png)

---

### 2. Initial Network Diagnostics

Testing IP configuration, connectivity,
and DNS resolution.

![Initial Diagnostics](Screenshots/02-initial-diagnostics.png)

---

### 3. Root Cause - Network Adapter Disabled

Identified the disabled Ethernet adapter
as the root cause of the connectivity issue.

![Network Adapter Disabled](Screenshots/Network%20Adapter%20Disabled.png)

---

### 4. Final Verification - Connection Restored

Successful restoration of network connectivity
after enabling the Ethernet adapter.

![Connection Restored](Screenshots/04-connection-restored.png)

---


## 🧠 Troubleshooting Methodology

1. Identify the problem.
2. Investigate the issue.
3. Perform diagnostic tests.
4. Determine the root cause.
5. Implement corrective action.
6. Verify system functionality.
7. Document the resolution.

## 💼 Technical Skills Demonstrated

- Network Troubleshooting
- Windows Administration
- TCP/IP Diagnostics
- DNS Troubleshooting
- Command-Line Utilities
- Root Cause Analysis
- Incident Resolution
- Technical Documentation

## 💡 Lessons Learned

This lab reinforced the importance of checking
basic network configurations before performing
more advanced troubleshooting.

## 🏁 Project Status

Completed - Network connectivity restored.


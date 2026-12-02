# 📶 Wi-Fi Not Connecting — Troubleshooting Lab

## 📌 Project Overview

This project demonstrates a systematic approach to
diagnosing and resolving wireless network connectivity
issues in a Windows 11 environment.

The project covers wireless adapter troubleshooting,
network configuration, authentication problems,
driver management, router troubleshooting, and
network connectivity verification.

### Troubleshooting Scenario

An end user reports that their Windows 11 laptop
cannot connect to the wireless network.

The computer displays the following error:

**"Can't connect to this network."**

The objective is to identify the root cause,
restore wireless connectivity, verify internet
access, and prevent recurring network problems.

### Project Objectives

- Identify wireless connectivity problems.
- Verify Wi-Fi and Airplane mode settings.
- Diagnose wireless network adapter issues.
- Troubleshoot wireless authentication.
- Remove outdated wireless network profiles.
- Troubleshoot routers and access points.
- Update wireless network drivers.
- Use Windows networking commands.
- Verify DHCP, DNS, and TCP/IP configuration.
- Document troubleshooting and corrective actions.

---

## 📖 Troubleshooting Reference Guide

The following reference guide outlines eight
fundamental steps for resolving Wi-Fi connectivity
problems.

<p align="center">
  <img src="./Screenshots/00-wifi-troubleshooting-guide.png"
       alt="Wi-Fi Not Connecting Troubleshooting Guide"
       width="70%">
</p>

> The reference guide provides the troubleshooting
> methodology. The accompanying Windows screenshots
> are AI-generated simulations for educational purposes.

---

## 🖥️ Lab Environment

| Component | Description |
|---|---|
| Operating System | Windows 11 Pro |
| Workstation | Windows Laptop |
| Wireless Adapter | Intel Wi-Fi 6 AX201 (Example) |
| Network Type | Wireless Local Area Network |
| Wireless Standard | Wi-Fi 6 / 802.11ax |
| Network Name (SSID) | Home_WiFi |
| Wireless Security | WPA2-Personal |
| IP Configuration | DHCP |
| Example Subnet | 192.168.1.0/24 |
| Example Default Gateway | 192.168.1.1 |
| Network Equipment | Wireless Router / Access Point |
| Diagnostic Tools | CMD and PowerShell |
| Administrative Tools | Device Manager and Settings |

---

## 🛠️ Tools & Commands Used

### Hardware Tools

- Windows 11 laptop
- Wireless router
- Wireless access point
- Ethernet patch cable
- Secondary laptop or smartphone
- USB wireless network adapter (optional)

### Software Tools

- Windows Settings
- Device Manager
- Command Prompt
- Windows PowerShell
- Windows Network Troubleshooter
- Windows Get Help
- Event Viewer
- Router management interface
- Windows Update

### Windows Networking Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Display basic IP configuration |
| `ipconfig /all` | Display detailed network configuration |
| `ipconfig /release` | Release DHCP-assigned IP address |
| `ipconfig /renew` | Request a new DHCP IP address |
| `ipconfig /flushdns` | Clear local DNS resolver cache |
| `ping 127.0.0.1` | Test the local TCP/IP stack |
| `ping 192.168.1.1` | Test default gateway connectivity |
| `ping 8.8.8.8` | Test external IP reachability |
| `nslookup microsoft.com` | Test DNS name resolution |
| `tracert 8.8.8.8` | Trace the network path |
| `netsh wlan show interfaces` | Display wireless interface status |
| `netsh wlan show networks` | Display available wireless networks |
| `netsh wlan show profiles` | Display saved wireless profiles |
| `netsh wlan show drivers` | Display wireless driver information |
| `ncpa.cpl` | Open Network Connections |
| `devmgmt.msc` | Open Device Manager |
| `services.msc` | Open Windows Services |
| `eventvwr.msc` | Open Event Viewer |

### PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-NetAdapter` | Display network adapter status |
| `Get-NetIPConfiguration` | Display TCP/IP configuration |
| `Get-NetConnectionProfile` | Display network connection profiles |
| `Get-Service WlanSvc` | Check WLAN AutoConfig service |
| `Restart-Service WlanSvc` | Restart WLAN AutoConfig service |
| `Test-NetConnection` | Perform network connectivity testing |
| `Resolve-DnsName microsoft.com` | Test DNS resolution |

---

## 🔧 Step-by-Step Walkthrough

### Step 1 — Identify the Problem and Verify Wi-Fi Status

Begin by gathering information from the end user.

- Determine when the issue started.
- Identify the displayed error message.
- Determine whether the device previously connected.
- Check whether other users are affected.
- Verify whether any recent updates were installed.
- Check wireless signal strength.

Navigate to:

**Settings > Network & internet > Wi-Fi**

Verify that:

- Wi-Fi is turned ON.
- Airplane mode is turned OFF.
- The correct wireless network is available.
- The device is within wireless coverage.

Press `Windows + A` to access Quick Settings.

**Expected initial finding:**

The wireless network is available, but the laptop
cannot establish a connection.

<p align="center">
  <img src="./Screenshots/01-wifi-not-connected.png"
       alt="Windows 11 Wi-Fi Connection Failure"
       width="100%">
</p>

---

### Step 2 — Perform Network Diagnostics and Restart the Wi-Fi Adapter

Open Command Prompt and run:

```cmd
ipconfig /all
netsh wlan show interfaces
netsh wlan show networks
```

Review the following information:

- Wireless adapter status
- Assigned IP address
- DHCP configuration
- Wireless network availability
- Signal strength, when connected
- Connection state

Open PowerShell:

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Get-Service WlanSvc
```

**Example findings:**

- Wireless adapter is detected.
- Wi-Fi radio is enabled.
- Media state is disconnected.
- Wireless connection has not been established.

<p align="center">
  <img src="./Screenshots/02-network-diagnostics.png"
       alt="Command Prompt and PowerShell Network Diagnostics"
       width="100%">
</p>

#### Restart the Wireless Adapter

1. Press `Windows + R`.
2. Enter `ncpa.cpl`.
3. Locate the Wi-Fi adapter.
4. Right-click the adapter.
5. Select Disable.
6. Wait several seconds.
7. Right-click and select Enable.
8. Attempt to reconnect.

Alternatively, open PowerShell as Administrator:

```powershell
Restart-NetAdapter -Name "Wi-Fi" -Confirm:$false
```

Verify the actual adapter name using `Get-NetAdapter`
before executing the command.

**Why this works:**

Restarting the wireless adapter can resolve minor
software issues and refresh the network connection.

**Note:** Restarting the adapter temporarily interrupts
network connectivity. Perform this locally or with
an alternative management connection.

---

### Step 3 — Forget the Saved Wireless Network

An outdated or corrupted wireless network profile
can prevent successful authentication.

Navigate to:

**Settings > Network & internet > Wi-Fi >
Manage known networks**

1. Locate `Home_WiFi`.
2. Select Forget.
3. Remove the saved wireless profile.
4. Return to the available wireless networks.

Alternatively, use Command Prompt:

```cmd
netsh wlan show profiles
```

Remove the affected wireless profile:

```cmd
netsh wlan delete profile name="Home_WiFi"
```

Only remove the intended network profile.
Do not remove organization-managed profiles
without authorization.

**Why this works:**

Removing a saved wireless profile clears old
network settings and authentication conflicts.

<p align="center">
  <img src="./Screenshots/03-forget-network.png"
       alt="Forget Wireless Network and Reconnect"
       width="100%">
</p>

---

### Step 4 — Reconnect Using the Correct Password

1. Open the Windows wireless network menu.
2. Select the correct network SSID.
3. Click Connect.
4. Enter the correct network security key.
5. Select Connect automatically if appropriate.
6. Verify successful authentication.

Check for:

- Incorrect passwords
- Capitalization errors
- Incorrect network SSID
- Changed wireless credentials
- Incompatible wireless security settings

**Why this works:**

Incorrect or outdated passwords are a common
cause of wireless authentication failures.

Never include actual wireless passwords
in public GitHub documentation.

If the connection is restored, proceed to
final verification. Otherwise, continue
troubleshooting.

---

### Step 5 — Restart the Wireless Router

If the issue persists, inspect the wireless router
or access point.

1. Verify the router has power.
2. Inspect the network connections.
3. Check the status indicator lights.
4. Determine whether other users are affected.
5. Obtain authorization before restarting.
6. Disconnect router power.
7. Wait approximately 30 seconds.
8. Reconnect the power.
9. Allow the router to fully initialize.
10. Attempt to reconnect the laptop.

**Why this works:**

Restarting a router can clear temporary software
errors and refresh network connections.

> In an enterprise or school environment, do not
> restart shared routers, switches, or access points
> without authorization from the network administrator.

Do not perform a factory reset as part of a
routine router restart.

---

### Step 6 — Update the Wireless Network Driver

An outdated, incompatible, or corrupted driver
can prevent wireless connectivity.

Press `Windows + R` and enter:

```cmd
devmgmt.msc
```

Navigate to:

**Device Manager > Network adapters**

1. Locate the wireless network adapter.
2. Check for warning indicators.
3. Right-click the wireless adapter.
4. Select Properties.
5. Review the Driver tab.
6. Record the current driver version.
7. Select Update driver.
8. Install an approved compatible driver
   if an update is necessary.
9. Restart the computer if required.

Review wireless driver information:

```cmd
netsh wlan show drivers
```

Use Windows Update or the computer manufacturer's
official support website to obtain compatible drivers.

An Ethernet connection or another computer may
be required to obtain the driver.

<p align="center">
  <img src="./Screenshots/04-wifi-adapter-driver.png"
       alt="Wireless Adapter and Driver Troubleshooting"
       width="100%">
</p>

**Why this works:**

Updating a faulty or outdated wireless driver
can improve network compatibility and stability.

---

### Step 7 — Test Another Device on the Same Wi-Fi

Connect a second laptop, smartphone, or tablet
to the same wireless network.

Determine whether the second device can:

- Detect the wireless network.
- Authenticate successfully.
- Obtain an IP address.
- Access the default gateway.
- Access the internet.

| Test Result | Possible Cause |
|---|---|
| Only one laptop fails | Device-specific issue |
| Multiple devices fail to connect | Router, AP, or authentication issue |
| Devices connect but have no internet | Router, DNS, or ISP issue |
| Device works on another Wi-Fi network | Original network configuration issue |
| Connection improves closer to router | Weak signal or interference |

**Why this works:**

Testing another device helps isolate the problem
to the endpoint or the wireless infrastructure.

---

### Step 8 — Run the Windows Network Troubleshooter

Navigate to:

**Settings > System > Troubleshoot >
Other troubleshooters**

Locate the Network and Internet troubleshooter
or use the Get Help application.

1. Start the network troubleshooting tool.
2. Allow Windows to perform diagnostics.
3. Review the detected problems.
4. Apply approved recommended fixes.
5. Restart the computer if necessary.
6. Test the wireless connection again.

<p align="center">
  <img src="./Screenshots/05-network-troubleshooter.png"
       alt="Windows Network Troubleshooter"
       width="100%">
</p>

**Why this works:**

Windows network diagnostics can identify common
adapter, configuration, and connectivity problems.

The troubleshooting interface may vary depending
on the installed Windows 11 version.

---

## 🌐 Advanced TCP/IP Troubleshooting

If Wi-Fi connects but internet access is unavailable,
perform additional network diagnostics.

### Check IP Address Configuration

```cmd
ipconfig /all
```

Verify:

- Valid IPv4 address
- Correct subnet mask
- Default gateway
- DHCP server
- DNS server

### Example Working Configuration

| Setting | Example Value |
|---|---|
| IPv4 Address | 192.168.1.103 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DHCP | Enabled |
| DNS Server | 192.168.1.1 |

An IP address beginning with `169.254`
may indicate a DHCP address assignment failure.

### Renew the DHCP Address

If the wireless connection is established but
the device cannot obtain a valid DHCP address,
run Command Prompt as Administrator:

```cmd
ipconfig /release "Wi-Fi"
ipconfig /renew "Wi-Fi"
```

### Clear the DNS Cache

```cmd
ipconfig /flushdns
```

Use this when troubleshooting suspected
DNS caching or name resolution problems.

---

## 🧪 Network Connectivity Verification

Perform the following tests in sequence.

### Test 1 — Local TCP/IP Stack

```cmd
ping 127.0.0.1
```

### Test 2 — Default Gateway

```cmd
ping 192.168.1.1
```

### Test 3 — External IP Connectivity

```cmd
ping 8.8.8.8
```

### Test 4 — DNS Resolution

```cmd
nslookup microsoft.com
```

### Test 5 — HTTPS Connectivity

```powershell
Test-NetConnection www.microsoft.com -Port 443
```

### Test 6 — Wireless Connection Status

```cmd
netsh wlan show interfaces
```

Verify that the wireless interface is connected
to the intended network.

Replace example IP addresses with the actual
addresses in your lab environment.

A failed ping does not necessarily mean a network
device is unreachable because ICMP may be blocked.

---

## ✅ Successful Wi-Fi Connection

The expected final result is a fully functional
wireless connection with verified internet access.

Verify that:

- Wi-Fi is enabled.
- Airplane mode is disabled.
- The correct SSID is connected.
- Wireless authentication is successful.
- A valid IP address is assigned.
- Default gateway connectivity is available.
- DNS resolution is functional.
- HTTPS connectivity is successful.
- Websites load correctly.
- Wireless connectivity remains stable.

<p align="center">
  <img src="./Screenshots/06-wifi-connected.png"
       alt="Successful Wi-Fi Connection and Internet Access"
       width="100%">
</p>

---

## 📋 Resolution Summary

### Example Simulated Lab Resolution

| Verification | Expected Result |
|---|---|
| Initial Issue | Unable to connect to Wi-Fi |
| Example Root Cause | Outdated saved wireless credentials |
| Wi-Fi Status | Enabled |
| Airplane Mode | Disabled |
| Wireless Adapter | Operational |
| Saved Network Profile | Removed and recreated |
| Wireless Authentication | Successful |
| DHCP Configuration | Verified |
| Default Gateway | Reachable |
| DNS Resolution | Passed |
| Internet Connectivity | Restored |
| Final Status | Operational |

### Example Corrective Action

The simulated troubleshooting scenario identifies
an outdated saved wireless network profile as
the cause of the connection failure.

The affected network profile is removed, and the
device reconnects using the correct wireless
network credentials.

Network functionality is then verified using
IP configuration, gateway testing, DNS resolution,
and HTTPS connectivity testing.

The remaining troubleshooting steps represent
conditional actions if the initial repair fails.

Actual lab findings and test results should replace
these simulated results after hands-on verification.

---

## ⚠️ Common Causes of Wi-Fi Connection Problems

| Common Cause | Recommended Corrective Action |
|---|---|
| Wi-Fi disabled | Enable Wi-Fi |
| Airplane mode enabled | Disable Airplane mode |
| Incorrect password | Verify wireless credentials |
| Corrupted network profile | Forget and reconnect |
| Router malfunction | Inspect and restart if authorized |
| Weak wireless signal | Move closer to access point |
| Outdated wireless driver | Install approved driver |
| DHCP failure | Troubleshoot address assignment |
| DNS failure | Verify DNS configuration |
| Wireless interference | Inspect wireless environment |
| MAC filtering or access controls | Contact network administrator |

---

## 🔄 Preventive Maintenance

- Keep wireless drivers updated.
- Keep Windows security updates current.
- Maintain approved router firmware.
- Monitor wireless signal strength.
- Position access points appropriately.
- Minimize wireless interference.
- Maintain accurate network documentation.
- Use approved wireless security settings.
- Monitor recurring connectivity problems.
- Document corrective actions.

---

## 🚨 Escalation Procedures

Escalate the issue to Level 2 or Level 3 support
if the connection cannot be restored.

Provide the following information:

- Device name and asset identification
- Operating system version
- Wireless adapter model
- Wireless driver version
- Affected network SSID
- Reported error messages
- IP configuration
- Diagnostic command results
- Number of affected users
- Troubleshooting steps performed
- Changes already attempted

Potential escalation areas include:

- Enterprise wireless authentication
- RADIUS or 802.1X authentication
- VLAN configuration
- DHCP server issues
- Firewall restrictions
- Access point failures
- Internet service provider outages

---

## 🎫 Example IT Support Ticket

| Field | Description |
|---|---|
| Ticket ID | INC-0006 |
| Category | Network Connectivity |
| Subcategory | Wireless Network |
| Priority | Medium (Single User Example) |
| Reported Issue | Laptop cannot connect to Wi-Fi |
| Operating System | Windows 11 Pro |
| Example Root Cause | Outdated wireless credentials |
| Corrective Action | Recreated wireless network profile |
| Verification | IP, gateway, DNS, and HTTPS tests |
| Expected Ticket Status | Resolved |

---

## 🎯 What This Demonstrates

This project demonstrates technical troubleshooting
skills applicable to IT Support, Desktop Support,
Help Desk, Network Support, and School Technology
Support environments.

### Technical Skills

- Windows 11 administration
- Wireless network troubleshooting
- Network adapter management
- TCP/IP configuration
- DHCP troubleshooting
- DNS troubleshooting
- Wireless authentication
- Device Manager administration
- Network driver management
- Command Prompt diagnostics
- PowerShell networking commands
- Router and access point troubleshooting
- Network connectivity verification

### Professional Skills

- Root cause analysis
- Systematic troubleshooting
- Attention to detail
- Customer service
- Technical documentation
- Incident management
- Corrective action
- Preventive maintenance
- Problem escalation
- Quality verification

---

## 📚 Lessons Learned

This lab reinforces the importance of following
a structured troubleshooting methodology.

Wireless connectivity problems can originate
from the endpoint, wireless network adapter,
authentication settings, router, access point,
DHCP server, DNS server, or internet service.

Testing one component at a time helps isolate
the root cause without making unnecessary changes.

Verifying the resolution and documenting the
results are essential to reliable IT support.

---

## 👨‍💻 Author

**Tbrownexcel**

IT Support | Desktop Support | Help Desk |
Networking | Hardware Troubleshooting |
Data Center Fundamentals | Quality Assurance

[Visit My GitHub Profile](https://github.com/tbrownexcel)

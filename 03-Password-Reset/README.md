
# 🔐 Password Reset - IT Support Lab

## 📋 Project Overview

This hands-on IT Support lab demonstrates
Windows local user account management,
password reset procedures, login troubleshooting,
and successful account recovery.

## 🎯 Scenario

A user contacts the Help Desk and reports:

"I cannot log in to my computer because
I forgot my password."

As the IT Support Technician, my responsibility
is to verify the user's identity, reset the
password using authorized administrator
privileges, and confirm successful login.

## 🛠️ Tools and Technologies

- Windows 11 Enterprise
- Oracle VirtualBox
- Computer Management
- Local Users and Groups
- Command Prompt
- PowerShell
- Windows User Authentication

## 🎯 Lab Objectives

- Create a standard local user account.
- Simulate a failed login attempt.
- Verify the affected user account.
- Access Computer Management.
- Reset the user's password.
- Require a password change at next login.
- Verify successful user authentication.
- Document the incident resolution.

## 🔍 Troubleshooting Procedures

### Step 1 - Identify the Login Problem

Verify the reported authentication issue.

### Step 2 - Verify User Identity

Confirm the user's identity according to
established security procedures.

### Step 3 - Open Computer Management

Press Windows + R and enter:

`compmgmt.msc`

### Step 4 - Locate the User Account

Navigate to:

System Tools > Local Users and Groups > Users

### Step 5 - Reset the Password

Right-click the authorized test user account
and select Set Password.

### Step 6 - Verify Successful Login

Sign in using the temporary password and
change it when prompted.


## 📸 Screenshots

### 1. Failed Login Attempt

Simulated a user reporting an incorrect password.

![Failed Login](Screenshots/04-failed-login.png)

---

### 2. Administrator Password Reset

Performed an authorized password reset using
Computer Management and Local Users and Groups.

![Password Reset](Screenshots/reset%20password.png)


✅ Completed - Password reset and successful
user authentication verified.

### Final Verification

Command: `whoami`

Result: `client01\labuser`

The user successfully regained access to
the Windows 11 workstation after an
administrator-assisted password reset
and mandatory password change.

---

### 3. Mandatory Password Change

Verified that the user was required to change
the temporary password before signing in.

![Password Change Prompt](Screenshots/IT%20Support%20again.png)

---

## 💼 Technical Skills Demonstrated

- Windows User Account Administration
- Password Reset Procedures
- Authentication Troubleshooting
- Access Control
- Help Desk Support
- Security Best Practices
- Incident Resolution
- Technical Documentation

## 🏁 Project Status

In Progress

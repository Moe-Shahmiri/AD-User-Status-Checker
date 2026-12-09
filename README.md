# AD Explorer — Active Directory User Account Audit (GUI)

## Overview
A lightweight PowerShell Windows Forms GUI utility designed for IT Support and Systems Administrators to quickly audit user account statuses in Active Directory without clicking through multiple ADUC tabs.

## Key Features
* **Clean Graphical Interface (GUI):** Built with `System.Windows.Forms` for fast, point-and-click lookups.
* **Account & Security Status:** Instantly checks if an account is **Enabled / Disabled** or **Locked Out**.
* **Password Diagnostics:** Computes real-time password expiration dates (`msDS-UserPasswordExpiryTimeComputed`), last password set time, and bad password attempt counts.
* **Group Membership Parser:** Cleanly extracts and lists Security Group Common Names (`CN`) from Distinguished Names (`DN`).
* **One-Click Ticket Export:** Includes a **Copy to Clipboard** button to paste formatted audit results directly into ITSM tickets.

## Prerequisites & Usage
1. Windows machine with the `ActiveDirectory` PowerShell module installed (RSAT).
2. Run `.\Get-ADUserStatus.ps1` in PowerShell, enter the target `SamAccountName`, and press **Enter** or click **START**.

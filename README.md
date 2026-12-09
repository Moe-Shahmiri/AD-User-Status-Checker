# Active Directory User Status & Health Checker

## Overview
A lightweight PowerShell utility designed for IT Support and Systems Administrators to quickly audit user account statuses in Active Directory without clicking through multiple ADUC tabs.

## Key Features
* Checks if an account is **Enabled / Disabled** or **Locked Out**.
* Displays **Last Logon Date**, **Password Last Set**, and **Password Expiration Status**.
* Lists active Security Group memberships for rapid access troubleshooting.
* Built using AI-assisted scripting to standardize L1/L2 support diagnostics.

## Usage
1. Ensure the `ActiveDirectory` PowerShell module is installed (RSAT).
2. Run the script and enter the target `SamAccountName` (e.g., `jdoe`).

> **Note:** All domain names and sample outputs in this repository use sanitized lab placeholders (`corp.local`).

# 🖨️ Print
``Installing a printer driver``

``IP port configuration``

``Adding a new printer``

# ✉️ Scan
## 📁 Folder
> :memo: **Note:** If the folder below already exists, it will not be overwritten.

``Creating a folder in C:\Scans``

## 👤 User
> :warning: **Warning:** If the user below already exists, the scan cannot be set up. You will need to delete this user first.

``Creating a user named "Scan"``

## 🧱 Firewall
``Create a firewall rule to allow incoming traffic on ports 139 and 445.`` 

``ALOW IN TCP ON 139,445 FROM ALL``

## 📓 Registry
``Creation of a registry key to remove the “Scan” user from the list on the WinLogon interface`` 

``SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList``
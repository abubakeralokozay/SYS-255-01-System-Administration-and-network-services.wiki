Step 1: Creating the Organizational Unit (OU) Structure
Open Active Directory Users and Computers on AD01.
Right-click the domain (yourname.local) and select New > Organizational Unit.
Name the OU SYS255 and click OK.
Right-click SYS255 and create three sub-OUs:
Accounts
Computers
Groups
Step 2: Creating Users and Groups
Navigate to SYS255\Accounts.
Create users:
Right-click Accounts > New > User.
Create users Alice, Bob, and Charlie.
Set a password and uncheck "User must change password at next login".
Navigate to SYS255\Computers:
Move WKS01 from yourname.local\Computers to SYS255\Computers.
Navigate to SYS255\Groups:
Create a Global Security Group named custom-desktop.
Add Alice and Bob as members (not Charlie).
Step 3: Creating a User Group Policy
Open Group Policy Management on AD01.
Right-click SYS255 and select Create a GPO in this domain, and Link it here.
Name the GPO sys255-desktop and click OK.
Right-click sys255-desktop and select Edit.
Configure Security Filtering:
Add custom-desktop to Security Filtering.
Remove Authenticated Users.
Add Domain Computers.
Under Delegation > Advanced, uncheck Apply Group Policy for Authenticated Users and select Deny.
Step 3.1: Removing the Recycle Bin
Navigate to:
pgsql
Copy
Edit
User Configuration > Administrative Templates > Desktop
Locate Remove Recycle Bin icon from desktop.
Right-click and select Edit.
Select Enabled, click Apply, then OK.
Close Group Policy Editor.
Verification (Deliverable 1)
Log in to WKS01 as Alice.
Confirm that the Recycle Bin is not on the desktop.
Open Command Prompt and run:
powershell
Copy
Edit
gpresult /r
Take a screenshot showing:
VM name
Missing Recycle Bin
gpresult /r output
Step 4: Creating a Computer Group Policy
In Group Policy Management, right-click SYS255\Computers.
Select Create a GPO in this domain, and Link it here.
Name it DisableLastLogin and click OK.
Right-click DisableLastLogin and select Edit.
Step 4.1: Disabling Last Login
Navigate to:
pgsql
Copy
Edit
Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options
Locate Interactive logon: Do not display last user name.
Right-click, select Edit, and choose Enabled.
Click Apply > OK.
Close Group Policy Editor.
Security Filtering
Under Security Filtering, remove Authenticated Users.
Add Domain Computers.
Verification (Deliverable 2)
On WKS01, open an elevated Command Prompt (Run as Administrator).
Run:
powershell
Copy
Edit
gpupdate /force
gpresult /scope computer /r
Take a screenshot showing the DisableLastLogin policy is applied.
Step 5: Confirming Login Screen Change
Verification (Deliverable 3)
Sign out of WKS01.
The login screen should not display the last logged-in user.
Take a screenshot showing the change.
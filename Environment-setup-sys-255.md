First, we started with setting up vcenters and configuring all the resources needed which I will go into more in deep below to explain each step.
1. set up the vcenter,
2. practiced how to take snapshots and revert to where we took the snapshot.
3. also familiarized with vcenter.

The [PfSense](https://www.pfsense.org/) firewall will provide routing services between a Local Area Network and Wide Area Network in your VSphere environment.<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4d16c226-7fff-ee7a-d3bf-1708c7fe8440"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Power on your fw01 VM and Open a VM Console</span></h3><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Find the menu items or icons that allow you to first power on, and then open a web console to your firewall virtual machine.</span></p><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Your console should now look similar to the following after power on and login:</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:249px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdWGeJQdsUs0rWIDK4KI0LfXSUXXW63eQKIhLM6ocLcYLR2ddaCk0v_qUeXX2VoIeBCRD-nza26xYnhjHR9S6XV1n8H_WzboAsQod3ZVeba3He6NOeEmN7r06qlHwpex3E2lU09QunlWBHnAuAHxwbukCU?key=ZdtW5HGEFUpzzVNyYY9MsA" width="624" height="249" style="margin-left:0px;margin-top:0px;" /></span></span></p><div dir="ltr" style="margin-left:0pt;" align="left">
💡The default username and password for pfsense is listed in Default Passwords on our Home Page
--


</div><br /></b><!--EndFragment-->
</body>
</html>
Step 2: Set interface IP address
The first interface em0 will be assigned to an WAN address that is documented in the course Network Assignments in Canvas. This interface represents the outside of your network.  Make sure to use your assigned IP address instead of the instructor IP address shown in the following screenshots.
Select 2 to Set interface IP Address
Select 1 again to pick the WAN interface
Do not use DHCP for the WAN IPv4 address
You are using a 24 bit subnet mask
For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
We will not be using IPv6, respond no when asked about DHCP.
Press <ENTER> to bypass IPv6 configuration
When asked about HTTP for the GUI, respond no (we want to use secure https)
Select 2 again to configure the other Interface's IP Address
Select 2 to pick the LAN interface
We are not using DHCP
Your LAN IP Address is 10.0.5.2.  This is the same for every student.
You are using a 24 bit subnet mask
You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
No DHCP
Press <ENTER> to bypass IPv6 configuration
Do not enable a LAN DHCP Server
Do not revert to HTTP


I have configured the wan and LAN by assigning IP addresses.
After that run the workstation and create an admin user. you can create an admin user by going to 'lusrmgr.com' 

```powershell
Open File Explorer
Right-click on “This PC”
Click “Properties”
Click on “Change Settings”
Click “Change” next to “To rename this computer…”
Then type: wks01-yourfirstname
Check “firstname” to your real first name.
 you should be able to access the admin user.
```
Then connect the VM to the internet by setting up the Internet Protocol Version 4- properties
* Control Panel
* Network and sharing
* Ethernet0
* Properties

Ip Address  10.0.5.100
subnet mask 255.255.255.0
Default Gateway 10.0.5.2
preferred DNS server 10.0.5.2

fw01 gui configuration
You may have noticed that your Windows 10 system is not connected to the internet, so we will need to adjust our firewall (fw01) to make this happen.  Navigate to fw01's IP LAN IP address (bypass any certificate warning).

The following are screens where you need to change the default.
Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN
System Wizard: General Information
Hostname: fw1-yourfirstname
Domain: yourfirstname.local
Primary DNS: 8.8.8.8
Secondary DNS: 1.1.1.1
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
System / User Manager:  Set Root Password
Up to you. If you set it, then you need to remember it!








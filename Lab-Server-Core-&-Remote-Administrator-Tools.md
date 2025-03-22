Current Machines: 

* Domain: aalokozay.local
* Dimain Admin: aalokozay-adm
* ad02-aalokozay
ad-assessment2-SYS-255-03-aalokozay
10.0.5.6/24

**Procedure of Week 7 Lab: Server Core and File Services ******
**Configuring the File server with CLI and AD's Server Manager**

Upon turning on the File server for the first time, this will appear:


![275112310-1921f9ed-a1d5-4e23-b5c1-629ae783e28d](https://github.com/user-attachments/assets/0145b02e-4262-426e-ada5-212347cb4c20)
 
Choose okay and set the administrator's password. This I> > s the local admin account.


![275113156-dd837474-8b84-428f-88ed-e95f74e392db](https://github.com/user-attachments/assets/67938077-323b-467b-ba3b-3bb06f79bf94)





* Use the sconfig 
> This will pull up the server configuration window
> Choose option 1 to change the domain to aalokozay.local
> Choose option 2 to change the computer name to FS01-aalokozay
> Choose option 8 to change the following network settings accordingly: Ip address, subnet mask, default gateways, DNS server
> After choosing 8, you must select the correct network adapter to edit.



![275116878-7c7d803b-30b3-44c4-910d-47dd5e73db8d](https://github.com/user-attachments/assets/5e2dcf20-85fb-4e52-a43d-7423475bd49e)

* After joining the domain, you can log in as the domain admin
* Hit ESC to sign in as a different user.
* If this does not work, review your configurations.

Active Directory > Server Manager > Manage > Add Roles and Features
Use defaults and go right to the features section
Add the services above
Similar process for adding the ADDS Roles and Features:


![275120975-e54ee24f-a8b3-4b71-9175-0eb0f4c1e3c3](https://github.com/user-attachments/assets/b8776e21-87c1-438c-b873-b164fdd1c018)



![275120948-4d49bfe9-9130-4016-8bfd-a483434d65d5](https://github.com/user-attachments/assets/2ec14cce-ba8d-4281-bac5-cfa5b6fa0cfb)




Right click on All Servers > Add Servers > type "fs" and click "find now" > select the file server hostname > After completion, the all servers category should appear like the second image




### Creating a Share on the File Server with Authorized User/Groups


# * Open "Active Directory Users and Computers" in the tools section of the server manager on adds01-aalokozay

* Click on aalokozay.local > right click> organizational unit> name it SYS255

* Click on sys255> right click > new > organizational unit ( creat one for groups, accounts and computers)

* Create users: BOB, alic 
* Creat group: Sales-Users and add alice

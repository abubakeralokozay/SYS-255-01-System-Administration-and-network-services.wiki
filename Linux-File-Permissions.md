In Linux, groups allow multiple users to share access to files or directories.
To create a new group, I used:

sudo groupadd Marketing
sudo groupadd Management

👤 Creating Users

I created the users with the useradd command:

sudo useradd Alice
sudo useradd Bob
sudo useradd Charlie
sudo useradd Fred

👥 Adding Users to Groups

I added each user to the appropriate group using usermod -aG (append to groups):

Alice → Management

Bob, Charlie → Marketing

sudo usermod -aG Management Alice
sudo usermod -aG Marketing Bob
sudo usermod -aG Marketing Charlie

📂 Creating and Securing Directories

I created two top-level directories:

sudo mkdir /marketing
sudo mkdir /management


I then set the group ownership and applied permissions:

sudo chown :Marketing /marketing
sudo chown :Management /management

sudo chmod 770 /marketing
sudo chmod 770 /management


770 = full access for owner & group, no access for others.

This ensures only group members can access their directories.

📄 Creating and Securing Files
Marketing File
sudo touch /marketing/newproducts.txt
sudo chown Fred:Marketing /marketing/newproducts.txt
sudo chmod 640 /marketing/newproducts.txt


Fred is the owner → read & write

Marketing group (Bob & Charlie) → read only

Others → no access

Management File
sudo touch /management/bobreview.txt
sudo chown Alice:Management /management/bobreview.txt
sudo chmod 640 /management/bobreview.txt


Alice is the owner → read & write

Management group → read only

Others → no access

🔍 Verifying Permissions

To confirm my setup, I listed directories and files with:

ls -ld /marketing
ls -l /marketing
ls -ld /management
ls -l /management

Example Output:
drwxrwx--- 2 root Marketing   4096 Sep 27 10:00 /marketing
-rw-r----- 1 Fred Marketing      0 Sep 27 10:01 newproducts.txt

drwxrwx--- 2 root Management  4096 Sep 27 10:00 /management
-rw-r----- 1 Alice Management     0 Sep 27 10:02 bobreview.txt

📌 Key Takeaways

Users own files; groups allow controlled sharing.

chmod manages rwx (read, write, execute) permissions for user/group/others.

chown changes ownership of files/directories.

usermod -aG safely adds a user to a group.

Permissions can enforce separation between departments (Marketing vs. Management).
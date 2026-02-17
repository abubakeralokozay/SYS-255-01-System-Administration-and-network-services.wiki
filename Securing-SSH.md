Securing SSH by Disabling Root Login on Rocky Linux

Remote root login is insecure because attackers already know the username “root”. This allows brute-force attacks against the system. A security best practice is to disable remote root login and require administrators to authenticate with a normal account and escalate privileges using sudo.

Steps Performed

Edited SSH configuration file:
nano /etc/ssh/sshd_config
 then modify: Permit Root Login = no
then systemctl restart sshd

try loging in as root and it will fail, then login without root and run the command below

journalctl -u sshd | grep "failed"
Difference Between Logs

/var/log/btmp

Stores failed login attempts

Binary file

Viewed with lastb

Authentication failures only

journalctl -u sshd

Systemd service logs for SSH daemon

Includes authentication attempts, service messages, and configuration events

More detailed and modern logging method

 
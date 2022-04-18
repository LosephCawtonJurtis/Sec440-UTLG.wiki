Configuring Log1
The following instructions will detail the installation and configuration of the logging system. It will consist of 6 notable sections as follows:
Installing the Operating System
Configure TCP/IP Properties
Reconfigure DNS
Configure Rsyslog
Installing Splunk
Snapshot Configuration
Install the Operating System on log1
Configure your physical machine or VM to the system specifications you desire
At least two cores and two gigabytes of RAM is recommended for Ubuntu 20.04 LTS machines
Start the Log Machine with the .iso or disk installer inserted
Use the arrow keys to navigate the installation media, press enter to confirm a selection
Select language relevant to you and then select Done
Select the keyboard layout relevant to you and then select Done
The server installation media will then prompt you to configure your network interfaces
We will configure the network interfaces later, select Continue without network
Select the default values with Done for all additional items
Select Continue when prompted regarding overwriting the drive
Assign Domain Controller a hostname
In this case the hostname will be log1
Create a new user for Domain Controller
In this case the user will be: champuser
And the password will be: Ch@mpl@1n!21
Proceed by selecting the default values with Done for the remaining items in the installation media
Do not install any featured server snaps
Select Reboot Now to complete operating system installation on Firewall
Configure TCP/IP Properties
Make note of the names of your network interfaces
Run the command ls /sys/class/net to display them
Use nano or vim to edit the local netplan file, yours may have a different name
sudo nano /etc/netplan/00-installer-config.yaml
Add the following lines to the netplan file so that it looks similar:

Save and exit the modified netplan file
Enter the command sudo netplan apply to implement your changes
Use the command ping 192.168.100.1 -c 4 to test connectivity
Reconfigure DNS
Return to the Files /etc/bind/db.college.com and /etc/bind/db.192 and make the following edits:

In /etc/bind/db.college.com:


In /etc/bind/db.192:


This will append the necessary A and PTR records to the dns lists now just enter:
systemctl restart bind9
And ensure that it’s running with 
systemctl status bind9
Configure Rsyslog
Install, Start, Enable Rsyslog:
sudo apt-get install rsyslog -y

systemctl start rsyslog
systemctl enable rsyslog




Snapshot the Configuration
Preserving a functional state of the machine is important in case changes are made accidently. This can be done using VMWare’s snapshot functionality or other software packages for hardware labs.
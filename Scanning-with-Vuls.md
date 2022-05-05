## Configuring Vuls

The following instructions will detail the installation and configuration of the scanning system as well as connection the targets. It will consist of 6 notable sections as follows:
1. Installing Vuls Prerequisites
2. Installing Vuls
3. configure ssh keys 
4. configure target hosts
5. testing
6. Snapshot Configuration

## Installing Vuls Prerequs and Vuls
From with in App1 you will need to install SQLight and Go this can be done with

`apt-get install sqlite3 git debian-goodies gcc make wget -y`

and then to acquire Go

`wget https://dl.google.com/go/go1.13.linux-amd64.tar.gz`

next extract the downloaded file with

`tar -C /usr/local -xzf go1.13.linux-amd64.tar.gz`

Before continuing environmental variables must be instantiated

`vim /etc/profile`  
`export GOPATH=$HOME/go`  
`export PATH=$PATH:/usr/local/go/bin`  

after saving reload environment variables

`source /etc/profile`

setting up Go's directory structure can be done with:

`mkdir /root/go`  
`mkdir -p $GOPATH/src/github.com/kotakanbe`

This completes the intial setup for Go and SQLite, now the system needs to be able to access the National Vulnerabilites Database through Go you can setup an auto fetch system using the following commands

`cd $GOPATH/src/github.com/kotakanbe`  
`git clone https://github.com/kotakanbe/go-cve-dictionary.git`

and then 

`cd go-cve-dictionary`  
`make install`  

after thats complete you'll have to copy the go-cve-dictionary binary to the local bin directory

`cp $GOPATH/bin/go-cve-dictionary /usr/local/bin/`  

go-cve-dictionary also requires log and data directories to store results

`mkdir /var/log/vuls`  
`mkdir /usr/share/vuls-data`  
`chmod 700 /var/log/vuls`  

next you'll have to fetch all of the NVD data required by Vuls this can be done with

`go-cve-dictionary -fetch nvd`

This will fetch every year's sum of vulnerability data since 2002.  
One of the last steps before finally installing Vuls proper is to Install and setup gocal-dictionary for building a local copy of the Open Vulnerability Assessment Language using the vulnerability data that you just acquired. Download the goval-dictionary package from git with

`cd $GOPATH/src/github.com/kotakanbe`  
`git clone https://github.com/kotakanbe/goval-dictionary.git`  

and then install it with

`cd goval-dictionary`  
`make install`  

fetch OVAL data

`goval-dictionary fetch-ubuntu -dbpath=/usr/share/vuls-data/oval.sqlite3 18`  

After this step is completed you're Finally ready to Install Vuls

## Install Vuls

Download Vuls source

`mkdir -p $GOPATH/src/github.com/future-architect`  
`cd $GOPATH/src/github.com/future-architect`  
`git clone https://github.com/future-architect/vuls.git`  

Install Vuls

`cd Vuls`  
`make install`  

like earlier with Go, copy the Vuls binary to the local/bin directory

`cp $GOPATH/bin/vuls /usr/local/bin/`

and create the Vuls configuration file in `usr/share/vuls-data`

`cd /usr/share/vuls-data`  
`vim config.toml`

make sure the config resembles what is shown below:  
![](https://user-images.githubusercontent.com/54682392/166652695-2d67977a-cd16-46c3-b060-f56e0162802d.png)

save and close the file and from within the `vuls-data` directory run

`vuls configtest`





## Configure TCP/IP Properties
1. Make note of the names of your network interfaces
     * Run the command `ls /sys/class/net` to display them
2. Use nano or vim to edit the local netplan file, yours may have a different name
     * `sudo nano /etc/netplan/00-installer-config.yaml`
3. Add the following lines to the netplan file so that it looks similar:  
![](https://user-images.githubusercontent.com/54682392/166125751-5d2901b8-c663-42c6-8036-1cff6ad15f06.png)
4. Save and exit the modified netplan file
5. Enter the command `sudo netplan apply` to implement your changes
6. Use the command `ping 192.168.100.1 -c 4` to test connectivity

## Reconfigure DNS
Return to the Files `/etc/bind/db.college.com` and `/etc/bind/db.192` and make the following edits:

In `/etc/bind/db.college.com`:  

![](https://user-images.githubusercontent.com/54682392/166125760-92b0e772-5ad7-4005-a054-f98e7a065d59.png)  
In `/etc/bind/db.192`:  

![](https://user-images.githubusercontent.com/54682392/166125763-937c2c5e-0c4d-48cb-9961-85830129484d.png)  
This will append the necessary A and PTR records to the dns lists now just enter:  
`systemctl restart bind9`  
And ensure that it’s running with   
`systemctl status bind9`

## Configure Rsyslog  
Install, Start, Enable Rsyslog:  
`sudo apt-get install rsyslog -y`

`systemctl start rsyslog`  
`systemctl enable rsyslog`  

Edit the rsyslog config at with:   
`Vim /etc/rsyslog.conf`

Uncomment the following lines  

`# provides UDP syslog reception`  
`module(load="imudp")`  
`input(type="imudp" port="514")`  

`# provides TCP syslog reception`  
`module(load="imtcp")`  
`input(type="imtcp" port="514")`   

Next append the following lines to the bottom of the document:  
`$template RemInputLogs, "/var/log/remotelogs/%FROMHOST-IP%/%PROGRAMNAME%.log"`  
`*.* ?RemInputLogs`

Finally restart and check rsyslog with:  
`systemctl restart rsyslog`  
`systemctl status rsyslog`  

Should return with a description of the process running and text reading “Active” in green.

## Configure Rsyslog Clients
On the systems you wish to receive logs from install rsyslog with:  

`sudo apt-get install rsyslog`  

Then edit the config with:

`vim /etc/rsyslog.conf`  
Append these lines to the bottom of the document:  
![](https://user-images.githubusercontent.com/54682392/166125773-c83e1cca-3796-4586-a0d2-1a6b0268f638.png)

Replacing the ip with that of your log server  
And finally restart rsyslog   

This step can be repeated on as many clients as you want to receive logs from.

## Configure Splunk on Log1
On log1 wget the free version of splunk:

`wget -O splunk-8.2.1-ddff1c41e5cf-linux-2.6-amd64.deb 'https://www.splunk.com/page/download_track?file=8.2.1/linux/splunk-8.2.1-ddff1c41e5cf-linux-2.6-amd64.deb&ac=&wget=true&name=wget&platform=Linux&architecture=x86_64&version=8.2.1&product=splunk&typed=release'`

Next install splunk

`Sudo apt install ./splunk-*-amd64.deb`

Next enable booting at start up and configure splunk credentials

`sudo /opt/splunk/bin/splunk enable boot-start`

Now since splunk relays over port 8000 to connect to the web interface from your client machine you will have to open that port on log1’s firewall, do this with:

`Sudo ufw allow 8000`

Now navigate to the ipaddress or domain name of your log1 machine and append :8000 to the end of it to access the splunk web interface. Upon entering the credentials you setup you will now be able to add all of your rsyslog  directories as data import points and navigate the logs you generate with splunk

## Add data from Rsyslog to Splunk

From with in splunk navigate to the dashboard and search for the `Add data` button.  
![](https://user-images.githubusercontent.com/54682392/166296935-abe7c8c7-7e81-46e5-9bb1-8fdddfaaff89.png)  
now select `monitor`  
![](https://user-images.githubusercontent.com/54682392/166297015-d5b443f5-f1b6-4223-a92e-009e79753d9a.png)  
here you'll find an option that says `Files & Directories`  
![](https://user-images.githubusercontent.com/54682392/166297071-c9c407b3-dbb7-4c16-a782-e432ce995ded.png)  
navigate to your Rsyslog log directories and add them to splunk's input list. Upon adding all of the necessary directories you should now be able to navigate the logs you're currently generating using Splunk  

##  Snapshot the Configuration
Preserving a functional state of the machine is important in case changes are made accidently. This can be done using VMWare’s snapshot functionality or other software packages for hardware labs.

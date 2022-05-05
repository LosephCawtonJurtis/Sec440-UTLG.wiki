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

The output you recieve should look similar to what is found below  
![](https://user-images.githubusercontent.com/54682392/166844500-baa37bc4-ebd3-4ae8-8bdb-d88a16512e98.png)  

the above minus the messages about champuser this was a testing target I had set up while verifying everything was working. As long as no errors are displayed you should be good to continue. Assuming no errors were displayed you're now ready to run your first scan to do so enter the command below:

`vuls scan`  

this command by default will scan every target listed in your config.toml file. If you'd only like to scan a selection of targets append their names to the end of the command so to just scan localhost(the target we already defined) the command would look like `vuls scan localhost` Now having completed your first scan it's time to start adding targets to the vuls config file but first we have to configure SSH keys on each of the targets as Vuls does not have the ability to authenticate using passwords.





## Configure SSH keys

On app1 generate your ssh keys

`ssh-keygen -t rsa`  

Take not of the `id_rsa.pub` file that is generated with in the `/.ssh` directory, this is your public key and will have to be forwarded to each of the hosts you want Vuls to scan.  

Now on each Remote host:

`mkdir ~/.ssh`  
`chmod 700 ~/.ssh`  
`touch ~/.ssh/authorized_keys`  
`chmod 600 ~/.ssh/authorized_keys`  
`vim ~/.ssh/authorized_keys`  

This creates the authorized keys folder that each target will use to authenticate the scanning machine(app1) during the scan. Now send the `id_rsa.pub` file to the target machine and copy it's contents into the `authorized_keys` document 

`scp id_rsa.pub champuser@192.168.100.10:` <from scanning machine(app1)
`cat id_rsa.pub > ~/.ssh/authorized_keys`  <from target machine

next before you do anything else the targets must be added to the `~/.ssh/known_hosts` directory on your scanning machine. This can be done by simply sshing into each target and authenticating using the generated sshe

`ssh champuser@192.168.100.10 -i ~/.ssh/id_rsa`

## Configure Target Hosts

Return to `/usr/share/vuls_data/config.toml` and append it to look like this:  
![](https://user-images.githubusercontent.com/54682392/166655438-8fe637d6-e553-4246-9c91-f37b71889dca.png)  

now save an exit the file and test the configuration

`vuls configtest`

The output should look like this:  
![](https://user-images.githubusercontent.com/54682392/166850902-8b2f9ec3-730a-4e49-89ae-12b0e8c378de.png)  

now run the scan
`vuls scan`

Compare the output to what is shown below and if everything matches then you have successfully set up your first vulnerability scan. To add more targets in your network append their information to the config in the same way and repeat for as many machines as needed.  
![](https://user-images.githubusercontent.com/54682392/166850857-9288da39-e506-466d-a70b-405ca617f6d2.png)

_`useful tip: you can force vuls to use your ssh config settings in the event that something goes wrong with the default settings`_  

##  Snapshot the Configuration
Preserving a functional state of the machine is important in case changes are made accidently. This can be done using VMWare’s snapshot functionality or other software packages for hardware labs.

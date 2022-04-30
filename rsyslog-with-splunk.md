## Configuring Log1

The following instructions will detail the installation and configuration of the logging system. It will consist of 6 notable sections as follows:
1. Installing the Operating System
2. Configure TCP/IP Properties
3. Reconfigure DNS
4. Configure Rsyslog
5. Installing Splunk
6. Snapshot Configuration

## Install the Operating System on log1
1. Configure your physical machine or VM to the system specifications you desire
     * At least two cores and two gigabytes of RAM is recommended for Ubuntu 20.04 LTS machines
2. Start the Log Machine with the .iso or disk installer inserted
     * Use the arrow keys to navigate the installation media, press enter to confirm a selection
3. Select language relevant to you and then select `Done`
4. Select the keyboard layout relevant to you and then select `Done`
5. The server installation media will then prompt you to configure your network interfaces
     * We will configure the network interfaces later, select `Continue without network`
6. Select the default values with Done for all additional items
7. Select `Continue` when prompted regarding overwriting the drive
8. Assign Domain Controller a hostname
     * In this case the hostname will be `log1`
9. Create a new user for Domain Controller
     * In this case the user will be: `champuser`
     * And the password will be: `Ch@mpl@1n!21`
10. Proceed by selecting the default values with `Done` for the remaining items in the installation media
     * Do not install any featured server snaps
11. Select `Reboot Now` to complete operating system installation on Firewall



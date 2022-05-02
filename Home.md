### Project purpose:
Follow along setup guides created by Ethan Allis to create testing systems before utilizing them to create verbose documentation on setting up different security tools. We've each taken one guide and upon completion of the initial setup will be outputting one tool setup document a week.

[[Ubuntu TLG]]

for i in `seq 2002 $(date +"%Y")``; do go-cve-dictionary fetchnvd -dbpath /usr/share/vuls-data/cve.sqlite3 -years $i; done

https://www.howtoforge.com/how-to-install-and-use-vuls-vulnerability-scanner-on-ubuntu/
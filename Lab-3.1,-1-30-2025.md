In this lab I learned how to interpret both ARP requests and replies. I documented what kind of information is stored in both of these types of communication between systems as well. I also learned how to clear the ARP cache in both Windows and Linux. Installing Wireshark on a personal device is something I have already done. If I wanted to capture ARP traffic I would just have to open up an administrator command prompt and do the same steps as those I did in this lab.  \
Commands To Remember:  \
ping  \
arp -d, Clears the ARP Cache (Windows)  \
arp -d, Clears an individual IP from Cache (Linux)  \
ip -s -s neigh flush all, Clears the full Cache (Linux)
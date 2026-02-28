In this lab, I used wireshark and network diagnostic tools to analyze a ping to www.timeslive.co.za to identify the source and destination MAC addresses, and determine the resolved IP (23.221.227.167)

useful commands were, 
ping (ip address/site link)
ipconfig/all

one problem I faced was understanding why the MAC address didn't match a physical router interface, after reviewing the MAC address 00:00:5e:00:01:cc and a small google search as to why it looked this way, i figured out that it was a virtual MAC address belonging to a VRRP which explains why the source MAC remained the same for my device's NIC address while destination MAC reflected the virtual gateway.
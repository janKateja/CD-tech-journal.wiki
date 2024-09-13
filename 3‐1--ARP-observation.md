ARPservation as it were 
pinged around to get the lay of the land and then tried to use ARP commands.

< ifconfig > is just < ipconfig > for Linux. <traceroute> seems useful but I'm still not super clear on how to use it.

Neither windows machine (physical or virtual) responds to pings from anywhere.  Ping or otherwise seek Kali instead.

< arp -d > supposedly dumps ARPcache, but it has seemingly never worked. what has responded if nothing else is < arp -s -s neigh flush all >. does dumping arp then prompt the computer in question to subsequently seek out the computers on it's network? or is that what happens if you ping something after having dumped your ARP.
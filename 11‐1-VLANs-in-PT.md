using a prepared PT file, we divide up computers in separate physical locations by grouping them into Virtual LANs (or VLANs) and using trunk connections to join each separate location while keeping each VLAN digitally isolated from the others.

each VLAN needs both a number and a name, it's easy to forget one, but they're simple enough to sort out past that.
Crossover cable is also how you connect Trunk VLAN connections.  it isn't just for direct end device to router connections.

I had no trouble with this lab this time, but it seems like it would be easy to mix up connection from one PC to the next for connections from one PC passing visually behind another PC on it's way to the router.

creating the VLAN is a matter of setting first the number you want to name as a VLAN than the name for that VLAN

the switchport mode of any one port is how you set up one port to either be an access port for an end device or a trunk port for VLAN reach and extension.
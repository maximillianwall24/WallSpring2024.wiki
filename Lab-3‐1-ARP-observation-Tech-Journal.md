In this Lab we used wireshark to capture ARP requests mainly with pinging our default gateway, and then also pinging another students VM. 

ARP -d : clears the ARP cache (windows)

ip -s -s neigh flush all : from what I can find this clears the ARP cache on linux 

The way to clear your cache in Linux is a bit more complicated than the way in windows 

The two spots where I ran into trouble were pinging another persons system, I just started pinging random ones until I got one that worked (the one you sent wasn't working). The other spot was the google bit at the end and I just don't know whether or not I did it right.

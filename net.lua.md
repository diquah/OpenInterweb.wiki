The `net.lua` file contains a collection of network utilities such as network statistics and ping. These can be useful to debug your programs or to check your connection to the Interweb Network.

`net ping [Alias/IPv4/MAC] [mode]` - Pings a computer, either to check for it's existence or to get the latency between the two computers. You can also specify the type of return in the `mode` parameter

`net arp` - Prints out your computer's ARP table, an index of MAC addresses that your computer has in its memory. It also contains an Alias and IPv4 address for every MAC address.

`net stat` - Netstat will return a variety of information about your computer's network traffic. It will contain a list of programs trying to make connections, as well as other computers attempting to connect to you.

* `net stat port` - Will return a list of open ports on your computer.
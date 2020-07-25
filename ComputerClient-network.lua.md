The `network.lua` file on the Client Computer is responsible for creating and managing that computer's IP address. Running this file without any commands will bring up its help page.

To be able to interact with the InterWeb System with all its functionality, you need to create/register your computer on the Interweb (see Wiki home page). To generate an IPv4 address and announce your computer on the Interweb, run: `network.lua -s`, or choose your own custom IPv4 address by adding your preferred address like so: `network.lua -s 12.345.678.90` Your address _must_ be in IPv4 format.

Running `network.lua -m` will return your IPv4 and MAC addresses. To ping an address (for checking if an IP is in use or if it exists; when you register an IP this is done automatically) simply run `network.lua -p` and then the address.

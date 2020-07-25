The `ipconfig.lua` file on the Client Computer is responsible for creating and managing that computer's IP address. Running this file without any commands will bring up its help page.

To be able to interact with the InterWeb System with all its functionality, you need to create/register your computer on the Interweb (see Wiki home page). To generate an IPv4 address and announce your computer on the Interweb, run: `ipconfig.lua -s`, or choose your own custom IPv4 address by adding your preferred address like so: `ipconfig.lua -s 12.345.678.90` Your address _must_ be in IPv4 format.

To see your computer's network information, simply type `ipconfig` without any parameters. If you have not registered an IP on the network, the IPv4 slot will be empty.
Welcome to the OpenInterweb wiki!

## How to set up your internet
Setting up a virtual internet in your minecraft world is rather simple. The only _real_ requirement is that all the computers have to be networked, or connect in some way. Running `ipconfig -s [your-custom-ip-here]` will generate an IPv4 address without the optional argument. The program will continue generating IPs until it can find one that is not claimed. If you put a proper IPv4 address in the optional parameter it will check for its availability with the network and claim it, if available.

_Note: Because there is no bit limit on data, valid IPv4 can contain numbers that range from 001 to 999_

Keep in mind that, as of 7/25/2020, when pinging (this occurs during the creation and assigning of an IPv4) the computer will only wait for **4 Relays** (with no upgrades) before confirming that no one has the same IP as that of which it is trying to assign. If you setup your network correctly following the diagram below, this should be more than enough time.

<img src="https://i.imgur.com/PEOqxna.png" width=30% height=30%>

Here is a _**bad**_ example of how to connect multiple "networks". You should _not_ disrupt the main internet cable with Relays because of further delays down the line.

<img src="https://i.imgur.com/nyeaKmL.png" width=30% height=30%>
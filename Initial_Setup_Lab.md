The lab overall was straightforward, but I ran into a few simple mistakes that were fixed with easy solutions. Some notable ones:
- Network allowing inside communication, but nothing past the gateway. Fixed by swapping which networks had the LAN and WAN, example: fw01 WAN on net1, while main WAN was on net0.
- Subnetting and IP mistakes that I somehow overlooked, such as trying to get DNS to work on wks01 when it had DNS set as 10.0.17.2 instead of 10.0.5.2.

However, I did run across an issue specifically on Deliverable 5:
- Deliverable 5:  Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and the output PTR records.  Here's what the output should look like:
- I was unable to figure out why this wasn't able to be completed, and went through many troubleshooting methods, including installing DNS on my ad01 incase that helped, which it did not. I also tried using the dnscmd command in Command Prompt to no avail.
# IOS lab excerpts

These excerpts assume the original interface names, routing and SSH setup. They omit user credentials and device startup settings. Use a disconnected copy of the lab.

- R2 applies a standard access list to VTY lines. PC17 is on a remote LAN, so testing it also checks routing.
- R4 applies an extended access list on the S3-facing interface. The NAT configuration uses another LAN for the web server.
- Each device points to the lab time server with `ntp server 192.168.1.67`.

Check the management path from a console before applying VTY restrictions. Review `show access-lists`, `show ip nat translations` and `show ntp associations` against the expected results in the [project overview](../README.md).

I think the most trouble I ran into this lab was with setting up the VM itself, which wasn't more than a few inconveniences.

Such as finding out how to initially edit the network settings since I was unable to use nmtui.
- ls /etc/netplan
- nano /etc/netplan/00-installer-config.yaml (or something similar)
Then from there I filled in my IP, DNS, and disabled dhcp4.
Also, useful command I found for testing network:
- resolvectl status
I then added A and PTR records, and switched the network adapter off of the WAN and onto my LAN and it started to work.

Adding it to my domain was somewhat tricky as well, since I had to run this:
- apt update
- apt install reamld sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit

Then joined by using:
- realm join cameron.local -U Administrator

However, this didn't work right away so I had to:
-nano /etc/systemd/resolve.conf

And filled in Domains= and DNS= and set Multicast to no.

The sudo user creation is basically the same, you just have to replace the group name, which on the other OS was "wheel" but on the ubuntu box was "sudo" instead.
- sudo usermod -aG sudo cameron

Then, some useful docker commands I ran into were:
- docker ps (shows all containers)
- docker run
- docker compose version (shows docker version)
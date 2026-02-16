This lab was hard for me, as I still somewhat struggle with remembering that I need to be in certain directories for a command to be able to function. (Most of the time.)

I struggled the most with the last deliverable, creating a password-less login account through the secure-ssh.sh file. Between that and the many versions I had bouncing around git, it was kinda difficult for me to figure it out. At the end of the day it was this line here that gave me the most issues:
- cp ../public-keys/id_rsa.pub /home/testuser/.ssh/authorized_keys

Looks good, right? The original was this:
- cp !/public-keys/id_rsa.pub /home/testuser/.ssh/authorized_keys

Which might've been a typo, I can't remember. However I was stuck on why this wasn't working for like four hours.

It did let me get some good practice in with git though, specifically...
- git add .
- git commit -m "message here"
- git push
- git push origin main
- git pull

This lab was very frustrating for me, but I think I got some good practice out of it, which is good.
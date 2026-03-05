This lab was mainly time consuming more than anything else. I had issues with permission every once in a while, but a lot of it was due to my own simple mistakes.

**You should clearly document the commands used to install ansible on your controller, prepare linux and windows hosts for automation, as well as upload and link your various ansible specific configuration files and playbooks used in the course of this lab.

Commands for installing ansible:
- sudo dnf install ansible -y
- ansible --version

Then, I created the inventory.txt file, which looked like;

- ansible01-cameron

- [webmin]
- ansible02-cameron

- [windows]
- mgmt01-cameron
- wks01-camerondugger

- [windows:vars]
- ansible_connection=ssh
- ansible_shell_type=powershell
- ansible_user=camerondugger-adm@cameron.local

Preparing the linux hosts was easier than the windows hosts, as essentially all I had to do was make the sudoers.d/sys265 file with;
- deployer ALL=(ALL) NOPASSWD: ALL

I then finished up by generating and cloning the keys to the ansible vms.
- ssh-copy-id deployer@ansible01
- ssh-copy-id deployer@ansible02

The windows hosts were more complicated, having to install OpenSSH on both mgmt01-cameron and wks01-camerondugger.
- Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
- Start-Service sshd
- Set-Service -Name sshd -StartupType Automatic

I then had to open the firewall port on my end, since traffic didn't want to go through;
- New-NetFirewallRule `
 - -Name "OpenSSH-Server-In-TCP" `
 - -DisplayName "OpenSSH Server (SSH)" `
 - -Enabled True `
 - -Direction Inbound `
 - -Protocol TCP `
 - -Action Allow `
 - -LocalPort 22

Then I set Powershell as the default ssh shell;
- New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH `
 - -Name DefaultShell `
 - -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" `
 - -PropertyType String -Force

- Restart-Service sshd

I then tested the automation connectivity by using the following;
- ansible windows -m ping -i ../inventory.txt --ask-pass.
I oftentimes was sat in the /home/deployer/ansible/roles directory instead of /ansible when I ran this command, hence the ../inventory.txt .


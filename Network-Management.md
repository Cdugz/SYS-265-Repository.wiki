Overall this lab went pretty smoothly, I only really ran into issues where web01 and nmon01, and a little bit of ad01 were not properly configured, with web01 missing network configurations using nmtui, had an incorrect hostname, and only had an administrator user. 

I also ran into issues with trying to enable the Remote Desktop Connections, where I had to use the command:
- Set-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' `
  -Name fDenyTSConnections -Value 0

and then use this command to check if it worked or not:
- (Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server').fDenyTSConnections

With a 1 meaning it was disabled, and a 0 meaning enabled.

Interestingly enough, after some configuration, ad01 switched this setting back to a 1, and I had to change it to a 0 again. I'm still not sure why.
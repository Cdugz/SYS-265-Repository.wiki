Creating an OU via powershell
- I used: "New-ADOrganizationalUnit -Name "example"
Deleting an OU via powershell (and any issues)
- I used: "Remove-ADOrganizationalUnit -Identity "OU=example,DC=cameron,DC=local""
- And if any issues came up: "Remove-ADOrganizationalUnit -Identity "OU=example,DC=cameron,DC=local" -ProtectedFromAccidentalDeletion $false"
Moving Items to a new OU (via powershell or gui)
-  (GUI) What I did for this was I pulled up the OU in one instance and pulled up my Users and Computers in another instance, before right clicking on them and selecting Move -> OU.
Searching the Event Log using Powershell
- I simply used "Get-EventLog -LogName System -Source "Application Management Group Policy" | Format-List TimeGenerated, EntryType, Source, Message" and that gave me all results under that filter and I was able to find my success message.
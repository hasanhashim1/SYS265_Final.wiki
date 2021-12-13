DC1 LAN 172.16.1.12
DC2 LAN 172.16.1.13

# Network
* I used Sconfig, to set the Hostname, Static IP address, and Gateway.

# SSH
To Install SSH I used the Following commands:
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Start-Service sshd
* Set-Service -Name sshd -StartupType 'Automatic'

# Remote Management
To all the remote management I used the following comand:
* Set-NetFirewallRule -DisplayGroup "Remote Event Log management" -Enabled True

# AD
To install AD remote controls I sued the following commands:
* Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
* Install-ADDSForest -DomainName hasan.local
* and then I restart the Machine
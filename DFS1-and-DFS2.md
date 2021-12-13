LAN: 172.16.1.51 
172.16.1.52

# Hostname
* rename-computer dfs1-final
* rename-computer dfs2-final

# Networking
* I used Sconfig, to set the Static IP address, and Gateway.

# SSH
To Install SSH I used the following commands:
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Start-Service sshd
* Set-Service -Name sshd -StartupType 'Automatic'

# File Shares
* We need to install the "File Server" and "DFS Replication" from Windows Server Role.
* From the Computer Management window under the Shared Folders menu, I selected the Shares folder to create new shares.

# Network Shares
From the Computer Management, under Shared Folders, I created a new network share on both machines for user desktops.






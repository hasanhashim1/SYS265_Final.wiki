LAN: 172.16.1.14

# Networking
* I went to Network Adapter Settings, set the IP to reflect the static assigned IP for this machine

# join to the Domain:
To join it to our domain I went to System Information -> Change Workgroup or Domain and logged into my domain with the DC1 admin credentials.

# Management Servers
* To add Management Servers in Windows Server Manager, right-click on "All Servers" and add DC1 and DC2 to the Server List using their Ip Addresses.

# Required Features
I installed the following features:
* Remote Server Admin Tools
*   Role Admin Tools
*      AD DS and AD LDS Tools
*      DHCP Server Tools
*      DNS Server Tools
*      File Services Tools
* DFS Management Tools
* DFS Namespaces
* DFS Replication
* GPO Manager
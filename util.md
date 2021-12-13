LAN: 172.16.1.15
CentOS 7

# Sudo Users
* useradd username
* passwd username
* usermod -aG wheel username


# Hostname
* hostnamectl set-hostname util-final

# Networking
* I edited the /etc/sysconfig/network-scripts/'network adapter'

# Domain
First we need to install it I used the following commands
* yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python
* And then we need to update some files to work correctly, the files /etc/hosts and /etc/resolv.conf to add AD/DNS servers.
* I used realm to joined:
   > realm join --user=jack-adm adserver.hasan.local















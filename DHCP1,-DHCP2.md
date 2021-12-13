# DHCP1
DHCP1 Lan:172.16.1.10
DHCP2 Lan:172.16.1.11
CentOS 7 (DHCP1,2)

## Sudo Users
1. DHCP1
* useradd username
* passwd username
* usermod -aG wheel username

1. DHCP2
* useradd username
* passwd username
* usermod -aG wheel username

## Hostname
1. DHCP1
* hostnamectl set-hostname dhcp1-final

1. DHCP2
* hostnamectl set-hostname dhcp1-final

## Networking (DHCP1,2)
* I edited the /etc/sysconfig/network-scripts/'network adapter'

## DHCP Services (DHCP1,2)
* To install DHCP on the device I used the following comand: sudo yum install -y dhcp
* I configure /etc/dhcp/dhcpd.conf on DHCP1 to reflect to DHCP Config File
* Configure /etc/dhcp/dhcpd.conf on DHCP2 to reflect DHCP Config File
* systemctl start dhcpd
* systemctl enable dhcpd



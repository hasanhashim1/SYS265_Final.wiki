LAN: 172.16.1.5
Ubuntu cloud server

# Network
* For a static IP, I edited the /elc/netplan/CONFIGFILENAME.yaml
* I added the following lines to the file:
 1.  network:
 1.      ethernets:
 1.          ens160:
 1.              dhcp4: no
 1.              addresses: 
 1.             - 172.16.1.15/24
 1.             gateway4: 172.16.1.2
 1.              nameservers:
 1.                  addresses: 
 1.                  - 172.16.1.12
 1.                  search:
 1.                  - hasan.local
 1.     version: 2

* After Idone from configured, I used the command "sudo netplan apply".

# Sudo User
* Use the following commands to add a new sudo user:
    adduser username
    usermod -aG sudo username

# Hostname:
To set the hostname I used the following command: hostnamectl set-hostname docker1-final


# Installing Docker
I used the following commands to install it:
* sudo apt update
* sudo apt install apt-transport-https ca-certificates curl software-properties-common
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
* sudo apt update
* apt-cache policy docker-ce
* sudo apt install docker-ce

# Docker Compose
I used the following commands to install Docker Compose
* sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
* sudo chmod +x /usr/local/bin/docker-compose
* docker-compose --version

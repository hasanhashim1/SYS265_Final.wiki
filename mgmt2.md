LAN: 172.16.1.50
Ubuntu

# Networking
* For a static IP, I edited the /elc/netplan/CONFIGFILENAME.yaml
* I added the following lines to the file:
* network:
*  ethernets:
*      ens160:
*          dhcp4: no
*          addresses: 
*         - 172.16.1.15/24
*         gateway4: 172.16.1.2
*          nameservers:
*              addresses: 
*              - 172.16.1.12
*              search:
*              - hasan.local
* version: 2
* After Idone from configured, I used the command "sudo netplan apply".

# Hostname
To set the hostname I used the following command: hostnamectl set-hostname mgmt2-final

# Sudo User
I used the following commands to add a new sudo user: adduser username usermod -aG sudo username

# Nodes Through Ansible
* I deployed the ansible applications using ansible-playbook -i invedntory.txt yum-playbook.yml

# Installing  using Ansible
To install yum we created an Ansible Playbook similar to this file. Run with ansible-playbook -i inventory.txt playbook.yml
To install apt we created an Ansible Playbook similar to this file. Run with ansible-playbook -i inventory.txt playbook.yml

# Users with Ansible
Windows: Create a playbook that looks similar to this file. Run With ansible-playbook windows -i inventory.txt domain-playbook.yml -u jack-adm@hasan.local --ask-pass
Linux: Create a playbook that looks similar to this file. Run with command ansible-playbook -i inventory.txt linuxuser.yml
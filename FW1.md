WAN on 10.0.17.103
LAN on 172.16.1.2
PFSense Firewall
# Configuration
* To assign the LAN IP to reflect the new environment IP, we used the menu option 2.
* We also enabled DHCP on the firewall for now until we set up the DCHP server so that we can network the other devices easier.

# Web Configuration
* I logged into the PfSense Web from a W1.
* I started the Setup Wizard from the dropdown menu in the System
* I configure the DNS servers to be Primary: 172.16.1.14 Secondary: 172.16.1.15
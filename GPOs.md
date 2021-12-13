# User Profile and Home folders
* Under AD/DS I created a new OU for the affected users.
* Under GPO Manager, I created a New GPO called User Profiles under the OU I created.
*     I went to the Folder Redirection Rule under User Config > Policies > Windows Settings > Folder Redirection.
*     I configured the GPO rule to redirect the User Profile Folders to the DFS share creates on DFS1.
*     Save, I Right-clicked on the GPO, and select "Enforce"
*     I ran the command gpupdate /force to enforce the GPO for every workstation

# Wallpaper
* Under GPO Manager, I created a New GPO under the Users OU.
* I went under User Config > Policies > Administrative Templates > Desktop > Desktop > Desktop Wallpaper.
* I picked an image for the wallpaper, and host it on mgmt1 and I made sharable through the network.
* I Right-clicked, then I selected to edit. Select Enabled from the new Window, and in the Wallpaper Name field, list the path to the image you wish to use.
* Save, I Right-clicked on the GPO, and select "Enforce"
* I ran the command gpupdate /force to enforce the GPO for every workstation

# RDP
* Under GPO Manager, I created a New GPO under the Users OU.
* Use the RDP rule under Computer Configuration >> Administrative Templates >> Windows Components >> Remote Desktop Services >> Remote Desktop Session Host >> Connections and select Allow Users to connect remotely using Remote Desktop Services.
* Select Enable. Apply and Save.
* Save, I Right-clicked on the GPO, and select "Enforce"
Get the ESXI .iso on an external drive
Get into BIOS using F12
In BIOS make sure all virtualization features are enabled
Under “integrated devices” make sure “Enable Thunderbolt (and PCIe) behind TBT) pre-boot modules” is unchecked
Exit BIOS 
Upon reboot press “F12” to get to the bootloader. If you do not see the external drive press “exit”, then “F12” upon reboot and you should see the drive now. External drives typically do not show on the first boot.
During the bootup of the ESXi installer, you will instantly see an option to to append additional ESXi kernel boot settings. Press SHIFT+O and change the kernel options to 
“runweasel systemMediaSize=small cpuUniformityHardCheckPanic=FALSE allowLegacyCPU=true” 
Press the Enter key to continue the boot process.
Accept the License Agreement by pressing the “F11” key
Install ESXi on the primary drive (NVMe) by selecting it and pressing the “Enter” key.
Select “US Default” on keyboard layout.
Keep the password for root blank
To confirm install, hit the “F11” key
When prompted to reboot, press the “ALT” and “F1” key and login using root and blank password
Edit /vmfs/volumes/BOOTBANK1/boot.cfg and append following kernel option “systemMediaSize=small cpuUniformityHardCheckPanic=FALSE allowLegacyCPU=true”
Configuration should appear as such:
kernelopt=weaselInstalled autoPartition=FALSE systemMediaSize=small cpuUniformityHardCheckPanic=FALSE allowLegacyCPU=true
Press “ALT” and “F2” key and press the “Enter” key to reboot the server
Once install is complete, remove the external drive and hit the “Enter” key

Configure Vmware Host IP
Press the “F2” key and logon using no password
Select “IPv4 Configuration”
Select “Set static IPv4 address and network configuration:”
Enter “IPv4 Address”
Enter “Subnet Mask”
Enter “Default Gateway”
Press “ESC” key to exit out of submenu
Press “ESC” key again to exit “Configure Management Network”
When prompted “Apply changes and restart management network?”, press the “y” key to save changes
Confirm address change by viewing right windows pane, labeled “Configure Management Network”
ESXi host is now reachable via IP

Configure vSwitch
From the left window pane (“Navigator”), click on “Networking”
From the middle window pane, select “Virtual switches”
Select “Add standard virtual switch”
Enter vSwitch name of “SPAN”
Expand “Link discovery”
For “Mode”, select the drop-down menu and select “None”
For “Security”, select “Accept” for “Promiscuous mode”
Click on “ADD”
From the middle window pane, select “Port groups”
Select “Add port group”
Enter name of “SPAN”
Enter VLAN ID of “4095”
Click Save.
Once again, from the middle window pane, select “Add port group”
Enter name of “External Network”
Enter VLAN ID of “4”
Click Save.
One last time, from the middle window pane, select “Add port group”
Enter name of “External Network”
Enter VLAN ID of “0”
Click Save.

Install USB NIC Driver
Enable SSH
Drivers are located in “DATA STOR” in “MISC”
Put host into “Maintenance mode”
SSH into ESXi host
Navigate to “DATA STORE” by typing “cd /vmfs/volumes/datastaore1”
 esxcli software vib install -d /vmfs/volumes/<will populate with the unique ID of volume>/MISC/ES
Xi803-VMKUSB-NIC-FLING-76444229-component-24179899.zip
USB Driver is now installed
Put host out of “Maintenance mode”
Reboot host

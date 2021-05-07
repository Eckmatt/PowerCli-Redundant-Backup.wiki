# PowerCli-Redundant-Backup Wiki

## A Method for automating backups using PowerCli and a secondary ESXi Host. Leverages Powercli to create OVA Backups of Network Infrastructure


### Step 1: Initial Setup
Successful use of this script will require the following provisions on your environment:
* One VCSA device running vCenter
* One Windows Server functioning as the "Backup" Server
* VM's you wish to copy
* PowerCli and CredentialManager modules for PowerShell installed on your Windows Server

### Step 2: Script Variables
In its current implementation, this script requires you go into an ISE to change the variables to match your environment.

* ListOfNames - This is the filepath to a text file containing the list of names of VM(s) you want to copy. You should create this text file and enter the name of the VM(s) as it appears in vCenter.

* getDisk - This correlates to the number of the disk that you wish to use for the backup. For added security, this script keeps the disk used for backups offline by default. If you do not know the disk number, you need to access "diskpart" via the command line, and then enter "list disk". This will list all of your connected disks, their status, as well as their number. Enter the number of your disk here.

* serverIP - This contains the IP address of your vCenter server.

* credential - This uses the "CredentialManager" Module that can be downloaded for powershell. CredentialManager is a really great PowerShell tool that can be used to keep track of credentials easily and securely. There is a good tutorial for CredentialManager [here](https://childebrandt42.wordpress.com/2020/07/07/using-windows-credential-manager-with-powershell/). Create a new credential that represents your vCenter login and name it "vCenter".

* pathToPrefix - Represents the Output File Path - you can use this variable to tell the script where to put the exported files.
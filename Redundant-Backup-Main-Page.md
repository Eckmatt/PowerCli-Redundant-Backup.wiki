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

* ListOfNames - This is the filepath to a text file containing the list of names of VM(s) you want to copy. You should create this text file and enter the name of the VM(s) as they appear in vCenter.

* getDisk - This correlates to the number of the disk that you wish to use for the backup. For added security, this script keeps the disk used for backups offline by default. If you do not know the disk number, you need to access "diskpart" via the command line, and then enter "list disk". This will list all of your connected disks, their status, as well as their number. Enter the number of your disk here. If you do not wish to offline the disk, there are comments within the script detailing which lines should be commented out.

* serverIP - This contains the IP address of your vCenter server.

* credential - This leverages the "CredentialManager" Module that can be downloaded for PowerShell. CredentialManager is a really great PowerShell tool that can be used to keep track of credentials easily and securely. There is a good tutorial for CredentialManager [here](https://childebrandt42.wordpress.com/2020/07/07/using-windows-credential-manager-with-powershell/). Create a new credential that represents your vCenter login and name it "vCenter".

* pathToPrefix - Represents the Output File Path - you can use this variable to tell the script where to put the exported files.


### Step 3: Usage
There are important things you should know when using this script. It is **highly recommended** that you make sure none of the VMs you wish to backup are being used at the moment, as this script must shutdown the VM and remove all attached media in order to create the backup. Furthermore, depending on the size and number of VMs, the backup process can take a long time. As such, in an enterprise environment, it is **highly recommended** that this script is only used during an event of pre-scheduled maintenance or downtime (For example, a Weekend)

### Step 4: Test
To test this script in your own environment, simply configure all of the variables to your liking, and run the script! If the script works successfully, after it is finished running, you should find an OVA file under the filepath you specified that contains the OVA file

### Step 5: Automation
To automate this script with Windows Task Manager, there is a comprehensive walkthrough that can be found [here](https://community.spiceworks.com/how_to/17736-run-powershell-scripts-from-task-scheduler).
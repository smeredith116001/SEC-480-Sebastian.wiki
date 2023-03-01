Run this script 

sudo apt install sshpass python3-paramiko git -y

sudo apt-add-repository ppa:ansible/ansible -y

sudo apt update -y

sudo apt install ansible -y

ansible --version

cat >> ~/.ansible.cfg << EOF   
                                                            
[defaults]

host_key_checking = false

EOF

END OF SCRIPT

Then log out and log back in and run these commands 

sudo snap install powershell --classic

pwsh

Write-Host $PSVersionTable

END OF COMMANDS

After Install this module on pwsh

Install-Module VMware.PowerCLI -Scope CurrentUser

This command will prove if it worked 

Get-Module VMware.PowerCLI -ListAvailable


Set-PowerCLIConfiguration -InvalidCertificateAction Ignore

Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false

Select A for both 

POWERSHELL

in a terminal type in pwsh or open powershell via the directory

Then connect to the server via this command 

Connect-VIServer -Server 192.168.7.36

Get-vm will show all vms on the ESXI host if configured properly 

To clone follow this command structure 

![image](https://user-images.githubusercontent.com/63372239/222270462-82bf34e3-dbab-460b-a4ec-ebcd8355d73e.png)




UBUNTU 

For Ubuntu follow the same parameters as deploying an Image from scratch (reference week 1 and 2 if need be)


https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server

Follow this guide for installing 

Then you need to remove the CD and take a snapshot of the device 

You can then use the same command as before to make a clone of this device 




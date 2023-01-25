Ensure that you configuration the IP correctly.

Hit f11 when booting up your server after installing ESXI

Set the correct IP and DNS, Afterward make sure the correct device is connected and test the network

Booting into ESXI

Start with your credientials which you set in the console eariler

Configure a datastore if you already havent(Refer to video for this part as it was done for me this time)

Head to datastore browser and pull the VM's from the X drive or in other cases wherever you have the ISO's

![image](https://user-images.githubusercontent.com/63372239/214613010-a6be4a7f-bdcc-4201-b7cd-e1f9fd47c2a9.png)

After that head over to the networking Tab and switch over to the virtual switch tab 

Create a new virtual switch and be sure to remove the uplink in our case(Not always the case)

After that create a new port group to match the new virtual switch we created

Once that is done save the changes and head over to the virtual machine page

Select the create a new vm option

Start from scratch

Ensure that you pull the ISO from the folder and that the device has 1024 mb RAM and 8GB storage(May vary depending on the sitution)

Pull the vyos image done, Ensure all settings are correct and then you can hit finish

Afterward go in the virtual machine tab and boot up

Once you get into VYOS it is going to bring you to a login

USERNAME:vyos PASSWORD:vyos 

After that run the command install image and accept most of the defaults along the install process

At the end you will be able to change your password and then be ready to restart the device via the "Reboot" command 

At this point you are in a fresh VYOS firewall so refer to 350-Tech Journal for notes

GOALS to hit 

-interfaces
-Nat
-Dns forwarding
-Default Route

Install Xbuntu VM

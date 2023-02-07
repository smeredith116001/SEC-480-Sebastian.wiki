I have a number of issues with this but this is as far as I was able to make it 

Configure the IP and update after installing windows via the ISO

![image](https://user-images.githubusercontent.com/63372239/217384647-e6e98746-2a17-4958-a766-fb598982aa7c.png)

IP config

![image](https://user-images.githubusercontent.com/63372239/217384798-b6a4bdd5-756c-455b-8cff-3981d1237296.png)

Afterward, open up Powershell

Then input the commands 

Add-WindowsFeature AD-Domain-Services

After this finishes downloading then run

Install-ADDSForest -DomainName sebastian.local -InstallDNS

You would then need to create the records which I was not able to access past this point 

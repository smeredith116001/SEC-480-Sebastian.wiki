Start off by creating the organization unit like so 

![image](https://user-images.githubusercontent.com/63372239/220677202-8dfddde3-4a19-415d-99e2-7fa6bef227e2.png)

Then after we are set up install these services 

![image](https://user-images.githubusercontent.com/63372239/220677603-d4169d74-78ec-43c2-8896-2834c923afc7.png)

And this 

![image](https://user-images.githubusercontent.com/63372239/220677753-ddde0fa7-c5b5-43cd-acae-d2e4bf47940b.png)

Afterward, run this command on Xubuntu-wan to get the cert

![image](https://user-images.githubusercontent.com/63372239/220678473-51cb9cb7-1bb1-4d2f-b5d0-0ca59cc6c913.png)

Make sure to run this command as root, Sudo does not seem to work for some reason 

Afterward, navigate to vcenter and move to the administrator tab, Go into the single sign section and go into configuration, You will use this section for both joining the domain and SSO

IMPORTANT NOTE: Before you continue with this section ensure that your time is set correctly via Vcenter Server Management Interface. Ensure that the server is setup with the NTP time pool or it wont work

Under Active Directory hit join domain and fill in the corresponding credentials 



Afterward, head back into ESXI and reboot the Vcenter box. This will take a little while to get back fully running so do not panic if you cant access anything in Vcenter for around 10 mins 

Edit config for SSO

![image](https://user-images.githubusercontent.com/63372239/220697292-540eb2fc-469c-4e95-98ff-e9ddcdfebae2.png)


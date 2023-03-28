I have never used Splunk before so I figured I would try this one out, I have already used Wazuh from another class so I wanted to explore a new one to get some more experience 

Server OS: I will probably try to use Linux or Windows as I am very familiar with those OSs I will probably lean more towards Linux as most of my windows machines are running other programs and I don't want to mess with them in any way that would break my environment 

Guide that I will use: https://docs.splunk.com/Documentation/ES/7.1.0/Install/InstallEnterpriseSecurity

Outline for installation:

1: I need to create a Splunk account and then download the most recent version of Splunk onto the desired OS

2: It recommends that I increase the upload limit to 2GB via a command which I can most likely use with Ansible 

3: Then it has me restart the service and then access the Splunk toolbar to install the app from the file 

4: We then upload the file I got from the website and begin the setup process 

5: I then start and enable SSL or not depending if I want to use HTTPS or HTTP(I can make this an option in my playbook)

6: There is then a page that helps with the rest of the setup 

7: Restart afterward 

8: Configure afterward which the guide gets into more depth and a lot of it requires specifics that I will be able to better understand once I am doing it 

9: For the agent, the name is different for Splunk but I found an additional source that goes more in-depth with the agent installation 

https://docs.pingidentity.com/r/en-us/pingintelligence-44/eng1564008975198


Extra: I can also install Splunk via the command line which may be more manageable for ansible and help with some of the GUI limitations via the guide page 
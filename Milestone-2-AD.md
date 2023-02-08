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

DHCP 

Install-WindowsFeature DHCP -IncludeManagementTools 

Netsh dhcp add securitygroups

Add-DHCPServerv4Scope -Name "Scope" -StartRange "10.0.7.100" -EndRange "10.0.7.150" -SubnetMask -State Active 

Set-DhcpServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain sebastian.local -DnsServer 10.0.17.4 -Router 10.0.17.2

Add-DhcpServerInDC -DnsName sebastian.local -IpAddress 10.0.17.4

Set-DnsServer -IP address 10.0.17.4

Add-DnsServerResourceRecordA -Name "vcenter.sebastian.local" -ZoneName "sebastian.local" -IpAddress "10.0.17.3"
When you are accessing your monerobox with private IP like 192.168.xxx.xxx or monerobox.local, you are on the same network as your monerobox at home. But when you are outside, say at a merchant who accepts XMR as payment and you want to pay with Cake wallet which uses your monerobox(at home and behind your router) as remote node, you need to configure Cake wallet to connect to the public IP of router.This chapter will introduce methods to allow you to use your monerobox as a remote node even when you are outside on mobile network or wifi of a shopping mall.  
The objective is to setup a link like this:  
Your mobile phone using mobile carrier netowrk  => Your router => monerobox  

# static IP
Routers by default dynamically assign IP addresses to devices connected to it.  
Your monerobox possibly has different IP addresses every day or every week.  
It is better to have a fixed IP especially when using port forwarding.  

There are different ways to configure static IP for different routers.  
Here is an example of my router.  
1. Login to your router at http://192.168.1.1, IP of router is usually 192.168.1.1 but it can be different, it is up on your network configuration.  
2. Click "LAN" button under "Advanced Settings" and then "DHCP Server" tab.  
3. Go to section "Manual Assignment" and check the "yes" button.  
4. Go to section "Manually Assigned IP around the DHCP list", type monerobox's MAC address (can be found in the monitoring UI) in the field of "Client Name (MAC Address)" and the IP address you want in the field of "IP Address" and click the Add button.  
5. Scroll to the bottom of the page and click "Apply" button.  
[[/static_ip.png|static IP]]

# port forward for remote node  
Monero uses port 18081 for RPC which is used for remote node of GUI and mobile wallets.  
When you are inside your home network, you can access it with private IP of monerbox.  
But when you are outside your home network, you need to setup port forwarding on your router which has a public IP.  

There are different ways to configure port forwarding for differnt routers. 
Here is an example of my router.  
1. Login to your router at http://192.168.1.1, IP of router is usually 192.168.1.1 but it can be different, it is up on your network configuration.  
2. Click "WAN" button under "Advanced Settings" and then "Virtual Server / Port Fordwarding" tab.  
3. Go to section "Basic Config" and check the "Yes" button of "Enable Port Forwarding".  
4. Go to section "Port Forwarding List",   
Service Name: monero-rpc ( or other name you like)   
Port Range: 18081 (or any port number you prefer and is available)  
Local IP: 192.168.1.203 (or the static IP you configured in previous step)  
Local Port: 18081  
Protocol: TCP  
5. Click the Add button and then scroll down to the bottom of the page and click "Apply" button.  
[[/port_forwarding.png|port forwarding]]  

# DDNS
DDNS provides a domain name to IP mapping so that you wont need to remember your IP address which may change from time to time. There are many companies such as no-ip.com provide DDNS service.  
Here is an example of configuring DDNS with an account from no-ip.com:  
1. Login to your router at http://192.168.1.1, IP of router is usually 192.168.1.1 but it can be different, it is up on your network configuration.  
2. Click "WAN" button under "Advanced Settings" and then "DDNS" tab.  
3. Check the "yes" button of "Enable the DDNS Client".
4. Choose the Server (the company providing DDNS service) and then fill in hostname(DDNS domain name), username and password
5. Click "Apply" button
[[/ddns.png|DDNS]]    
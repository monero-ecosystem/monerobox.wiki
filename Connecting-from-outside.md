# static IP
Routers by default dynamically assign IP addresses to devices connected to it.  
Your monerobox possibly has different IP addresses every day or every week.  
It is better to have a fixed IP especially when you use port forwarding.  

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
When you are inside your home network, you can access it with IP of monerbox.  
But when you are outside your home network, you need to setup port forwarding on your router which has a public IP.  
Port forwarding works like this:  
Your mobile phone  => Your router => monerobox  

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
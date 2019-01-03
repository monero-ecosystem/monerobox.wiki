# 1. Connecting the cables
SSD cable  
Network cable  
Power cable  

# 2. Connecting to Menerobox web UI
The web UI can be access by:  
1. http://monerobox.local:8888, on devices such as iphone, MacOS, Ubuntu(or any other Linux with avahi-daemon installed) and Windows(with Bonjour installed which is usually installed when installing Apple software like iTunes and Safari).  
  
2. If you cannot access it with the above mDNS domain name, then you have to find out the IP address of monerobox to access it. The IP can be found on the admin interface of your router or by using a network scanner software.

Here is an example of using APP [Network Analyzer](https://play.google.com/store/apps/details?id=net.techet.netanalyzerlite.an&hl=en) on Android device to find out the IP address:
1. Install the App [Network Analyzer](https://play.google.com/store/apps/details?id=net.techet.netanalyzerlite.an&hl=en)
2. Open the App, click the Menu and then "LAN Scan"
[[/network_scanner_1.jpeg|Network Scanner 1]]
3. Click the "Scan" button to start scanning
4. You will find a device named "monerobox" and its IP address(192.168.1.203 in the screenshot):
[[/network_scanner_2.jpeg|Network Scanner 2]]
5. You can access monerobox web UI with "http://192.168.1.203:8888"
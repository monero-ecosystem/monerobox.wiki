# Monitoring
The web UI can be used to monitor both monero daemon and system status.
The following system metrics are shown on the monerobox system status page:
* Version: OS and Processor infomation
* Uptime: moenrobox local time and system uptime
* CPU: cpu load 1 min, 5 min and 15 min
* CPU Temperature
* Memory usage
* Swap usage
* SD card usage
* SSD usage
* Network: IP, MAC address, sent and received data volume
[[/mon_system_1.png|Monitoring system 1]]
[[/mon_system_2.png|Monitoring system 2]]
[[/mon_system_3.png|Monitoring system 3]]
[[/mon_system_4.png|Monitoring system 4]]


On "Monero daemon" status page, users can find the following infomation:
* monerod version, daemon status and uptime
* Blockchain: network (mainnet or other network) 
* Current Block count:height of blockchin in local daemon) 
* Chain Tip:longest chain the local daemon knows
* Hard Fork info
* Mining section: POW version, global hash rate, mining staus
* P2P Network: number of in-bound and out-bound peers
[[/mon_monerod_1.png|Monitoring monerod 1]]
[[/mon_monerod_2.png|Monitoring monerod 2]]


# Administration
The Admin page provides some simple adminstration function for monero daemon service and the system.  
User simply Click a button and wait for response which may take up to 10 seconds.  
All buttons will be disabled when waiting for response.  
Please wait for another 10 seconds after seeing response from the server and then click the "OK" button to refresh the page and you will see the status change.


From the admin UI, users can 
* Start monero daemon
* Stop monero daemon
* Restart monero daemon
* Enable monero daemon service (Enable starting monero daemon at boot)
* Disable monero daemon service (Disable starting monero daemon at boot)
* Delete blockchain and resync (When database is corrupted) 
[[/admin_monerod.png|Admin monerod]]

For system level control, UI provides the following functionalities:
* Shutdown monerobox
* Reboot monerobox  

[[/admin_system.png|Admin system]]

# Statistics
The Statistics page of the web UI provides some historical system metrics:
* system uptime
* CPU loads
* CPU temperature
* SD card usage
* SSD usage
* Network usage

[[/stats_temp.png|Temperature Statistics]]
[[/stats_network.png|Network Statistics]]

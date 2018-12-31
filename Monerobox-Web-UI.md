# Monitoring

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

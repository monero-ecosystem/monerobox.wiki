# Advanced administration
Monerobox comes with a default user "rock64" with password "rock64". This user runs all the services and with sudo privilege.

## 1. Shell In A Box
Shell In A Box is a web server that export command line tools to a web based terminal emulator. This emulator is accessible to any JavaScript and CSS enabled web browser and does not require any additional browser plugins. Users can use it as a web based "Putty".

Shellinabox is installed on monerobox and can be accessed at "https://monerobox.local:4200".   
Shellinabox uses a self-signed SSL cert and your browser may give you a warning like below:  
Users must accept the cert to use shellinabox by clicking the "Advanced" button.  
[[/shellinabox_1.png|Self-signed cert]]
And then click "Add Exception" button.
[[/shellinabox_2.png|Click "Add Exception" button]]
Finally the "Confirm Security Exception" button.
[[/shellinabox_3.png|Click "Confirm Security Exception" button]]
Now you can login with the credential mentioned above.
[[/shellinabox_4.png|login]]
Try to run "top" command.
[[/shellinabox_5.png|top]]

## 2. SSH
For users who do not like Shellinabox or prefer SSH, they can use Putty on windows or command line terminal on Linux or MacOS to connect to monerobox.  
Linux and MacOS user can use command "ssh monerobox.local" to SSH to monerobox.  
Windows users must use tools such as "Putty". 
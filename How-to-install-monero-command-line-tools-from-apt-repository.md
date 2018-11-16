A apt repository has been set up at http://apt-repo.hcwong.me/. Users can use command "sudo apt-get install monero-cli" to install monero command line tools published on monero website.

# To install the package from repository:
1. add the public key of repository   
`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 2895E20A`  
2. add the repository to your apt  
`echo  "deb http://apt-repo.hcwong.me/ stretch monerobox" | sudo tee --append /etc/apt/sources.list.d/monerobox.list`  
3. get update from the repository  
`sudo apt-get update`  
4. install monero command line tools  
 `sudo apt-get install monero-cli`  

The package includes monero binary files, a system service file and a config file at /etc/monerod.conf.  
Users should first edit the config file to set the location of 'data-dir' and other parameters.  
**WARNING**: monero daemon will be started after installation and automatic start on boot is enabled.

# To start / stop monerd daemon
`sudo systemctl start monerod.service`  
`sudo systemctl stop monerod.service`  

# To enable / disable automatic start on boot
`sudo systemctl enable monerod.service`  
`sudo systemctl disable monerod.service`  

***

# To enable automatic update
1. install package "unattended-upgrades"  
`sudo apt install unattended-upgrades`  
2. add the repo to unattended-upgrades config file  
`sudo sed -i '/^Unattended-Upgrade::Origins-Pattern/a \ \ \ \ \ \ \ \ "o=monerobox,n=stretch,l=monerobox,c=monerobox";' /etc/apt/apt.conf.d/50unattended-upgrades`  

***

# To make a deb package by yourself  
1. clone this github repo  
`git clone https://github.com/Jasonhcwong/monerobox.git`  
2. change your working directory to "monero-cli"  
`cd monerobox/monero-cli`  
3. build the package for your platform  
`./build.sh armv7` for Respberry Pi 3   
`./build.sh armv8` for other device running arm64 CPU  


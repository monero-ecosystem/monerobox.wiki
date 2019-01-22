Users can build their own monerobox if they already have the required hardware.  

# Hardware  
To build your own Monerobox, the following hardware is required:  
* Rock64 board from [pine64](https://www.pine64.org)
* SSD
* USB 3.0 to SATA convert to connect Rock64 and SSD  

# Software
Monerobox is based on ayufan's Rock64 Linux and assume booting from the SSD.
* To download ayufan's Rock64 Linux: https://github.com/ayufan-rock64/linux-build/releases
* To make Rock64 boot from USB 3.0 storage: https://github.com/ayufan-rock64/linux-build/blob/master/recipes/flash-spi.md

After a clean Rock64 Linux is installed, checkout monerobox repo:  
`git clone https://github.com/Jasonhcwong/monerobox.git`  
and run the script:  
`cd monerobox`  
`sudo ./base_image.sh`  
  
Reboot your Rock64 after running the script, you should be able to access your monerobox with browser at "monerobox.local"  

# Print your own case  
The case is printed using 3d-printer, the source code and STL file can be found at the "case" folder of the repo.  

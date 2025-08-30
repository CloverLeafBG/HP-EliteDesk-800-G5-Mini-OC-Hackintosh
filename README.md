# HP-EliteDesk-800-G5-Mini-OC-Hackintosh


OpenCore based EFI for HP EliteDesk 800 G5 Mini 35W. EFI folder should also work with EliteDesk 800 G4 Mini, ProDesk 600 G4/G5 Mini and ProDesk 400 G4/G5 Mini.


![hp](https://user-images.githubusercontent.com/93620854/212490075-5390ef5f-fd90-4c76-ad38-4487d1f2bc08.png)





## Tested macOS Version

- macOS Sonoma
- macOS Sequoia
- macOS Tahoe


## System Configuration

- CPU:  Intel Core i7-9700T
- iGPU: Intel UHD Graphics 630
- RAM:  32GB DDR4 3200Mhz
- SSD:  WD Black SN 770 1TB
- WiFi & Bluetooth: Intel AX200NGW
- Sound Card: Conexant CX20632
- LAN: Intel I219-LM

### BIOS Version

2.23.00 Rev.A


### Bootloader

OpenCore 1.0.5

### SMBIOS

Macmini8,1



## What's working

 - [x] Power Management
 
 - [x] iGPU Acceleration - hot pluggable display ports and DP->DVI adapters

 - [x] Sleep/Wake
 
 - [x] Audio - Using VoodooHDA
 
 - [x] WiFi - Using HeliPort
 
 - [x] Bluetooth

 - [x] Ethernet

 - [x] USB2, USB3 and USB-C
 


## What's not working

- [ ] DRM (no hackintosh solution for DRM with UHD 630 iGPU)


## Additional Notes

Don't forget to generate your own SMBIOS with https://github.com/corpnewt/GenSMBIOS. 

- ENJOY!

## Credits

Big thanks for the hardwork of deeveedee and all insanelymac community - https://www.insanelymac.com/forum/profile/1099364-deeveedee/

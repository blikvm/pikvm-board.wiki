Welcome to the pikvm-CM4-Board wiki!
## Flashing the OS image
Using RPi Imager (Linux, MacOS and Windows)

1、If you use raspberry pi computing modules such as CM3 or CM4 EMMC，you can initialize EMMC through the usbboot. If you use an SD card, you can see the 2 part directly.
First, use the jumper cap to short the boot pin.Then connect the data cable to the USB OTG interface.Power on blikvm and observe the act light, the green light is always on.Taking Ubuntu system as an example:
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/emcc_boot.png)  
```
# sudo apt-get install libusb-1.0-0-dev  
# git clone --depth=1 https://github.com/raspberrypi/usbboot
# cd usbboot
# make
# sudo ./rpiboot
```
If the content shown in the figure below appears, it indicates that EMMC initialization is successful.  
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/usbboot.png)

2、Run RPi Imager:  
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/rpi_iamge.png)

3、Press CHOOSE OS and select Use custom image at bottom of the list:  
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/use_custom.png)

4、After clicking on this item, select the image file (.img.xz), then click CHOOSE STORAGE.   
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/choose_storage.png)

5、Insert the memory card into the card reader. Choose the card reader from this list. Be careful and choose the right device:  
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/be_careful.png)

6、After choosing the memory card, press the WRITE button. Confirm the operation when you are asked about it:  
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/write.png)

7、Wait for the process to finish. Get yourself a coffee or do some stretching:  
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/wait.png)

8、Remove the memory card after successful completion:  
![](https://github.com/ThomasVon2021/pikvm-CM4-Board/blob/main/images/wiki/remove.png)

## Setting up Wi-Fi
1、Make filesystem writable using rw command.
```
#rw
#vim /etc/systemd/network/wlan0.network
```
2、Create Wi-Fi settings file /etc/systemd/network/wlan0.network with following content:
```
[Match]
Name=wlan0

[Network]
DHCP=yes
DNSSEC=no

# Use same IP by forcing to use MAC address for clientID
[DHCP]
ClientIdentifier=mac
```
3、Set network ESSID and password:
```
# wpa_passphrase MyNetwork 'Password' > /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
```
4、Enable WPA-supplicant service:
```
#systemctl enable wpa_supplicant@wlan0.service
```
5、Make filesystem read-only again using ro command.
```
#ro
```
6、If you use 'ifconfig' command, can't find wlan0. Do:
```
#cd /lib/firmware/brcm
#rw
#cp brcmfmac43455-sdio.raspberrypi,4-model-b.txt brcmfmac43455-sdio.raspberrypi,4-compute-module.txt 
#ro
#reboot
```




Welcome to the pikvm-CM4-Board wiki!
## Flashing the OS image
Using RPi Imager (Linux, MacOS and Windows)
1、If you use raspberry pi computing modules such as CM3 or CM4 EMMC，you can initialize EMMC through the usb tool. If you use an SD card, you can see the 2 part directly.
First, use the jumper cap to short the boot pin.Then connect the data cable to the USB OTG interface.Power on blikvm and observe the act light, the green light is always on.Taking Ubuntu system as an example:

sudo apt-get install libusb-1.0-0-dev
git clone --depth=1 https://github.com/raspberrypi/usbboot
cd usbboot
make
sudo ./rpiboot

If the content shown in the figure below appears, it indicates that EMMC initialization is successful

2、Run RPi Imager:

3、Press CHOOSE OS and select Use custom image at bottom of the list:

4、After clicking on this item, select the image file (.img.xz), then click CHOOSE STORAGE

5、Insert the memory card into the card reader. Choose the card reader from this list. Be careful and choose the right device:

6、After choosing the memory card, press the WRITE button. Confirm the operation when you are asked about it:

7、Wait for the process to finish. Get yourself a coffee or do some stretching :)

8、Remove the memory card after successful completion:




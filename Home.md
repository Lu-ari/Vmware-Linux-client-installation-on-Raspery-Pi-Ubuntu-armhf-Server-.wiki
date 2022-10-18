Welcome to the Vmware-Linux-client-installation-on-Raspery-Pi-Ubuntu-armhf-Server- wiki!

cd home
sudo mkdir pi
cd pi
sudo mkdir Downloads
sudo mkdir Pictures
cd Downloads
sudo wget https://download3.vmware.com/software/CART23FQ2_LIN_2206_TARBALL/VMware-Horizon-Client-Linux-2206-8.6.0-20094634.tar.gz  -O /home/pi/Downloads/
sudo tar -xzf /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634.tar.gz -C /home/pi/Downloads/
sudo tar -xzf /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634.tar.gz /armhf/ VMware-Horizon-Client-2206-8.6.0-20094634.armhf.tar.gz -C /home/pi/Downloads/VMware-Horizon-Client-2206-8.6.0-20094634/armhf/

sudo tar -xzf /home/pi/Downloads/VMware-Horizon-Client-Linux-2106.1-8.3.1-18435609/armhf/ VMware-Horizon-PCoIP-2206-8.6.0-20094634.armhf.tar.gz -C /home/pi/Downloads/ VMware-Horizon-Client-2206-8.6.0-20094634/armhf/

sudo tar -xzf /home/pi/Downloads/VMware-Horizon-Client-2206-8.6.0-20094634/armhf/ VMware-Horizon-USB-2206-8.6.0-20094634.armhf.tar.gz -C /home/pi/Downloads/ VMware-Horizon-Client-2206-8.6.0-20094634/armhf/

sudo cp -aRT /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-0094634/armhf/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634.armhf/bin/ /usr/bin/

sudo cp -aRT /home/pi/Downloads/V VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/lib/ /usr/lib/

sudo cp -aRT /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634.armhf/doc/ /usr/share/doc/
sudo cp -aRT /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634.armhf/share/locale/ /usr/share/locale/
sudo cp -aRT /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/VMware-Horizon-PCoIP-2206-8.6.0-20094634.armhf/lib/ /usr/lib/
sudo cp -aRT /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/ VMware-Horizon-PCoIP-2206-8.6.0-20094634.armhf/lib/vmware/view/client/ /usr/bin
sudo cp -aRT /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/ VMware-Horizon-USB-2206-8.6.0-20094634.armhf/bin/ /usr/bin/
sudo cp -aRT /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/ VMware-Horizon-USB-2206-8.6.0-20094634.armhf/lib/ /usr/lib/
sudo cp -aRT /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/ VMware-Horizon-USB-2206-8.6.0-20094634.armhf.armhf/init.d/ /etc/init.d/
sudo ln -s /usr/bin/vmware-usbarbitrator /usr/lib/vmware/view/usb/vmware-usbarbitrator
sudo ln -s /usr/bin/vmware-view-usbdloader /usr/lib/vmware/view/usb/vmware-view-usbdloader
sudo ln -s /etc/init.d/vmware-USBArbitrator /etc/rc5.d/S50vmware-USBArbitrator
sudo ln -s /etc/init.d/vmware-USBArbitrator /etc/rc6.d/K08vmware-USBArbitrator
sudo sed -i '$i/etc/init.d/vmware-USBArbitrator start' /etc/rc.local
cp /home/pi/Downloads/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634/armhf/ VMware-Horizon-Client-Linux-2206-8.6.0-20094634.armhf/share/icons/vmware-view.png /home/pi/Pictures/




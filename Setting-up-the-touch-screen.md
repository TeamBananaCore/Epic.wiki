How to set up the touch-screen ([Model used](http://www.amazon.com/Waveshare-Raspberry-Resistive-Interface-Rapsberry-pi/dp/B00OZLG2YS)) on your RPI.

1. Clone this git-repo:   
``git clone https://github.com/swkim01/waveshare-dtoverlays.git``

2. Now copy the correct overlay-file to your /boot/config:     
``sudo cp waveshare-dtoverlays/waveshare35a-overlay.dtb /boot/overlays/`` 

3. Next specify that it will be used, by nanoing into your ``/boot/config.txt`` adding the lines    
``
  dtparam=spi=on
``  

``
  dtoverlay=waveshare35a:swapxy=1  
``  
To the bottom of it.
You could also specify the dimensions of the display here, cant remember how as of right now but will update how to do so later.

4. Now specify what frambuffer to use:  
``
sudo nano /usr/share/X11/xorg.conf.d/99-fbturbo.conf.  
``   
And change "fb0" to "fb1".  

5. Make sure SPI is enabled, navigate to this with   
`` sudo raspi-config `` (its under advanced options).

6. If you reboot the touch-screen should now work properly, unfortunately the x-axis is inverted.

7. Temporary fix that should work(, havent had the time to test it yet!):  
``  
  sudo nano /etc/rc.local   
``  
and add the following sequence:  
``      
export DISPLAY=:0   
``  
``  
xinput set-prop 6 "Evdev Axis Inversion" 1, 0     
``   

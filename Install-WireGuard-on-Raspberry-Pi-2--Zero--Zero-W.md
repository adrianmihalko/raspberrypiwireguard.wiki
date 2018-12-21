Install WireGuard on Raspberry Pi 2/ Zero/ Zero W
---------------------------------

On these RPi's you need to compile manually. Why? The Raspberry Pi's CPU doesn't have some of the features of the armhf arch in Debian, if you download and install the armhf package, it will crash (Segmentation fault).


**0, Install required packages for rpi-source**

    sudo apt-get install bc libncurses5-dev

**1, Install kernel headers via rpi-source**

https://github.com/notro/rpi-source

**2, Install required packages**

    sudo apt-get install libmnl-dev build-essential git

**3, Install Wireguard**

    git clone https://git.zx2c4.com/WireGuard
    cd WireGuard/
    cd src/
    make
    sudo make install

Done. 
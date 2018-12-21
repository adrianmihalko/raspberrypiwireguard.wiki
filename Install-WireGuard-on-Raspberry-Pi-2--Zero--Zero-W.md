Install WireGuard on Raspberry Pi 2/ Zero/ Zero W
---------------------------------

![image](https://raw.githubusercontent.com/adrianmihalko/raspberrypiwireguard/master/rpiwireguard.png)

This is not a step by step guide for absolute beginners. I'll show you the relevant parts of my config files.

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
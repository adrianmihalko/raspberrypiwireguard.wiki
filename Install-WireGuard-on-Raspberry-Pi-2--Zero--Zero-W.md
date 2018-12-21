Install WireGuard on Raspberry Pi 2/ Zero/ Zero W
---------------------------------

On these RPi's you need to compile manually. Why? The Raspberry Pi's CPU doesn't have some of the features of the armhf arch in Debian, if you download and install the armhf package, it will crash (Segmentation fault).



**1, Install kernel headers, git and required components**

sudo apt-get install raspberrypi-kernel-headers libmnl-dev libelf-dev build-essential git

**3, Clone WireGuard repository and compile it**

    git clone https://git.zx2c4.com/WireGuard
    cd WireGuard/src
    make
    sudo make install

Done. 
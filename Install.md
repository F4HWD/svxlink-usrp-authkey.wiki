## Dependencies

`sudo apt install g++ cmake make libsigc++-2.0-dev libgsm1-dev libpopt-dev tcl-dev libgcrypt20-dev libspeex-dev libasound2-dev libopus-dev librtlsdr-dev doxygen groff alsa-utils vorbis-tools curl libcurl4-openssl-dev git rtl-sdr libcurl4-openssl-dev cmake libjsoncpp-dev libgpiod-dev libssl-dev ladspa-sdk`


## Create SVXLink user (for PC)

`sudo useradd -rG audio,plugdev,dialout svxlink`


## Create SVXLink user (for RPi or OPi)

`sudo useradd -rG audio,plugdev,gpio,dialout svxlink`


## Launch compilation

`git clone https://github.com/F4HWD/svxlink-usrp-authkey.git`

`mkdir svxlink-usrp-authkey/build`

`cd svxlink-usrp-authkey/build`

`cmake -DUSE_QT=OFF -DCMAKE_INSTALL_PREFIX=/usr -DSYSCONF_INSTALL_DIR=/etc -DLOCAL_STATE_DIR=/var -DWITH_SYSTEMD=ON -DCPACK_GENERATOR=DEB ..`

> if you want USRP with SVXLink

`cmake -DUSE_QT=OFF -DCMAKE_INSTALL_PREFIX=/usr -DSYSCONF_INSTALL_DIR=/etc -DLOCAL_STATE_DIR=/var -DWITH_SYSTEMD=ON -DWITH_CONTRIB_USRP_LOGIC=ON -DCPACK_GENERATOR=DEB ..`

`make`

`sudo make install`

`sudo ldconfig`
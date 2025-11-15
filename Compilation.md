## Dependencies :package: 

### DEBIAN
```
sudo apt install g++ cmake make libsigc++-2.0-dev libgsm1-dev libpopt-dev tcl-dev libgcrypt20-dev libspeex-dev libasound2-dev libopus-dev librtlsdr-dev doxygen groff alsa-utils vorbis-tools curl libcurl4-openssl-dev git rtl-sdr libcurl4-openssl-dev cmake libjsoncpp-dev libgpiod-dev libssl-dev ladspa-sdk
```

### ALPINE
```
apk add git cmake make g++ pkgconfig libsigc++-dev alsa-lib-dev opus-dev speex-dev popt-dev libgcrypt-dev tcl-dev curl-dev gsm-dev linux-headers groff curl librtlsdr-dev jsoncpp-dev nano libogg-dev ladpsa-dev
```

## Create SVXLink user (for PC :desktop_computer: )

```
sudo useradd -rG audio,plugdev,dialout svxlink
```


## Create SVXLink user (for RPi or OPi :tangerine: )

```
sudo useradd -rG audio,plugdev,gpio,dialout svxlink
```


## Setup :wrench: 

```
git clone https://github.com/F4HWD/svxlink-usrp-authkey.git
mkdir svxlink-usrp-authkey/src/build
cd svxlink-usrp-authkey/src/build
```

Basic CMake Build :

```
cmake -DCPACK_GENERATOR=DEB ..
```

You can add another options if you want :

* **-DWITH_CONTRIB_USRP_LOGIC=ON >** Install USRP Logic, mandatory for linking with digital modes
* **-DWITH_RI49=ON >** Add support for the French Network RI49 ([https://49.f4ipa.fr](https://49.f4ipa.fr))
* **-DWITH_DMR_GW=ON >** Add support for DMR linking with USRP
* **-DWITH_C4FM_GW=ON >** Add support for Yaesu C4FM linking with USRP
* **-DWITH_DSTAR_GW=ON >** Add support for D-Star linking with USRP
* **-DWITH_ASL_GW=ON >** Add support for AllStarLink linking with USRP
* **-DWITH_EL_GW=ON >** Add support for EchoLink linking

## Install :package: 
You have 2 options :

1. Just install SVXLink...
```
make
sudo make install
sudo ldconfig
```

2. ...or create DEB package
```
make
cpack -G DEB
sudo dpkg -i svxlink*.deb
```
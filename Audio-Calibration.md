It's important to have a good audio. You will find some advices to achieve your goal. Please note that recommended settings are not always true. Each soundcard is different. You will be close to the good values, but it is highly recommended to do the full calibration yourself.

# SPOTNIK DELTA
This is an Orange Pi Zero with integrated soundcard and an Delta interface by F5NLG, which have a SA818.

![Spotnik Delta](https://boutique.spotnik.org/prestashop/24-home_default/spotnik-hot-spot-.jpg)


## Recommended SA818 settings : 
```
Channel Spacing: 0 (Narrow)
Tx Frequency: 430.9750 
Rx Frequency: 430.9750 
Tx CTCSS code: 0000 
Rx CTCSS code: 0002
Squelch Value: 4 
Volume Value: 8
PreEmphasis Enabled: y 
High Pass Enabled: n 
Low Pass Enabled: n
```

The best bandwidth is 12.5 kHz. There is a bug with 25 kHz, the modulation will not fill the entire bandwidth. Don't transmit your CTCSS code on the carrier, because with that device, the only good frequency is 71.9 Hz. You will hear the CTCSS in your speaker. You can't use another frequency, or you will have unwanted transmissions. Otherwise, you can choose DCS codes, much quieter and very stable.
It's better to enable PreEmphasis on the SA818 as the SVXLink one is a bit worse in terms of quality.

## Alsamixer settings


[F3] Tx
```
LineOut = 53
LineOut = Mono Diff
DAC = 48
The others settings = 0 or MM
```

[F4] Rx
```
Mic1 = G D CAPTURE (enable it with SpaceBar)
Mic1 Boost = 0
ADC Gain = 71
The others settings = 0 or Disabled
```

## svxlink.conf

[Rx1]
```
PREAMP=1.02
```

[Tx1]
```
MASTER_GAIN=0.50
```
 
# SHARI
This is an interface with a CM108 sound card (known to be compatible with AllStarLink) and a SA818 radio. Since I don't have the SR110U radio (SA818 is better), I will not cover this chip here. There is a genuine version in the US, and a copy on chinese market. The main difference is the absence of radio filtering on the chinese model. You will have to buy a 433 MHz filter to stay within legal values ​​of spurious emissions. The interface can be used natively on Raspberry Pi 3 (2 USB ports) and on any device with a USB extension cable.

<img src="https://kits4hams.com/wp-content/uploads/2022/10/SHARI-Pi3U-36-1080x1785-1-768x1269.jpg" width=150>

## Recommended SA818 settings : 
```
Channel Spacing: 1 (Wide)
Tx Frequency: 430.9750 
Rx Frequency: 430.9750 
Tx CTCSS code: 0018
Rx CTCSS code: 0018
Squelch Value: 4
Volume Value: 6
PreEmphasis Enabled: y 
High Pass Enabled: n 
Low Pass Enabled: n
```

The best bandwidth is 25 kHz. You can choose a CTCSS or a DCS code. All values will work well. I choose a 123 Hz in my example.
It's better to enable PreEmphasis on the SA818 as the SVXLink one is a bit worse in terms of quality.

## Alsamixer settings


[F3] Tx
```
Speaker = 32
Mic = 0 (MM)
Auto Gain Control = MM
```

[F4] Rx
```
Capture = 57
```

## svxlink.conf

[Rx1]
```
PREAMP=0.01
```

[Tx1]
```
MASTER_GAIN=0.48
```

# WebSDR Bordeaux Hotspot
This is an Orange Pi Zero with integrated soundcard and a SA818. The hotspot is very similar to the Spotnik Delta, but with a better filtering, an integrated antenna, and the possibility to customize the shell.

![WebSDR Bordeaux Hotspot](https://f6zcf.websdrbordeaux.fr/static/hotspot1.jpg)

## Recommended SA818 settings : 
```
Channel Spacing: 1 (Wide)
Tx Frequency: 430.9750 
Rx Frequency: 430.9750 
Tx CTCSS code: 0018
Rx CTCSS code: 0018
Squelch Value: 4 
Volume Value: 8
PreEmphasis Enabled: y 
High Pass Enabled: n 
Low Pass Enabled: n
```

The best bandwidth is 25 kHz. You can choose a CTCSS or a DCS code. All values will work well. I choose a 123 Hz in my example.
It's better to enable PreEmphasis on the SA818 as the SVXLink one is a bit worse in terms of quality.

## Alsamixer settings


[F3] Tx
```
LineOut = 67
LineOut = Mono Diff
DAC = 48
The others settings = 0 or MM
```

[F4] Rx
```
Mic1 = G D CAPTURE (enable it with SpaceBar)
Mic1 Boost = 0
ADC Gain = 29
The others settings = 0 or Disabled
```

## svxlink.conf

[Rx1]
```
PREAMP=0.80
```

[Tx1]
```
MASTER_GAIN=0.60
```
It's important to have a good audio. You will find some advices to achieve your goal. Please note that recommended settings are not always true. Each soundcard is different. You will be close to the good values, but it is highly recommended to do the full calibration yourself.

# SPOTNIK DELTA
This is an Orange Pi Zero with integrated soundcard and an Delta interface by F5NLG, which have a SA818.

![Spotnik Delta](https://boutique.spotnik.org/prestashop/24-home_default/spotnik-hot-spot-.jpg)


## Recommended SA818 settings : 
```
Channel Spacing: 0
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
 

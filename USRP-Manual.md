# UsrpLogic

The UsprLogic is used to connect SvxLink with a digital Hamradio network. The 
communication is based on Udp transmission. Some Hamradio applications
are able to accept the protocol (Asterisk, MMDVM).

**TYPE** : 
The type for a Usrp Logic is always "Usrp"

**CALL** : 
Specify the callsign used at this logic.

**USRP_HOST** : 
The hostname of the Usrp server.

**USRP_TX_PORT** : 
The Udp port used to send Udp messages to Usrp server

**USRP_RX_PORT** : 
The Udp port used to receive Udp messages from the Usrp server.

**DMRID** : 
The DMR-ID ssigned to the callsign.

**RPTID** : 
The repeater ID. It's not used in most cases.

**DEFAULT_TG** : 
The talk group. Default is 0

**DEFAULT_CC** : 
The color code. It's not used in most cases, default is 1

**DEFAULT_TS** : 
The time slot. It's not used in most cases, default is 1

**PREAMP** : 
The signal (internal audio from connected logic) will be amplified/reduced 
by the specified number of dB. This processed audio is sent to the usrp server.

**NET_PREAMP** : 
The signal received from Usrp network will be amplified/reduced by the 
number of dB. This processed audio is sent to connected logics.

**NET_LIMITER_THRESH** : 
Set the threshold, in dBFS, for the audio limiter from the net site. The audio 
limiter really is a compressor with a very steep compression ratio like 10:1. 
The limiter is used to help keeping down the audio level to not overmodulate 
the local connected logics.A good value
to start with for this parameter is then -6 but try to lower it further (like
-9 to -12) if it does not affect audio quality negatively.

**LOCAL_LIMITER_THRESH** : 
Set the threshold, in dBFS, for the audio limiter from the local site to Usrp 
network. The audio limiter really is a compressor with a very steep compression 
ratio like 10:1. The limiter is used to help keeping down the audio level to 
not overmodulate the remote connected usrp nodes. A good value
to start with for this parameter is then -6 but try to lower it further (like
-9 to -12) if it does not affect audio quality negatively.

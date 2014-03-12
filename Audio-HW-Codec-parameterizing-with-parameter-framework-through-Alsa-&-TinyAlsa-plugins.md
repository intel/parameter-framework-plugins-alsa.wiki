# About alsa mixer controls

Codec vendor expose the available parameters of their HW through alsa mixer control interface.

These controls can be listed using the [amixer](http://www.alsa-project.org/main/index.php/Download) utility:

$amixer –c <card_number> controls

numid=8,iface=MIXER,name='Headphone Playback Switch'

numid=43,iface=MIXER,name='Headphone Playback Volume'

numid=41,iface=MIXER,name='Lineout Mux'

numid=6,iface=MIXER,name='Mic1 Capture Volume'

numid=7,iface=MIXER,name='Mic2 Capture Volume'

numid=37,iface=MIXER,name='Mic_InputL Capture Route'

numid=36,iface=MIXER,name='Mic_InputR Capture Route'

numid=3,iface=MIXER,name='DMIC12 Capture Route'

numid=4,iface=MIXER,name='DMIC34 Capture Route'

numid=5,iface=MIXER,name='DMIC56 Capture Route'

numid=29,iface=MIXER,name='Headset Playback Route'

numid=9,iface=MIXER,name='Speaker Playback Switch'

numid=44,iface=MIXER,name='Speaker Playback Volume'

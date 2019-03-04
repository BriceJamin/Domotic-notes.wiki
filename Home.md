# Wiki
Searching for a good HDD.

# Get Raspbian version number

# Home Assistant

There are [3 solutions](https://www.home-assistant.io/docs/installation#recommended) :
1. hass.io : All in one OS. Not a linux ike usual. You need add-ons for every thing, like edit yaml files to configure OS. All is Yaml configurable. Personnaly I don't like that.
1. Docker. I dont know about Docker. I would want learn it in the future #9.

## All in one solution hass.io
[Follow instruction on website...](https://www.home-assistant.io/getting-started/) :
- [x] Download the [Hass.io image](https://www.home-assistant.io/hassio/installation/) for your device (for me, [Raspberry Pi 3 Model B and B+ 32bit](https://github.com/home-assistant/hassos/releases/download/2.10/hassos_rpi3-2.10.img.gz))
- [x] Download [balenaEtcher](https://www.balena.io/etcher) to write the image to an SD card
- [x] Search IP from Raspberry (check router) and add in hosts, `C:\Windows\System32\drivers\etc\hosts` for Windows
- [x] Connect to http://hassio.local:8123 it says we must wait for 20 min
- [x] Allow Home Assistant on Freebox when Freebox Server asks for
- [x] Connect with ssh on Home Assistant. Can't. Found this `Hassio is not a general Linux distro. You don’t have access to normal Linux utilities.` ([source](https://community.home-assistant.io/t/connection-refused-when-trying-ssh-client-to-access-rpi/50615)) :disappointed:
It was not I expect for, and I see this : ``
I don't love that, I want control remote like a linux remote.

# 
# PiDrive
[PiDrive](https://www.framboise314.fr/pidrive-314-go-le-disque-dur-special-raspberry-pi-enfin-disponible-en-france/) is a special HDD created in 2015 by Western Digital, for Raspberry. Sizes : 64Go, 250Go, 375Go, 1To.
Western Digital [stop to produce](https://www.touslesdrivers.com/index.php?v_page=3&v_code=6782) this one and stop support. : :persevere:
But 1To [still produce]() ! His [FAQ](https://support.wdc.com/knowledgebase/answer.aspx?ID=13941&lang=fr)
Found on [Amazon](https://www.amazon.fr/pi-drive-Informatique/s?ie=UTF8&page=1&rh=n%3A340858031%2Ck%3Api%20drive).
[How to Install](https://www.domo-blog.fr/comment-installer-le-pidrive-le-disque-dur-officiel-du-raspberry-pi/)

# How to Install HDD
https://www.makeuseof.com/tag/connect-hdd-raspberry-pi/
Boite de rangement HDD https://www.amazon.fr/Case-QUATTRO-Raspberry-Tinkerboard-incl/dp/B077S5G7ZT
Use noatime option during mount in case of ntfs format https://www.raspberrypi.org/forums/viewtopic.php?f=65&t=30800

# Speed
[Freebox](http://socialcompare.com/fr/comparison/comparatif-freebox-v7-vs-v6-vs-v5-vs-v4)
[Connectiques externes](http://www.aidewindows.net/connectique.php#connectique-externe)
[Raspberry WifiEthernet Speed](https://www.raspberrypi.org/forums/viewtopic.php?t=173578) and [how to boost it](https://www.jeffgeerling.com/blogs/jeff-geerling/getting-gigabit-networking) with [USB 3.0 Gigabit adapter](http://www.amazon.com/gp/product/B00FFJ0RKE/ref=as_li_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B00FFJ0RKE&linkCode=as2&tag=mmjjg-20&linkId=7QHY4ZTHOAC6B46S)
Usb2.0 -> 480Mbps theo / 20 to 30Mo/s
Usb3.0 -> 4.8 Gbps / 65 to 150 Mo/s
eSata -> 3Gbps theo / 65 to 80Mo/s
Wifi 802.11a/c -> 54Mbps theo / 32,5Mbps (4Mo/s)
Ethernet 10 /100 / 1000 -> 10Mbs, 100Mbps (12.5Mo/s) , 1Gbps
Speed down 15.2 Mb/s (1.9 Mo/s)



[Connector usb3 <-> eSata](https://www.amazon.fr/StarTech-com-C%C3%A2ble-adaptateur-vers-eSATA/dp/B00LD2FKOK)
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
http://stackoverflow.com/questions/28857402/reverse-tethering-of-several-android-devices-via-usb

Raspberry Pi:

"
After a lot of googling and trial and error I finally found the solution for my particular setup.

What I did in the end, and what I missed in my first attempts, was to put each connected usb device into a separate subnet (see this answer on serverfault).

To put it clearly, the setup is now like following:

- iptables contains the following rule
```
iptables -t nat -A POSTROUTING -j MASQUERADE
```
- the host's usb0 and usb1 interface, now in separate subnets
```
usb0: inet addr:169.254.0.1  Bcast:169.254.15.255  Mask:255.255.240.0
usb1: inet addr:169.254.16.1  Bcast:169.254.31.255  Mask:255.255.240.0
```
- internal usb0 iface of Android device connected on host's usb0:
```
- usb0 169.254.0.2/20
- default gw 169.254.0.1 (so the host's usb0 iface)
```
- internal usb0 iface of Android device connected on host's usb1:
```
- usb0 169.254.16.2/20
- default gw 169.254.16.1 (so the host's usb1 iface)
```
That way I now have Internet access (after adb shell setprop net.dns1 8.8.8.8) from each android device connected to the usb interfaces on my host.
"
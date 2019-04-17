Welcome to the cubegarden wiki!

# Setting up the dev environment

You will need Wired ethernet and bonjour (autoconf) service on your machine, or the ability to view the DHCP leases. Alternatively, you can plug the raspberry pi into a monitor and watch it boot to determine the IP address.

If you have bonjour, you can login to the raspberry pi by simply doing:

```
ssh pi@cubedev.local
```

If you don't have bonjour, determine the local IP address and log in with

```
ssh pi@192.168.1.XXX
```
Where the IP address is the address of the raspberry Pi.

Or, you can install bonjour/zeroconf by following this tutorial: https://learn.adafruit.com/bonjour-zeroconf-networking-for-windows-and-linux/overview

The password is 'cubegarden' by default.

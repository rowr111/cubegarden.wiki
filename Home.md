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

The password is 'cubegarden' by default.

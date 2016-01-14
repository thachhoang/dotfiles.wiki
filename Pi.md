### Commands

```bash
# Kill it
sudo shutdown -h now
```

### Getting started

```bash
sudo apt-get install xrdp # remote desktop
sudo apt-get install vim
```

### Known IP address

Set up a [static reservation in the router](http://www.dslreports.com/faq/16728):
- Connect the Pi to the router with an Ethernet cable
- Visit http://192.168.1.1, Advanced, IP Address Distribution, Connection List
- On the table "DHCP Connections", click "Edit" on the device with the hostname "raspberrypi"
- Check "Static Lease Type"

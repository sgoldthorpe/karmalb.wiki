# Bonded Interfaces

The 1.0a6 release of KarmaLB introduces support for ethernet bonded interfaces providing high availabilty and / or throughput.

## Enabling bonding on KarmaLB 1.0a6+

These instructions assume `eth0` is the network interface KLB was installed with and we are creating an active-backup bond of `eth0`/`eth1`.  Other bonded configurations such as 802.3ad/LACP are also easily configured.

* edit the file `/etc/modules-load.d/karmalb.conf` uncommenting the bonding line
* reload the kernel modules
```
    systemctl restart systemd-modules-load.service
```
* you can test it's been loaded correctly if the `bonding_masters` file has been created
```
    ls /sys/class/net/bonding_masters
```
* add the bonding configuration in `/etc/network/interfaces`.  Ensure you don't alter the `#zenmodified` line or the loopback interface definitions.
```
#zenmodified
auto lo
iface lo inet loopback
#
# bonding configuation - ensure interfaces are set to manual
# as Karma Load Balancer will manage the IP addressing.
auto bond0
iface bond0 inet manual
        bond-mode active-backup
        bond-slaves eth0 eth1
        bond-primary eth0
        bond-miimon 100
```
* use the `replace-nic.sh` utility script to restart networking and update KLBs network configuration
```
    cd /opt/klb/app/zbin
    ./replace-nic.sh eth1 bond0
```
* test the bonding is configured correctly
```
    cat /proc/net/bonding/bond0
Ethernet Channel Bonding Driver: v3.7.1 (April 27, 2011)

Bonding Mode: fault-tolerance (active-backup)
Primary Slave: None
Currently Active Slave: eth0
MII Status: up
MII Polling Interval (ms): 0
Up Delay (ms): 0
Down Delay (ms): 0

Slave Interface: eth0
MII Status: up
Speed: 10000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: xx:xx:xx:xx:xx:xx
Slave queue ID: 0

Slave Interface: eth1
MII Status: up
Speed: 1000 Mbps
Duplex: full
Link Failure Count: 0
Permanent HW addr: xx:xx:xx:xx:xx:xx
Slave queue ID: 0
```
* always do a test reboot to ensure the system config files are configured correctly
```
shutdown -r now
```
* make a backup of KLB through the GUI.

If your bonding configuration doesn't need to use `eth0`, skip step 5 and after the reboot configure the bond using the web GUI itself.

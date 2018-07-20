## Connection Instructions

There are two ways for a user to connect the host computer (PC) to the client computer (the DT7816). The first, which is documented at length in the Getting Started guide from the manufacturer, relies on using the `web-server` example application. In this method the client and host are connected to the same network and the terminal of the client can be accessed from the host via an serial console application like [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or even in the Unix shell (e.g., the GNOME Terminal). However, this is cumbersome in the field and in general, especially when transferring or copying files (e.g., custom programs). 

The second and alternative method is to locally network the client and host. This is achieved by using the host as a NFS server and the client a NFS client. The Serial-USB cable allows the host to connect to the board so the user can access the terminal interface necessary to perform any and all operations on the DT7816 module, again using a serial console terminal. The conduit for the transfer of data is an Ethernet cable that creates the local network (LAN). (Note: older PCs may require a crossover Ethernet cable, although most modern do not.) This section will provide a step-by-step guide to setting up the LAN and NFS mounting.

### Preliminaries

1. Connect a Linux PC to the DT7816 (DAQ) board via the USB-Serial cable (see this [Adafruit guide](https://learn.adafruit.com/welcome-to-circuitpython/advanced-serial-console-on-mac-and-linux) for instructions how; alternatively, via PuTTY). If the PC has one Ethernet port, wirelessly connect to the Internet by WiFi. Otherwise connect however you desire. On the serial end, connect the female header to the J10 pins (the centre row of the parallel row pin trio). Have the black lead attach to pin 1 (the pin closest to the J10 label and microSD card reader. Pair the PC and board with a male-to-male Ethernet cable.

2. Plug the DC power cable to the board so it boots up. In Terminal on the PC, run the command `screen /dev/ttyUSB0 115200` to connect to the serial console of the DAQ. You may have to run `sudo apt-get install screen` first. To see which serial port the board is connected, on the host computer, with the Serial-USB cable unplugged run the command `ls /dev/ttyUSB*`. Make note of the listing. Then plug in the cable and run the command again. The new appearance on the listing is the ttyUSB* that should be used in lieu of USB0.

   The terminal console will initially be blank; be patient and after a few moments press the 'return' carriage key. A soft reboot by pressing the reset button on the board will always work. Now some boot messages should be displayed. When it asks for a username (after waiting for the board to cycle through the booting process), type `root` and type `root` for the password. You now are accessing the serial console. 

3. Open another Terminal window and proceed to the sharing the host PC's Internet connection.

### Internet Connection Sharing (ICS)   

4. On the host computer, run the `ip -4 addr show scope global` command. Note the at least two network interfaces listed, one for each Ethernet port and WiFi connection. For example, if the PC has a WiFi interface called `wlp3s0` and an Ethernet interface called `enp4s0f1`, we will be connecting the board as the diagram below shows. In short the host PC serves as the gateway for the client PC, or board.

   > Internet <<==`wlp3s0`==>>|-- Host PC --|<<==`enp4s0f1`==>>----Ethernet----<<==`eth0`==>>|-- Client PC --|

   The Ethernet interface will have 'ether' somewhere beneath it. Note the IP addresses (following 'inet') for the two interfaces. (Refer to [this tutorial](http://www.somewhereville.com/2010/08/29/internet-connection-sharing-ubuntu-10-04-nat-gateway-setup-abridged-version/comment-page-1/) for help.)

5. Now run the command `nano /etc/network/interfaces` to edit the configurations of the interfaces such that it looks like:
   ```
   auto lo
   iface lo inet loopback

   auto wlp3s0
   iface eth0 inet dhcp

   auto enp4s0f1
   iface eth1 inet static
   address aa.bb.cc.dd
   netmask 255.0.0.0
   network aa.bb.cc.0
   broadcast aa.bb.cc.255
   ```
   where `aa.bb.cc.dd` := 10.0.0.1. We assume that the WiFi connection is assigned an IP by DHCP.

6. After running `nano /etc/resolv.conf` make note of the lines in the file. That is,
   ```
   nameserver ee.ff.gg.hh
   ...
   ```
   We will be reusing these later. Exit.

7. Next, edit `nano` such that `# net.ipv4.ip_forward=1` is uncommented as `net.ipv4.ip_forward=1`. Write out and exit. Then run `sudo sysctl -w net.ipv4.ip_forward=1`.

8. Edit `/etc/rc.local` so that it looks like this:
   ```
   #!/bin/sh -e
   #
   # rc.local
   #
   # This script is executed at the end of each multiuser runlevel.
   # Make sure that the script will "exit 0" on success or any other
   # value on error.
   #
   # In order to enable or disable this script just change the execution
   # bits.
   #
   # By default this script does nothing.

   /sbin/iptables -P FORWARD ACCEPT
   /sbin/iptables --table nat -A POSTROUTING -o wlp3s0 -j MASQUERADE

   exit 0
   ```
   Write out and exit, and then update these changes with:
   ```
   iptables -P FORWARD ACCEPT
   iptables -t nat -A POSTROUTING -o wlp3s0 -j MASQUERADE
   ```
9. Install this package with `sudo apt-get install isc-dhcp-server` and then `nano /etc/dhcp/dhcpd6.conf` in order to edit it so:
   ```
   subnet aa.bb.cc.0 netmask 255.0.0.0 {
     range aa.bb.cc.AA aa.bb.cc.ZZ;
   }
   ```
   is added, where `AA` := 0 and `ZZ` := 255.
10. Run `nano /etc/default/isc-dhcp-server` and add `INTERFACESv4="enp4s0f1"` and, then run `/etc/init.d/isc-dhcp-server start`.

11. We now move on to the client PC. Run `nano /etc/network/interfaces` to edit it to look like:
    ```
    auto lo
    iface lo inet loopback

    auto eth0
    iface eth0 inet static
    address aa.bb.cc.AA (up to ZZ)
    netmask 255.0.0.0
    network aa.bb.cc.0
    broadcast aa.bb.cc.255
    gateway aa.bb.cc.dd
    ```
    We will also edit `/etc/resolv.conf` so it has the same lines we made note of in step 4.

12. Lastly we run `/etc/init.d/networking restart` and check that the board now has an internet connection by successfully running `sudo apt-get update`. 

   Troubleshooting: restart the network interface with `/etc/init.d/networking restart` on both the host and client.

### Network File System (NFS)

13. Now we need to set up the NFS server so we can easily transfer our programs to the board. The host PC will have an IP address of `10.0.0.1` while IP address of client PC will be `10.0.0.2`, assuming the previous steps were successful. 

    First, make sure NFS is installed on the Linux host computer by running `sudo apt-get install nfs-kernel-server`.  Second, we need to install the client server package on the client PC. Run `sudo apt-get install nfs-common` to do so.

14. On the host PC, next we need to create the shared directory that will be accessed when mounted. Do this with `sudo mkdir /export/DT7816-NFS`. Notice that the directory is owned by the root user on the host PC. We see this when we run `ls -la /export/DT7816-NFS`. 

    To keep NFS from restricting credential permissions for security, run the command `sudo chown nobody:nogroup /export/DT7816-NFS`.

15.  Add the line `/export/DT7816-NFS 10.0.0.2(rw,sync,no_root_squash,no_subtree_check)` to `/etc/exports`. Restart the NFS server with `systemctl restart nfs-kernel-server`. 

16. Due to the preexisting firewall rules on the host, we need to permit port access for the client. The command `sudo ufw allow from 10.0.0.2 to any port nfs` gives permission. Check that this was successful with `sudo ufw status`. The client can now traffic through the host port `2049`. 

17. On the client PC, we need to create a directory for the NFS mount point. Create a folder called `dt7816-nfs` (`mkdir -p /usr/local/dt7816-nfs`). Now when we run `df -h` we should see the NFS directory listed. To check all the directories on the server are accessible by the client, run `ls -l /usr/local/dt7816-nfs`. 

18. So the NFS is automatically mounted at boot up, edit the file `sudo nano /etc/fstab` on the client to have the line 
    ```
    /opt/ti-sdk-am335x-evm-07.00.00.00/ /export/DT7816-NFS none bind 0 0
    ```

19. Edit the file `/etc/fstab` on the host to have the lines
    ```
    10.0.0.1:/export/DT7816-NFS /usr/local/dt7816-nfs nfs rw,hard,intr 0 0
    ```
    If you experience troubles consult [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-18-04).

### Network Time Protocol (NTP)

20. To synchronise the board's clock to official US Government ([NIST](https://tf.nist.gov/tf-cgi/servers.cgi)) time, follow the steps at this [wiki page](https://wiki.archlinux.org/index.php/Internet_sharing), substituting `enp4s0f1` for `net0` and `wlp3s0` for `internet0` in addition to substituting the arbitrary IP addresses of `192.168.123.0` with `10.0.0.0`, `192.168.123.100` with `10.0.0.1` and `192.168.123.201` with `10.0.0.2`. For convenience, these steps for host are reproduced below.

    * Run the commands
      * `ip link set up dev wlp3s0`
      * `ip addr add 10.0.0.10/24 dev wlp3s0`
      * `sysctl -a | grep forward`
      * `sysctl net.ipv4.ip_forward=1`
    * Edit the file with `nano /etc/sysctl.d/30-ipforward.conf`, then adding the lines
      * `net.ipv4.ip_forward=1`
      * `net.ipv4.conf.default.forwarding=1`
      * `net.ipv4.conf.all.forwarding=1`
    * Install the nftables package with `sudo apt-get install nftables`
    * Run the commands
      * `nft add table ip nat`
      * `nft add chain ip nat prerouting { type nat hook prerouting priority 0 \; }`
      * `nft add chain ip nat postrouting { type nat hook postrouting priority 100 \; }`
    * After that, you have to masquerade the `enp4s0f1` adresses for `wlp3s0`:
      * `nft add rule nat postrouting oifname wlp3s0 masquerade`

    After this process shares the internet connection of the host computer to the client board, set up the NTP server and client by following the instructions on [this page](http://www.ubuntugeek.com/network-time-protocol-ntp-server-and-clients-setup-in-ubuntu.html). When editing `/etc/ntp.conf` add the following lines for the host:
    * `server time.nist.gov`
    * `restrict time.nist.gov mask 255.255.255.255 nomodify notrap noquery`
    * `restrict 10.0.0.0 mask 255.255.255.0 nomodify notrap`
    * `restrict 127.0.0.1`

    and then after saving run `/etc/init.d/ntp restart`. And for the client's `/etc/ntp.conf`, add the lines:
    * `server 10.0.0.10`
    * `restrict default notrust nomodify nopeer`
    * `restrict 10.0.0.10`
    * `restrict 127.0.0.1`
   
    and then after saving run `/etc/init.d/ntp restart` on the client.
   
    To update the client's time to the host's time run these commands in the following order on the client: `service ntp stop`, `ntpdate 10.0.0.10`, `service ntp start`. This should update the local time on the client/board. You can check that it is the case by running the command `date` on the client. If the board is restarted for any reason before deployment the `date` command likely will not return a properly synchronised time. To ensure the clocks are synchronised to the host field-laptop, set the current system time to the hardware clock. In order for the time to be recoverable after reboots, run `hwclock --systohc` command on the board. 
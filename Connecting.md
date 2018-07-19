## Connection Instructions

There are two ways for a user to connect the host computer (PC) to the client computer (the DT7816). The first, which is documented at length in the Getting Started guide from the manufacturer, relies on using the `web-server` example application. In this method the client and host are connected to the same network and the terminal of the client can be accessed from the host via an serial console application like [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or even in the Unix shell (e.g., the GNOME Terminal). However, this is cumbersome in the field and in general, especially when transferring or copying files (e.g., custom programs). 

The second and alternative method is to locally network the client and host. This is achieved by using the host as a NFS server and the client a NFS client. The Serial-USB cable allows the host to connect to the board so the user can access the terminal interface necessary to perform any and all operations on the DT7816 module, again using a serial console terminal. The conduit for the transfer of data is an Ethernet cable that creates the local network (LAN). (Note: older PCs may require a crossover Ethernet cable, although most modern do not.) This section will provide a step-by-step guide to setting up the LAN and NFS mounting.

### Internet Connection Sharing (ICS)  

1. On the host computer, run the `ifconfig` command to find the MAC address. Likely, you will have to instead use the `ip a l` command if you are using a newer Linux version. Under `wl*` (where * are wild-card characters) copy the MAC address following `link/ether` (it looks like \*\*:\*\*:\*\*:\*\*:\*\*:\*\*). Before closing, make sure the automatically connect box is checked. Alternatively this can be done as a command line `sudo ip ad add 10.0.0.10/24 dev enp4s0f1`. (Note: `enp4s0f1` can differ; use the Ethernet port name from running `ifconfig`.)

2. Open up the host computer networking setting and create a new wired connection. Enter a name and the MAC address. Under the IPv4 tab, select manual. Then add the IP address and netmask: 10.0.0.10 and 255.255.255.0. Leave the gateway empty/blank.

3. Differently, for the client computer (the DAQ board) we will set similar settings in its terminal through a serial console (see this [Adafruit guide](https://learn.adafruit.com/welcome-to-circuitpython/advanced-serial-console-on-mac-and-linux) for instructions how; alternatively, via PuTTY). In short, you can connect to the client terminal via the serial console by running the command `screen /dev/ttyUSB0 115200`. You may have to run `sudo apt-get install screen` first. To see which serial port the board is connected, on the host computer, with the Serial-USB cable unplugged run the command `ls /dev/ttyUSB*`. Make note of the listing. Then plug in the cable and run the command again. The new appearance on the listing is the ttyUSB* that should be used in lieu of USB0.

   Log into the system with `root` as both the username and password. After running the command `ip ad`, we see that the Ethernet port is referred to as `eth0`.  Run the command `ip ad add 10.0.0.20/24 dev eth0 valid_lft forever preferred_lft forever`.

4. Making sure the server and client are connected via Ethernet, test that the connection is functioning by pinging each other. Do this on the server's terminal with `ping 10.0.0.20` and on the client's terminal with `ping 10.0.0.10`. These ping tests will both be successful (no losses) if all is correct.

### NFS

5. Now we need to set up the NFS server. First, make sure NFS is installed on the Linux host computer by running `sudo apt-get install nfs-kernel-server`. Then create a directory to house the server contents that will be accessed when mounted. Do this with `sudo mkdir -p /export/DT7816-NFS`. 

   Next, give permissions to this directory with `sudo chmod 777 /export/DT7816-NFS`. Lastly, mount the directory with `mount --bind /opt/ti-sdk-am335x-evm-07.00.00.00/ /export/DT7816-NFS`

6. Now we will continue to set up the NFS server. Edit the file `sudo nano /etc/default/nfs-kernel-server` to have the line `NEED_SVCGSSD="no"`. Then edit the file `sudo nano /etc/idmapd.conf` to have the lines:
   ```
   Nobody-User = nobody
   Nobody-Group = nogroup
   ```
  
7. Restart the NFS server with `/etc/init.d/nfs-kernel-server restart`. 

8. Edit the file `sudo nano /etc/hosts` to have the line `rcpbind mountd nfsd statd lockd rquotad : 10.0.0.0/255.255.255.0 127.0.0.1`. Repeat step 7.

9. Edit the file `sudo nano /etc/fstab` to have the lines 
   ```
   # DT78xx examples mapped for NFS
   /opt/ti-sdk-am335x-evm-07.00.00.00/ /export/DT7816-NFS none bind 0 0
   ```
   so the NFS server starts automatically on boot-up. Check that the NFS has the folder we want with `showmount -e`.

10. Then, to ensure all is set up correctly, run `sudo nano /etc/network/interfaces` on the host and add the lines:
    ```
    auto enp4s0f1:1
    iface enp4s0f1:1 inet static
    address 10.0.0.10
    gateway 0.0.0.0
    netmask 255.255.255.0
     ```
    and write that to disk. Now we will set up the NFS client. In the serial console terminal, once booted up and logged in on the DT7816 using a baud rate of 115200 and at the USB-Serial port `/dev/ttyUSB0`, install `apt-get install nfs-common` and make a directory with `mkdir /usr/local/dt7816-nfs`. Add the lines 
    ```
    auto eth0:1
    iface eth0:1 inet static
    address 10.0.0.20
    gateway 0.0.0.0
    netmask 255.255.255.0
     ```
    to `/etc/network/interfaces` on the client.

11. Mount the NFS server with `mount -t nfs 10.0.0.10:/export/DT7816-NFS /usr/local/dt7816-nfs`.

12. Edit the file `sudo nano /etc/fstab` to have the lines
    ```
    # nfs mount development PC mapped directory 
    10.0.0.10:/export/DT7816-NFS /usr/local/dt7816-nfs nfs rw,hard,intr 0 0
    ```
    To check all the directories on the server are accesible by the client, run `ls -l /usr/local/dt7816-nfs`. If you experience troubles consult [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-18-04).

### NTP

13. To synchronise the board's clock to official US Government ([NIST](https://tf.nist.gov/tf-cgi/servers.cgi)) time, follow the steps at this [wiki page](https://wiki.archlinux.org/index.php/Internet_sharing), substituting `enp4s0f1` for `net0` and `wlp3s0` for `internet0` in addition to substituting the arbitrary IP addresses of `192.168.123.0` with `10.0.0.0`, `192.168.123.100` with `10.0.0.1` and `192.168.123.201` with `10.0.0.2`. For convenience, these steps for host are reproduced below.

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
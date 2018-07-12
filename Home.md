# Bat Array: MCC DT7816

***—Work in Progress (WIP)—***

This is a custom application for DT7816 autonomous asynchronous I/O sampling that configures the board's analog inputs. The sampled data is read [asynchronously](https://msdn.microsoft.com/en-us/library/windows/desktop/aa365683(v=vs.85).aspx) from the input stream and written to a AIFF file. The following documentation provides a step-by-step guide to using this software.

See the [manufacturer guide](https://www.mccdaq.com/PDFs/Manuals/DT7816_WebHelp/DT7816_Getting_Started.htm) for the [DT7816](https://www.mccdaq.com/Products/ARM-DAQ/DT7816) if you want a more thorough guide necessary for manual setup and building. This repository is intended to make the building process easier and faster by automating it through a script. Download the tarball in [`INSTALL`](/INSTALL) to build all the code for this DAQ, which is installed to the directory: `/opt/ti-sdk-am335x-evm-07.00.00.00/`. Note that, if built from scratch, the directory would not contain `INSTALL`, [`UM7816.pdf`](/DT7816/UM7816.pdf), and [`DT7816-Programming.pdf`](/DT7816-Programming.pdf); these have been only included for convenience. Follow the instructions below to build it all from scratch.

tions

1. Assuming the above installation and connection instructions were performed successfully, connect a Linux PC to the DT7816 board via the USB-Serial cable. On the serial end, connect the female header to the J10 pins (the centre row of the parallel row pin trio). Have the black lead attach to pin 1 (the pin closest to the J10 label and microSD card reader. Pair the PC and board with a male-to-male Ethernet cable, as described in the above instructions. Plug the DC power cable to the board so it boots up.

2. In Terminal on the PC, run the command `screen /dev/ttyUSB0 115200` to connect to the serial console of the DAQ. The terminal console will initially be blank; be patient and after a few moments press the 'return' carriage key. Now some boot messages should be displayed. When it asks for a username, type `root` and type `root` for the password. You now are accessing the serial console.

3. To check that the NFS server is functioning, type the command `ls -l /usr/local/dt7816-nfs`. You should then see a list of all the files in the `/opt/ti-sdk-am335x-evm-07.00.00.00/` directory on the PC. 

4. Now that we are confident that the preliminary steps are functioning correctly, we can then access the programs or applications that we've written in C. For our purposes we will be running the `bat-array` program such that the board will autonomously sample and record the soundscape. ***—more to be added later on mounting a local storage device (e.g., HDD for lower cost per GB or SSD for lower Watt consumption) at a predefined file structure location—***

5. Inconveniently, the board's local time clock needs to be set and synchronised to a common time so the `aiff` files can be properly time-stamped in their file name. The naming convention follows the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) standard so time is in UTC (Coordinated Universal Time), also known as GMT (Greenwich Mean Time). 

   Follow step 13 of the connection instructures to ensure the clocks are synchronised to the host field-laptop. To set current time to the hardware clock in order for the time to be recoverable after reboots, run `hwclock --systohc` command on the board. ***—more on a common external clock that is described in the [User Manual](/UM7816.pdf) on pp. 35-39 and p. 48 as it is implemented—***

6. Since we want to run the `bat-array` program without the PC connected to the board, we will need to copy the program over to local, on-board memory. To do so, run the command `cp -r /usr/local/dt7816-nfs/example-applications/dt78xx-examples/bat-array/ /usr/local/`. Then change directories to that location with `cd /usr/local/bat-array`.

7. Now we can run the program. To do so, run the command `./release/bat-array <identifier> [options]` on the serial console (via Terminal) where `<identifier>` is a identifier of your choosing for the board's recordings (e.g., N for North), and `[options]` is the set of optional command line parameters (note that the board will run with the default values predefined in the source C code). The "help" display describes the options available. It is reproduced below for convenience.
   ```text
   Samples AINx (where AINx is a combination of AIN0/1/2/3/4/5/6/7 and at most 8
   simultaneous channels) and writes data to timestamped file in AIFF format files 
   saved to a predefined storage path. All options below are not required, only 
   the file identifier is required. The files are saved to 
   <path>/<prefix>_<YYYY-DD-MMTHHmmssuuuuuuZ>.aiff

   Usage        : ./release/bat-array <identifier prefix> [options]

   Required     : a file or location identifier prefix, such as NORTH or 1.

   Options
   -i|--inputs  : 8-bit binary string to enable and disable analog input channels
                  A channel is on if its bit is 1 and off if its bit is 0. Bit 
                  positions 0/1/2/3/4/5/6/7 correspond to channels 
                  AIN0/1/2/3/4/5/6/7. For example, 10101001 enables AIN0/2/4/7 
                  and disables AIN1/3/5/6. By default, only channel AIN0 is 
                  enabled (i.e., 10000000).  
   -s|--samples : number of samples per channel, defaults 65536. Note that you are
                  limited to 2^(16-bits) = 65536 samples >= (samples per channel)
                  (channels per buffer)(buffers)
   -c|--clk     : sampling rate in Hz, defaults 400000 Hz.
   -b|--buffers : number of buffers per file written, defaults 1.
   -d|--dur     : fixed duration of sampling period in days at night as
                  determined by sunset and sunrise times, defaults 7 days.
   -r|--run     : runs this application as a daemon process, defaults off.
   -t|--trig    : when the voltage on either AIN crosses 0.0 V rising (threshold)
                  acquisition is triggered. By default, acquisition is triggered
                  when you start the analog input operation using the ioct.
   ```
   If all user input parameters are okay, a console message will appear waiting for the user to start data recording. At the console message, type 's' and then press 'return' key. The program will now automatically run saving the recordings to the local storage directory as `.aiff` files. The console will print information about the written files as it records and saves to the storage directory predefined in the C code `main.c`.

   **Sunrise and Sunset Times**

   Failing to restrain from making a *Fiddler on the Roof* [reference](https://en.wikipedia.org/wiki/Sunrise,_Sunset), ~~the program is fed a `.txt` file coining the sunset times interleaved with the sunrise times of a location determined by its latitude and longitude coordinates. The [US Naval Observatory](http://aa.usno.navy.mil/data/docs/RS_OneDay.php) has a database of these times accesible using a [JSON API](http://aa.usno.navy.mil/data/docs/api.php). The Jupyter Notebook [`navy_json_sunsight_sunclipse.ipynb`](/navy_json_sunsight_sunclipse.ipynb) contains a script that writes the sunset and sunrise times (indicating the time of dusk and dawn) for given range of days to the file [`sunup_sundown.txt`](/sunup_sundown.txt) in ISO 8601 format. These dates and times are read by the `bat-array` program so that the data sampling and recording only occurs when the bats are out foraging (i.e., at night).~~ the `bat-array` program is given a latitude and longitude coordinate pair for the location of the recording site in order to calculate the sunset and sunrise times for each day in the set duration in days. The sampling regime begins immediately after starting through the command line. 

   **Debug LEDs**
   
   The LEDs (LEDx) on the board below the debug pins will light up to indicate whether the channels are being read and recorded (written).
   * 8 LEDs in total.
   * LEDx ON (1) := channel (AINx) is currently reading/writing (R/W) the input.

   **Indicator LED Locations**

   Viewing the DT7816 such that the debug pin row is above the user LEDs, i.e. the DC in, USB, Ethernet, etc. are at the bottom), the LEDs are located and orientated like so:

   |  **PIN1** |  **PIN2** |  **PIN3** |  **PIN4** |  **PIN5** |  **PIN6** |  **PIN7** |  **PIN8** |  **PIN9** | **PIN10** |
   |-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
   |           |  **LED7** |  **LED6** |  **LED5** |  **LED4** |  **LED3** |  **LED2** |  **LED1** |  **LED0** |           |

   where each LED is defined by the state (R/W or not R/W) of its respective analog input:
   * LED0 := AIN0
   * LED1 := AIN1
   * LED2 := AIN2
   * LED3 := AIN3
   * LED4 := AIN4
   * LED5 := AIN5
   * LED6 := AIN6
   * LED7 := AIN7

   The analog input channels have the following bit coding returned by `IOCTL_CHAN_MASK_GET`, which enables/disables the LEDs debug indicators (where `0x` indicates a hexadecimal number):
   * AIN0 = 0x01
   * AIN1 = 0x02
   * AIN2 = 0x04
   * AIN3 = 0x08
   * AIN4 = 0x10
   * AIN5 = 0x20
   * AIN6 = 0x40
   * AIN7 = 0x80

   **Analog Inputs Locations**

   For the input header pins (J16), i.e. the right header at the top of the board when viewed from the same perspective as before, is grouped like this where the topmost row is the topmost row of the header:

   |  **2** |  **4** |  **6** |  **8** | **10** | **12** | **14** | **16** | **18** | **20** |
   |--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
   |  **1** |  **3** |  **5** |  **7** |  **9** | **11** | **13** | **15** | **17** | **19** |

   The analog inputs (AINs, or AINx) are defined as:
   * PIN5 := AIN0
   * PIN7 := AIN1
   * PIN9 := AIN2
   * PIN11 := AIN3
   * PIN13 := AIN4
   * PIN15 := AIN5
   * PIN17 := AIN6
   * PIN19 := AIN7

   and their corresponding analog grounds (AGRDs, AGRDx) are defined as:
   * PIN6 := AGRD0
   * PIN8 := AGRD1
   * PIN10 := AGRD2
   * PIN12 := AGRD3
   * PIN14 := AGRD4
   * PIN16 := AGRD5
   * PIN18 := AGRD6
   * PIN20 := AGRD7

## Troubleshooting

1. If when the `dt7816-calibration` example is being built you get an error about not finding `libusb.h` in `/usr/local/include/libusb-1.0`, create a link of `/usr/include/libusb-1.0/libusb.h` in that directory. That is:
   ```
   sudo mkdir /usr/local/include/libusb-1.0
   sudo ln -s /usr/include/libusb-1.0/libusb.h /usr/local/include/libusb-1.0
   ```
2. Called by `build_dev.sh`, `build_examples.py` is a Python script that builds each of the [example applications](/example-applications/dt78xx-examples/) according to the manufacturer's instructions. See the installation directory for information on what each of these do. The script also creates a NetBeans project for each. It builds:
   * examples: `aio-in`, `aio-out`, `aout-single`, `clk-gen`, `digio`, `dt7816-calibration`, `event-counter`, `fir-filter`, `function-gen`, `sig-analyzer`, `usb-loopback`, `web-server`
   * [`bat-array`](/example-applications/dt78xx-examples/bat-array) ([**WIP**](https://github.com/aidanjohnson/dt7816/projects/1#card-10768858): this is the custom built ADC recording program for the DAQ; samples recorded in the `.aiff` format using with a standardised file naming convention.)

3. For an unknown reason, the example C-language code applications contains an include header for a differently named directories. To remedy this, create a link like so:
   ```
   sudo ln -s <target directory or file> <destination directory>
   ```
   You may have to reparse the project after the linkages, and there could be more broken include header links besides these above. For example, you may need to link from the header files in `linux-devkit/sysroots/cortexa8hf-vfp-neon-3.8-oe-linux-gnueabi/usr/include` and `board-support/u-boot-2013.10-ti2013.12.01/include` (targets) to `board-support/linux-3.12.10-ti2013.12.01/include/linux` (desitination). After enquiring further, the `build_dev.sh` script now tries to mend this issue by creating these links.

4. In these instructions the superuser `sudo` command program for elevating security privelages has been included for redundancy. Moreover, these instructions will *only* work properly on Linux. These files were developed and tested on a machine running [Ubuntu 18.04 LTS](http://releases.ubuntu.com/18.04/).

5. For connecting to the DAQ, consult these for assistance:
   * https://askubuntu.com/questions/22835/how-to-network-two-ubuntu-computers-using-ethernet-without-a-router
   * https://www.garron.me/en/linux/add-secondary-ip-linux.html
   * https://access.redhat.com/sites/default/files/attachments/rh_ip_command_cheatsheet_1214_jcs_print.pdf

6. Reset the board by pressing the reset button (a soft reset) or by unpluging DC power (a hard reset). Additionally, it is advisable to let the board warm-up for at least 10 minutes; there seems to be better performance in operation and sampling after warming up.

7. Not entirely sure why this fixes the 'cannot resolve syscall' warning in NetBeans, but for each NetBeans project, right click to access the 'Properties' menu. Then under 'C Compiler'->'C Standard' set to C11, and under 'C++ compiler'->'C++ Standard' set to C++11. See this Stack Overflow [post](https://stackoverflow.com/questions/30686264/erroneous-unable-to-resolve-identifier-in-netbeans/35025731) for more information and discussion.

## Acknowledgements
Thank you to the [Applied Physics Laboratory](http://www.apl.washington.edu/) at the University of Washington and the [UW Institute for Neuroengineering](http://uwin.washington.edu/) for funding and support, and to the [Union Bay Natural Area](https://botanicgardens.uw.edu/center-for-urban-horticulture/visit/union-bay-natural-area/) for support. This project was funded by the UW Institute for Neuroengineering and the Washington Research Foundation Funds for Innovation in Neuroengineering and **<2nd funding source goes here: NIFTI?>**. Contact: [Wu-Jung Lee](https://leewujung.github.io/) at wjlee@apl.washington.edu and [Aidan Johnson](https://aidanjohnson.github.io/) at johnsj96@uw.edu.

This project uses the open source libraries:
* [LibAiff](http://aifftools.sourceforge.net/libaiff/) by Marco Trillo ([MIT License](https://opensource.org/licenses/mit-license.php))
* [ArduinoRingBuffer](https://github.com/wizard97/ArduinoRingBuffer) by Aaron Wisner ([MIT License](https://opensource.org/licenses/MIT))
* [DT78xx software](https://www.mccdaq.com/Products/ARM-DAQ/DT7816) by Data Translation Inc ([GPLv2](https://opensource.org/licenses/gpl-2.0.php))
* [Free C source for computing sunrise/set times](http://stjarnhimlen.se/english.html) by Paul Schlyter ([Public Domain](http://stjarnhimlen.se/snippets/snippets.(c)))

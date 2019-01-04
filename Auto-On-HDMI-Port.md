# Under Construction
# [Bash script to turn on the HDMI Port on a Raspberry Pi](https://github.com/mhightower83/misc-bash/raw/master/fixHdmiPort.sh) 

### Issues and Assumptions:
* A display is not plugged into the HDMI port at boot time. Video defaults to the analog connector.
* While the HDMI Hot Plug option works, unless you set all the geometry values, you do not get a good match for physical screen size to virtual size as well as a good font size.
* If you use the `hdmi_force_hotplug=1` option in the `/boot/config.txt` file and you setup good geometry values in the `/boot/config.txt` file. Then, when you use a different monitor, everything is broken again.
* It is assumed, that the Monitor connected to the HDMI works well when it is already connected at the time your Raspberry Pi is powered up and boots. The port properties present at this time, are the ones that are captured for later use.

### Do's and Don'ts
* When using this script do ***not*** set the`hdmi_force_hotplug=1` option in the `/boot/config.txt` file.
* For each monitor you may use with the Raspberry Pi, connect it and boot once. This gives the script the opportunity to capture/cache working geometry settings for each monitor.

### Implementation
Uses `tvservice` and `fbset` to make the HDMI port ready for use. Relies on a USB keyboard or mouse being plugged in, to trigger a `udev` rules entry, that will launch the script to turn on and set up the HDMI port. The script runs for 30 seconds, waiting for a monitor to be plugged into the HDMI port, before timing out.

```
Usage for "/usr/home/bin/auto-on-hdmi-port":




... 

```
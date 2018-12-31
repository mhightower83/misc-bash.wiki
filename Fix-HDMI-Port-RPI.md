# Under Construction - weak on install details
[Bash script to turn on the HDMI Port on a Raspberry Pi](https://github.com/mhightower83/misc-bash/raw/master/fixHdmiPort.sh) 

This script attempts to address the following issues:
* The HDMI port is not active on a Raspberry Pi if it is booted without a monitor attached.
* While the HDMI Hot Plug option works, unless you set all the geometry values, you do not get a good match for physical screen size to virtual size as well as a good font size.
* If you use the HDMI Hot Plug option and find and set all the geometry values, then when you use a different monitor everything is broken again.

### Use Do's and Don'ts
* When using this script do *not* enable HDMI Hot Plug.
* For each monitor you may use with the Raspberry Pi, connect it and boot once. This gives the script the opportunity to capture/cache working geometry settings for each monitor.

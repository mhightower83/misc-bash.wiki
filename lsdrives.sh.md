# lsdrives.sh

A simple bash script that attempts to extract information on block
devices. You must decide which is the device you are looking for.

```
Usage:

  lsdrives.sh [   ] | [--help]

  Supported operations:

    default
      Shows a list of Drives. The /dev/sd... device name, size 
      of the device (which might be a partition), and device name 
      description are reported.

    --help
      This usage message.
```
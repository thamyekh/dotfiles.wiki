> last updated: 02/10/22

```
# look for folders with temp1_input
[tham@void ~]$ ls /sys/class/hwmon/hwmon*
/sys/class/hwmon/hwmon0:
curr1_input  device  in0_input  name  power  subsystem  uevent

/sys/class/hwmon/hwmon1:
device  freq1_input  name  power  subsystem  temp1_crit  temp1_crit_hyst  temp1_input  uevent

/sys/class/hwmon/hwmon2:
device  freq1_input  name  power  subsystem  temp1_crit  temp1_crit_hyst  temp1_input  uevent

/sys/class/hwmon/hwmon3:
device  name  power  subsystem  uevent

/sys/class/hwmon/hwmon4:
device  name  power  subsystem  temp1_crit  temp1_crit_hyst  temp1_input  temp1_max  uevent

/sys/class/hwmon/hwmon5:
device  name  power  power1_crit  subsystem  uevent
```

```
# only folders hwmon1/hwmon2/hwmon4 have temp1_input
[tham@void ~]$ cat /sys/class/hwmon/hwmon1/name 
radeon
[tham@void ~]$ cat /sys/class/hwmon/hwmon2/name 
radeon
[tham@void ~]$ cat /sys/class/hwmon/hwmon4/name 
k10temp

# therefore we will use this for the temperature module
"hwmon-path": "/sys/class/hwmon/hwmon4/temp1_input"
```

# reference
```
https://github.com/Alexays/Waybar/wiki/Module:-Temperature
```
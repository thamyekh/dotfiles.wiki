> last updated: 24/09/22

```
[tham@void ~]$ sudo -s
[root@void tham]# mkdir -p /var/swap
[root@void tham]# dd if=/dev/zero of=/var/swap/swapfile bs=1G count=32 status=progress
34359738368 bytes (34 GB, 32 GiB) copied, 86 s, 398 MB/s 
32+0 records in
32+0 records out
34359738368 bytes (34 GB, 32 GiB) copied, 86.4304 s, 398 MB/s
[root@void tham]# chmod 0600 /var/swap/swapfile 
[root@void tham]# mkswap /var/swap/swapfile 
Setting up swapspace version 1, size = 32 GiB (34359734272 bytes)
no label, UUID=1b0f592d-d1cc-4a67-90a2-cad2e0e79959
[root@void tham]# swapon /var/swap/swapfile
[root@void tham]# vim /etc/fstab 
...
# append to the end
/var/swap/swapfile none swap sw 0 0

# lower swappiness and prevent swap for file searches
[root@void tham]# vim /etc/sysctl.conf 
...
# See sysctl.conf(5)
vm.swappiness=1
vm.vfs_cache_pressure=50

# now reboot
```

# verify swapfile is activated
```
[root@void tham]# free -mh
               total        used        free      shared  buff/cache   available
Mem:            14Gi       1.2Gi       1.0Gi        35Mi        12Gi        13Gi
Swap:           31Gi          0B        31Gi

# also check if zswap is enabled
[root@void tham]# dmesg | grep zswap

# check swappiness
[root@void tham]# cat /proc/sys/vm/swappiness
```

# references
```
https://www.cyberciti.biz/faq/linux-add-a-swap-file-howto/
https://help.gsr.dev/void-linux/ch01-05-finishing-installation.html#swapfile
https://serverfault.com/questions/279248/linux-where-to-put-the-swap-file
https://wiki.archlinux.org/title/Improving_performance#zram_or_zswap
https://askubuntu.com/questions/652337/why-are-swap-partitions-discouraged-on-ssd-drives-are-they-harmful
```
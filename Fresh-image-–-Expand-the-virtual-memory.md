The LicheePi Zero is great because the DDR2 SDRAM is integrated into the chip itself, but this limits its size to only 64MB:

```
# free -m
             total       used       free     shared    buffers     cached
Mem:            54          9         44          0          0          2
-/+ buffers/cache:          7         46
Swap:            0          0          0
```
Here, only 44MB are free to use, out of 54MB (the kernel itself is taking 10MB!).

This may look a lot compared to smaller MCUs with some tens of KB of RAM, but it is low compared to desktop or server machines.

It is possible to expand the size of the virtual memory beyond the actual physical memory by using a "**swap**" area (partition or file in our case), that will enable the CPU to swap in and out unused portions of the physical memory to the disk.

Once you have [[expanded the root partition and filesystem|Fresh-image-–-Expand-the-root-partition-and-filesystem]], you have enough space to do so. First, create a 128 MB swap file, format it and give it the right access rights by using:

```
# dd if=/dev/zero of=/swap bs=1M count=128
128+0 records in
128+0 records out
# mkswap /swap 
Setting up swapspace version 1, size = 134213632 bytes
# chmod 0600 /swap
```

You can now mount the swap and see its effect on available memory:

```
# swapon -a
[   89.041994] Adding 131036k swap on /swap.  Priority:-2 extents:8 across:153592k SS
# free -m
             total       used       free     shared    buffers     cached
Mem:            54         52          2          0          1         39
-/+ buffers/cache:         11         43
Swap:          127          0        127
```
If not already performed, you may now [[turn on Wi-Fi|Fresh-image-–-Turn-on-Wi-Fi]].
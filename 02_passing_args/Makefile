# 1. Name of your output module (Must match your .c file name)
obj-m += hello_world.o

# 2. PATH TO YOUR BEAGLEBONE KERNEL SOURCE
# (Do not use /lib/modules/$(shell uname -r)/build !)
KDIR = /home/paras/Paras/BBB/tmp/lib/modules/5.10.168/build

all:
# (TAB required below, not spaces)
	make -C $(KDIR) M=$(shell pwd) ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- modules

clean:
# (TAB required below, not spaces)
	make -C $(KDIR) M=$(shell pwd) clean
### InfiniBand
* The stock driver for mlx4 does not work on Cavium. A workaround is to install OFED suite (http://www.mellanox.com/page/products_dyn?product_family=26&mtag=linux_sw_drivers). Download the proper driver package, and run the following command:
```
# ./mlnxofedinstall --kernel-only --without-dkms --add-kernel-support
# reboot
```

### Dolphin
* As of November 17, 2017, the official device driver (v5.4.2) for aarch64 does not work. An in-house snapshot of 5.5.0 release candidate seems work but still experiences interrupt mishandling. The suggestion from Dolphin tech support was to turn off the global DMA by setting `ntb_disable_global_dma=1` in `/opt/DIS/lib/modules/dis_px.conf`
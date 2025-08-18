### 2. GPIO
- Disable GPIO pins.
    ```
    gpioinfo
    gpioset gpiochip0 85=0 # 利用查表
    ```
- Set a GPO and loopback to other 40-pin GPI pins and read back.
```
sudo busybox devmem 0x02448030 # print 0x45A from GPIO09
sudo busybox devmem 0x02448030 w 0x00A # change to 0x00A
sudo gpioset -m wait gpiochip0 144=1
gpioget gpiochip0 85
```
https://docs.nvidia.com/jetson/archives/r36.3/DeveloperGuide/HR/JetsonModuleAdaptationAndBringUp/JetsonAgxOrinSeries.html#pinmux-changes
    - Use devmem to read and write GPIO pins
    ```
    sudo busybox devmem 0x0c302018 # PADCTL_A14 0x0c302000 + offset 0x018
    sudo busybox devmem 0x0c302018 w 0x00000570 # write default value to address
    ```
    - Use sysfs or libgpiod to read and write GPIO pins
    ```
    sysfs不能在新的4.8 kernel使用
    只能用libgpiod的gpioget
    gpioinfo
    gpioget gpiochip0 1
    gpioset gpiochip0 1=0
    ```
    https://ttyusb0978.medium.com/%E6%8E%A7%E5%88%B6gpio%E7%9A%84%E6%96%B9%E6%B3%95-%E4%BB%A5jetson-tx2-%E7%82%BA%E4%BE%8B-ccc7b854c06f
    https://blog.csdn.net/weixin_38428827/article/details/147377298
    https://www.bilibili.com/video/BV1qtLNzYEAo

```
soc_gpio32_pq5 {
    nvidia,pins = "soc_gpio32_pq5";
    nvidia,function = "rsvd0";
    nvidia,pull = <TEGRA_PIN_PULL_NONE>;
    nvidia,tristate = <TEGRA_PIN_DISABLE>;
    nvidia,enable-input = <TEGRA_PIN_DISABLE>;
    nvidia,io-high-voltage = <TEGRA_PIN_DISABLE>;
    nvidia,lpdr = <TEGRA_PIN_DISABLE>;
};

soc_gpio33_pq6 {
    nvidia,pins = "soc_gpio33_pq6";
    nvidia,function = "rsvd0";
    nvidia,pull = <TEGRA_PIN_PULL_DOWN>;
    nvidia,tristate = <TEGRA_PIN_ENABLE>;
    nvidia,enable-input = <TEGRA_PIN_ENABLE>;
    nvidia,io-high-voltage = <TEGRA_PIN_DISABLE>;
    nvidia,lpdr = <TEGRA_PIN_DISABLE>;
};
改 PINMUX Device tree: PINMUX_CONFIG="tegra234-mb1-bct-pinmux-p3767-dp-a03.dtsi";
```
### 3. I2C
- List all I2C devices under all bus and list its name.
    ```
    i2cdetect -l
    ```
- Dump SoM EEPROM (0x50)
    ```t
    sudo i2cdump -f -y 1 0x50 # device 1
    ```
- Change I2C speed to 100K bps.
    > /boot/dtb/kernel_tegra234-p3768-0000+p3767-0005-nv-super.dtb<br>
    > 嘗試修改 /boot/extlinux/extlinux.conf 去載入 device tree<br>
    > FDT /boot/dtb/kernel_tegra234-p3768-0000+p3767-0005-nv-super.dtb (sudo chmod -R 777)<br>
    > <br>
    > 用 dtc 反編譯 dtb 檔案成為 dts 再編譯回 dtb<br>
    > 用 fdtdump fdtput fdtget 學習反編譯 dtb 和修改 dtb<br>
    ```
    *.dts 是 device tree source
    *.dtsi 是常用的 device tree source index，類似 c 語言的 .h
    *.dtb （b : blob）是 device tree blob
    *.dts 及 *.dtsi 可以看到 device tree source code
    FDT /boot/dtb/kernel_tegra234-p3768-0000+p3767-0005-nv-super.dtb    # Add this line in extlinux.conf
    dtc -I dtb -O dts -o kernel_super.dts /boot/dtb/kernel_tegra234-p3768-0000+p3767-0005-nv-super.dtb
    dtc -I dts -O dtb -o kernel_super.dtb kernel_super.dts
    FDT /home/nvidia/Code/kernel_super.dtb                              # Change this line in extlinux.conf
    # check /sys/firmware/devicetree/base/bus\@0/i2c\@3160000/clock-frequency
    ```
- (Check I2C speed)
    ```
    grep -ril "i2c" /proc/device-tree
    hexdump /proc/device-tree/bus@0/i2c@c250000/clock-frequency
    ```
    ```0000000 0600 801a # 100 MHz```
### 4. SPI
- Modify device tree
- Provide SPI register to check the device tree setting.
    > 先找40pin的SPI1_MISO，查TRM，發現TRM對應到的是PADCTL_G2_SPI1_MISO_0(0x0c301018)<br>
    > 使用devmem發現0x0c301018存的值是0x00000000，為SPI1，再查TRM內SPI1的Address為0x03210000<br>
    > 找到device tree的spi@3210000<br>
- Loopback the MOSI and MISO pin and use spidev to send and receive 4 bytes message.
    > SPI1_MOSI as input, SPI1_MISO as output<br>
    > Remember to open SPI3 pin<br>
    > run spidev_test.py<br>
    > 可以用```sudo ls -alh /sys/bus/spi/devices/```查對應的bus<br>
### 5. PCIe
- Show PCIe speed.
    ```
    sudo ls -alh /sys/bus/pci/devices/
    sudo lspci -vv | grep -i 'LnkSta'
    ```
- Fixed PCIe speed to Gen2.
    ```
    max-link-speed =<0x02>; # 失效
    max-speed               # 失效
    ```
### 6. USB
- Add new WiFi driver and connect to Internet.
    > nmcli device<br>
    > lsusb # 看裝置 (得到0bda:b82c)<br>
    > sudo apt install dkms build-essential git<br>
    > git clone https://github.com/RinCat/RTL88x2BU-Linux-Driver.git<br>
### 7. HDMI
- Enable 4K resolution. (Use device tree)
    > 沒有HDMI port，需處理40pin轉HDMI的問題，或者直接使用DP進行輸出，所以跳過
    ```
    把 p3768-0000-p3767-0000-a0.conf 的 PINMUX_CONFIG 和 PMC_CONFIG 換成
    bootloader/tegra234-mb1-bct-pinmux-p3767-hdmi-a03.dtsi
    bootloader/tegra234-mb1-bct-padvoltage-p3767-hdmi-a03.dtsi

    ```
### 8. Kernel Customized Configuration
- Enable CONFIG_USB_USBNET=m and build "Hello World" Kernel driver and build Realtek WiFi/Bluetooth kernel driver.
    - Host build (Use cross compiler to build Linux kernel.)
    - Target build
- Install customized Linux kernel into root file system.
    > public_sources/Linux_for_Tegra/source/kernel_src.tbz2/kernel/kernel-jammy-src/arch/arm64/configs/defconfig<br>
    > 加入CONFIG_USB_USBNET=m至最後一行<br>
    ```
    # hello_world.c
    #include <linux/init.h>
    #include <linux/module.h>
    #include <linux/kernel.h>

    static int __init hello_init(void)
    {
        printk(KERN_INFO "Hello World kernel module loaded!\n");
        return 0;
    }

    static void __exit hello_exit(void)
    {
        printk(KERN_INFO "Hello World kernel module unloaded!\n");
    }

    module_init(hello_init);
    module_exit(hello_exit);

    MODULE_LICENSE("GPL");
    MODULE_AUTHOR("Your Name");
    MODULE_DESCRIPTION("A simple Hello World kernel module");
    ```
    > Makefile<br>
    ```
    obj-m += hello_world.o

    KDIR := /usr/lib/modules/5.15.0-141-generic/build/

    all:
        make -C $(KDIR) M=$(PWD) modules

    clean:
        make -C $(KDIR) M=$(PWD) clean
    ```
    > 將Kernel Image, 兩個ko塞進rootfs資料夾裡面<br>
    ```
    cp kernel/kernel-jammy-src/arch/arm64/boot/Image <install-path>/Linux_for_Tegra/kernel/Image # kernel塞這裡
    ```
    > 把ko放到Linux_for_Tegra/rootfs/lib/modules/5.15.148-tegra/kernel/drviers之後<br>
    > 移動到rootfs資料夾底下，使用```sudo depmod -a -b $(realpath ./usr) 5.15.148-tegra```，之後就可以燒
### 9. Package Management
- Install CUDA package
    ```
    Using SDK Manager ... or
    sudo lshw -C system
    sudo jetson_release
    sudo apt install nvidia-jetpack
    sudo apt install cuda-toolkit-11-4 # 手動的話需要一個個找版本慢慢裝
    ```
### 10. Systemd
- Add new systemd service to support boot count.
    ```
    COUNTER_FILE="/var/lib/bootcount/count.txt"

    # 如果檔案不存在，則初始化為 0
    if [ ! -f "$COUNTER_FILE" ]; then
    mkdir -p "$(dirname "$COUNTER_FILE")"
    echo 0 > "$COUNTER_FILE"
    fi

    # 讀取目前值、累加、寫回
    count=$(cat "$COUNTER_FILE")
    count=$((count + 1))
    echo "$count" > "$COUNTER_FILE"

    # 選項：將最新值寫入系統日誌
    logger -t bootcount "Boot count is now $count"
    ```
    > sudo chmod +x  /home/nvidia/Code/boot_counter.sh
    > /etc/systemd/system/bootcount.service
    ```
    [Unit]
    Description=Boot Count Service
    After=local-fs.target

    [Service]
    Type=oneshot
    ExecStart=/usr/local/bin/boot_counter.sh
    RemainAfterExit=yes

    [Install]
    WantedBy=multi-user.target
    ```
    ```
    sudo systemctl daemon-reload
    sudo systemctl enable bootcount.service
    ```
    Reboot and check 
### 11. Root file system customization
- Minimal Root File System
- Remove X Window System packages
```
sudo ./nv_build_samplefs.sh --abi aarch64 --distro ubuntu --flavor minimal --version jammy
# in <your_L4T_root>/Linux_for_Tegra/tools/samplefs

sudo apt-get purge x11-* xserver-xorg* xinit xterm x11-utils x11-common
sudo apt install ubuntu-desktop
sudo startx
sudo systemctl enable gdm3
sudo systemctl start gdm3
```
### 12. Add new test script
- Test CPU
- Test Memory
- Test all storage interfaces.
- Test all network interfaces.
```
stress --cpu 6 --io 4 --vm 2 --vm-bytes 128M --timeout 10s
stress-ng --cpu 8 --io 4 --vm 2 --vm-bytes 128M --fork 4 --timeout 10s

sudo apt install memtester
memtester 300M 10

sudo fio -ioengine=libaio -bs=4k -direct=1 -thread -rw=read -filename=/dev/nvme0n1 -name="BS 4KB Read Test"

iperf -s
iperf -i 1 -c 172.17.17.29
iperf3 -s
iperf3 -c 172.17.17.29
```
https://blog.csdn.net/code_lyb/article/details/135840458
https://www.51cto.com/article/707986.html
https://blog.gtwang.org/useful-tools/iperf-network-bandwidth-testing-tool-tutorial/
### 13. GPU Status monitor
- Stress GPU usage.
    > apt install glmark2<br>
    > glmark2 --run-forever<br>
    > <br>
    > https://github.com/tycho/nbody<br>
    > scripts/compare-compilers<br>
    > <br>
    > https://github.com/NVIDIA/cuda-samples/tree/master/Samples/0_Introduction/matrixMul<br>
    > make and create run.sh
    ```
    while true
    do
        ./matrixMul -wA=1280 -hA=1280 -wB=2560 -hB=1280
    done
    ```
- How to monitor GPU status?
    ```
    jtop
    nvidia-smi -l
    ```
### 14. System Address Map
| SoM pin Name | IC pin Name  | Pinmux Address | Controller Address | Linux Devcie Name               |
| :----------: | :----------: | :------------: | :----------------: | :-----------------------------: |
| UART0_TXD    | UART2_TX     | 0x0243d050     | 0x03110000         | ttyS0                           |
| UART1_TXD    | UART1_TX     | 0x024300a8     | 0x03100000         | ttyTHS1                         |
| UART2_TXD    | UART3_TX     | 0x0c302010     | 0x0c280000         | ttyTHS2                         |
| I2C0_SDA     | GEN2_I2C_SDA | 0x0c302040     | 0x0c240000         | i2c-1                           |
| I2C1_SDA     | GEN8_I2C_SDA | 0x0c302018     | 0x0c250000         | i2c-7                           |
| I2C2_SDA     | GEN1_I2C_SDA | 0x02434030     | 0x03160000         | i2c-0                           |
| SPI0_MOSI    | SPI1_MOSI    | 0x0243d040     | 0x03210000         | 3210000.spi                     |
| SPI1_MOSI    | SPI3_MOSI    | 0x0243d048     | 0x03230000         | 3230000.spi                     |
| GPIO01       | SOC_GPIO32   | 0x02430068     | 0x02430000         | gpiochip0-105 line (GPIO3_PQ.05)|
| GPIO07       | SOC_GPIO19   | 0x02434080     | 0x02434000         | gpiochip0-41  line (GPIO3_PG.06)|
| GPIO09       | SOC_GPIO59   | 0x02448030     | 0x02448000         | gpiochip0-144 line(GPIO3_PAC.06)|
| GPIO11       | SOC_GPIO33   | 0x02430070     | 0x02430000         | gpiochip0-106 line (GPIO3_PQ.06)|
| GPIO12       | SOC_GPIO39   | 0x02440020     | 0x02440000         | gpiochip0-85  line (GPIO3_PN.01)|
| GPIO13       | SOC_GPIO21   | 0x02434040     | 0x02434000         | gpiochip0-35  line (GPIO3_PH.00)|
```
cd /sys/class/tty/
ls -alh
```

### 2-1. Power Mode
```
sudo /usr/sbin/nvpmodel -q
sudo /usr/sbin/nvpmodel -m 2
```
### 2-2. X Window System
- Disable auto sleep mode.
### 2-3. EEPROM
- CRC8 checksum verification.
### 2-4. Hardware Bring Up Check List
- Check Jetson Dev-Kit
### 2-5. Software Bring up Check List
- Check Jetson Dev-Kit
### 2-6. Docker
- Run l4t-base container
### 2-7. Audio
- Enable MIC
- Enable Speaker
### 2-8. CAN
- CAN loopback test
### 2-9. OTA
- Upgrade and downgrade image via OTA.
- Keep /opt folder after OTA upgrade.
### 2-10. Security
- Secure boot.
- Disk encryption.
- UEFI security.
- Security Manufacture (FSKP)
### 2-11. Root File System Redundancy
- Enable A/B file system
### 2-12. Time Sync
- Enable GPS (/dev/pps0) .
### 2-13. Boot Time Profile
- Reduce 5 second boot time.
### 2-14. Enable Linux Real Time kernel
- Apply preempt_rt patch
### 2-15. Multimedia
- Use USB camera to caputre iamge.
- Use CSI camera to caputre image.
### 2-16. Change Memroy Speed
- Change DDR speed to fixed 665.6MHz
### 2-17. Jetpack
- Upgrade Jetpack.
- Downgrade Jetpack.
### 2-18. Flash external device
- Support 32 GB USB disk.
### 2-19. Production
- Multi-box image flashing with one x86 box.
# Jetson Dev Note
## Spec overview
- [NVIDIA Jetson Orin Series](https://www.nvidia.com/zh-tw/autonomous-machines/embedded-systems/jetson-orin/)
- GA10B (Die size: 448 mm²)
## Burn in Jetson 6.2 by SD card
- [Referral Link](https://www.jetson-ai-lab.com/initial_setup_jon.html)
- Using ```balenaEtcher``` to burn-in
## Burn in Jetson 6.2 by SDK Manager
- [Referral Link](https://www.jetson-ai-lab.com/initial_setup_jon_sdkm.html)
## Burn in using Terminal
- first using sdk manager to get ```Jetson_Linux_R36.4.3_aarch64```
```
sudo ./tools/kernel_flash/l4t_initrd_flash.sh --external-device nvme0n1p1 -c tools/kernel_flash/flash_l4t_t234_nvme.xml -p "-c bootloader/generic/cfg/flash_t234_qspi.xml" --showlogs --network usb0 jetson-orin-nano-devkit-super internal
```
- [Referral Link 1](https://developer.ridgerun.com/wiki/index.php/How_to_flash_and_boot_a_Jetson_from_NVMe_SSD)
- [Referral Link 2](https://docs.nvidia.com/jetson/archives/r36.4.3/DeveloperGuide/IN/QuickStart.html#jetson-modules-and-configurations)
## Recovery mode
### Enter
1. Jumper connect to pin9 & pin10
2. Connect power supply
3. Remove Jumper
### Check
- If device in recovery mode, we can use USB-C to connect it and use lsusb to check it.
    ```
    Bus 003 Device 011: ID 0955:7523 NVIDIA Corp. APX
    ```
### When to use
- bootloader related (flash OS)
- Reset factory settings
## Jetson Orin Nano Super
- Power plan: ```MAXN SUPER```
- This is 25W OC Mode
## Tegra stats Log
```
tegrastats --interval <int> --logfile <out_file> &
```
```
11-21-2023 13:00:40 RAM 655/7620MB (lfb 3x4MB) SWAP 0/3810MB (cached 0MB) CPU [22%@729,2%@729,1%@729,0%@729,2%@729,1%@729] GR3D_FREQ 0% cpu@43.812C soc2@42.968C  soc0@43.75C gpu@44.062C tj@44.062C soc1@43.281C VDD_IN 3164mW/3148mW VDD_CPU_GPUU_CV 526mW/534mW VDD_SOC 1053mW/1053mW
```
https://docs.nvidia.com/jetson/archives/r34.1/DeveloperGuide/text/AT/JetsonLinuxDevelopmentTools/TegrastatsUtility.html
## ```/etc/nv_tegra_release``` Context
- Means 36.4.3 -> JetPack 6.2
    ```
    # R36 (release), REVISION: 4.3, GCID: 38968081, BOARD: generic, EABI: aarch64, DDATE: Wed Jan  8 01:49:37 UTC 2025

    # KERNEL_VARIANT: oot
    TARGET_USERSPACE_LIB_DIR=nvidia
    TARGET_USERSPACE_LIB_DIR_PATH=usr/lib/aarch64-linux-gnu/nvidia
    ```
    https://developer.nvidia.com/embedded/jetpack-archive
# Ubuntu Usage
## SSH
- Using ssh to access Jetson: ```ssh 192.168.55.1```
- CPU check: ```cat /proc/cpuinfo```, ```lscpu```
- GPU check: ```nvidia-smi```
- Disk check (storage and partition):
    ```t
    df -h
    lsblk
    sudo blkid
    gdisk # 針對gpt類型的硬碟做partition
    sgdisk
    ```
- 滾到最底```ctrl+shift+.```
- Connect to dev kit```nvidia@192.168.55.1```
## Minicom
- Install
    ```
    sudo apt –get install –y minicom
    ```
- TTL
    ```
    sudo minicom -s
    # then edit 'ttyUSB'
    ```
    - Speed set 115200 (traditional speed rate, 30x)
    UCB-C
    - edit ```ttyACM0```
    # dmesg

# Task
10. 嘗試去編譯一下 Linux kernel and device tree for jetpack 6.2
```
sudo ./tools/l4t_flash_prerequisites.sh

wget https://developer.nvidia.com/downloads/embedded/l4t/r36_release_v4.3/sources/public_sources.tbz2
tar xf kernel_src.tbz2
tar xf kernel_oot_modules_src.tbz2
tar xf nvidia_kernel_display_driver_source.tbz2

mkdir $HOME/l4t-gcc
cd $HOME/l4t-gcc
wget https://developer.nvidia.com/downloads/embedded/l4t/r36_release_v3.0/toolchain/aarch64--glibc--stable-2022.08-1.tar.bz2
export CROSS_COMPILE=$HOME/l4t-gcc/aarch64--glibc--stable-2022.08-1/bin/aarch64-buildroot-linux-gnu-

make -C kernel
# distract rootfs
export INSTALL_MOD_PATH=~/Documents/Jetson/linux-nvidia/Linux_for_Tegra
sudo -E make install -C kernel
cp kernel/kernel-jammy-src/arch/arm64/boot/Image ~/Documents/Jetson/linux-nvidia/Linux_for_Tegra/kernel/Image
cd /Documents/Jetson/linux-nvidia/Linux_for_Tegra/source
export IGNORE_PREEMPT_RT_PRESENCE=1
export CROSS_COMPILE=$HOME/l4t-gcc/aarch64--glibc--stable-2022.08-1/bin/aarch64-buildroot-linux-gnu-
export KERNEL_HEADERS=$PWD/kernel/kernel-jammy-src
```
11. 學習一下 jtop 怎麼看 怎麼使用
    ```
    sudo pip install jetson-stats
    sudo jtop
    ```
12. 嘗試用 wget 去抓取 SDK 和 Rootfs 組合起來變成 BSP
13. 嘗試 l4t_default_user.sh 去建立預設使用者，跳過燒錄完後的使用者設定部分，直接進到桌面
    ```
    mkdir -p JetsonOrin
    wget https://developer.nvidia.com/downloads/embedded/l4t/r36_release_v4.3/release/Jetson_Linux_r36.4.3_aarch64.tbz2
    tar -xpvf Jetson_Linux_r36.4.3_aarch64.tbz2 -C JetsonOrin

    wget https://developer.nvidia.com/downloads/embedded/l4t/r36_release_v4.3/release/Tegra_Linux_Sample-Root-Filesystem_r36.4.3_aarch64.tbz2
    sudo tar -xpvf Tegra_Linux_Sample-Root-Filesystem_r36.4.3_aarch64.tbz2 -C JetsonOrin/Linux_for_Tegra/rootfs/
    sudo ./JetsonOrin/Linux_for_Tegra/apply_binaries.sh

    sudo tools/l4t_create_default_user.sh -u {USERNAME} -p {PASSWORD} -n {HOSTNAME} --accept-license
    ```
    [Reference](https://echomav.github.io/docs/latest/compile_l4t/#create-the-default-user)
14. 嘗試用一下 gpioinfo gpioset goioget 去控制 gpio
```
gpioinfo
gpioget gpiochip0 1
gpioset gpiochip0 1=0
```
15. 從 Jetson download center 抓 orin nano Devkit 的 pinmux excel 下來，看一下 40 pin 怎麼對到 excel 裡的個欄位
```
https://developer.nvidia.com/embedded/learn/jetson-orin-nano-devkit-user-guide/hardware_spec.html
https://developer.nvidia.com/embedded/downloads#?search=pinmux
```
16. 學會使用 i2cdtect i2cdump i2cset i2cget
17. 使用 i2cdump 引出出 SoM 上的 0x50 的 eeprom 和 ina3221 電壓讀取的晶片
```
i2cdetect -l
sudo i2cdetect -r -y 1 # -r = read command
sudo i2cdump -f -y 0 0x50 # device 0
sudo i2cset -f -y 0 0x50 0x12 5
sudo i2cget -y 0 0x50 0x12

1. 裝置描述（Device Description）：
- 裝置的資訊通常會被儲存在裝置樹（Device Tree）或其他的裝置描述格式中。 裝置描述包含了裝置的ID、功能、資源（I/O地址、中斷等）等相關資訊。
2. 驅動匹配（Driver Matching）：
- I2C可能會出現沒有ID的情況，因此只能用bus address去抓deivce，有時候可能會因此驅動到不應該驅動的裝置
- 驅動程式會根據裝置描述中的資訊，來匹配它自己支援的裝置。 匹配的機制通常是通過比較裝置的ID（例如：Vendor ID, Device ID）或裝置的特性等。
3. 裝置探測（Probe）：
- 當驅動程式找到匹配的裝置時，它會執行probe函數。 Probe函數會初始化裝置，例如：配置資源、設定驅動的內部狀態、啟動裝置等。
4. 裝置管理（Device Management）：
- Linux系統的裝置管理機制會負責將裝置和驅動程式連結起來，並提供裝置操作介面（例如：Sysfs）給使用者空間。
```
> Amazon 的客製化主板 MIC-733R 32G Jetpack 5.1.3 需要上 PCN211461 Patch，因為 AGX Orin 換新的 DRAM
18. 瞭解一下怎麼從 https://developer.nvidia.com/embedded/downloads 下載 PCN211461 文件
19. 瞭解一下怎麼從 https://developer.nvidia.com/embedded/jetson-pcn-center 下載 PCN211461 的 Patch
20. 從 PCN 文件瞭解一下，SoM 做了那些更動
21. 從 PCN 文件瞭解一下，從什麼時候開始 SoM 會包含新的 DRAM 更動
22. 從 PCN 文件瞭解一下，哪些 Jetpack 版本會受影響，哪些較新版本是自帶 Patch 的
```
Manufacturing BOM addition of new memory: 
- Addition of DRAM: Micron MT62F1G64D4EK-023 WT:C
- Addition of eMMC : Kingston EMMC64GB-TY29-5B111
大於等於699-13701-0004-502會受影響
Jetpack 5.1.4 / BSP 35.6 or Jetpack 6.1 / BSP 36.4 or later releases of Linux for Tegra (L4T) will include the required change.
```

```
# 改 cvb_eeprom
https://docs.nvidia.com/jetson/archives/r36.3/DeveloperGuide/HR/JetsonModuleAdaptationAndBringUp/JetsonAgxOrinSeries.html?highlight=cvb_eeprom_read_size#mb2-configuration-changes

# 製作no flash
sudo ./tools/kernel_flash/l4t_initrd_flash.sh --no-flash --massflash 5 --network usb0 --external-device nvme0n1p1 -c tools/kernel_flash/flash_l4t_t234_nvme.xml -p "-c bootloader/generic/cfg/flash_t234_qspi.xml" jetson-orin-nano-devkit internal
sudo ./tools/kernel_flash/l4t_initrd_flash.sh --no-flash --massflash 5 --network usb0 jetson-agx-orin-devkit internal

sudo apt update
sudo apt install nfs-kernel-server

sudo ufw status
sudo ufw allow from fc00:1:1:0::2 to any port nfs
sudo ufw allow from fc00:1:1::/48 to any port nfs
sudo ufw allow from fc00:1:1::/48 to any port 111 proto tcp
sudo ufw allow from fc00:1:1::/48 to any port 111 proto udp
sudo ufw allow from fc00:1:1::/48 to any port 22 proto tcp
sudo ufw allow from any port nfs to fc00:1:1:0::2
sudo ufw allow from any port nfs to fc00:1:1::/48

sudo ./tools/kernel_flash/l4t_initrd_flash.sh --flash-only --massflash 5 --network usb0
```


# Remember!
```
sudo /opt/nvidia/jetson-io/jetson-io.py # 用來配置jetson 40pin設定
```

# Build Training Platform
- Python virtualnev
    ```t
    pip3 install virtualenv
    virtualenv env01
    source activate # enter env01/bin first
    deactivate

    ## 查詢環境lsvirtualenv
    ## 建立環境mkvirtualenv (環境名稱)
    ## 複製環境cpvirtualenv (原有環境) (新環境名稱)
    ## 刪除環境rmvirtualenv (環境名稱)
    ## 使用環境workon (環境名稱)
    ```

- 安裝Jetpack相關檔案
sudo apt-get install -y nvidia-jetpack
https://docs.nvidia.com/deeplearning/frameworks/install-pytorch-jetson-platform/index.html#benefits
- NVIDIA matrixMul
https://github.com/NVIDIA/cuda-samples/tree/master/Samples/0_Introduction/matrixMul
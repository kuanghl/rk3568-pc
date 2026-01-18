### firefly_rk3568_SDK使用。

- [ROC-RK3568-PC](https://www.t-firefly.com/doc/download/107.html)：固件资源。
- [ROC-RK3568-PC](https://www.t-firefly.com/product/industry/rocrk3568pc.html?theme=pc)：板卡型号。

#### 一、串口配置。

- [rk3568-pc前言](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC/preface.html)：支持的OS版本及当前版本。
- [rk3568-pc介绍](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC/started.html)：硬件资源介绍。
- [rk3568串口调试参考](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC/debug.html)：串口硬件选择及串口配置。

1. wsl2环境配置及串口配置。

```sh
# wsl2中配置windows --> ubuntu串口
# wsl2中使用windows串口参考：https://blog.csdn.net/MakerElf/article/details/144325977
# 1. 安装和设置usbipd
# 2. 使用powershell扫描串口
usbipd list

# FT232RL串口名称如下：
# 3-1    0403:6001  USB Serial Converter                                          Not shared
# CP2104串口名称如下：
# 3-1    10c4:ea60  Silicon Labs CP210x USB to UART Bridge (COM5)                 Not shared

# 3. 将串口设备共享到wsl2中，状态（STATE）：Not shared --> Shared
usbipd bind --busid 3-1

# 4. 将串口设备连接到wsl2中，状态（STATE）: Shared --> Attached
# ！！！注意：只要设备连接到WSL2，Windows就无法使用它。一旦连接到WSL2，您就可以在任何WSL2发行版中使用该设备。
usbipd attach --wsl --busid 3-1

# 5. wsl2中扫描该串口设备
ls /dev/ttyUSB*

# 6. 按照firefly rk3568串口调试参考使用串口

# 7. 串口设备的逆操作如下
usbipd detach --busid 3-1
usbipd unbind --busid 3-1
```

2. firefly rk3568串口调试参考。

```sh
# ubuntu安装串口助手
sudo apt-get install minicom

# 扫描串口设备
ls /dev/ttyUSB*
# /dev/ttyUSB0

# 1. sudo minicom -s打开串口调试助手，提示CTRL-A Z是转义键，按Ctrl-a然后再按Z就可以调出帮助菜单
# minicom参考配置：https://blog.csdn.net/yinminsumeng/article/details/128931916
# 2. sudo minicom -s打开串口，按Ctrl-a然后再按Z退出
sudo minicom -s
# sudo minicom -D -s /dev/ttyUSB0 -b 1500000
# 3. 配置如下
# Machine-generated file - use "minicom -s" to change parameters.
pu port             /dev/ttyUSB0
pu baudrate         1500000
pu bits             8
pu parity           N
pu stopbits         1
pu rtscts           No 

# minicom查看之前的配置文件
ls /etc/minicom
```

#### 二、升级和烧写固件。

![rk3568启动模式参考图](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC/_images/working_mode.png)

- [更新固件介绍](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC/01-bootmode.html)：介绍ROC-RK3568-PC的烧写方式和场景。
- [使用USB线缆升级固件](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC/03-upgrade_firmware.html)：使用自带的type-c接口直接烧录。
- [MaaskRom模式](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/04-maskrom_mode.html): 设备变砖的最后一道防线，需要小心操作。
- [切换升级存储器](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/03-upgrade_firmware_with_flash.html): EMMC和flash固件存储器选中。
- [使用SD卡升级固件](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/05-upgrade_firmware_sd.html): 只支持Windows，将固件写入SD中进行引导。

1. **Normal模式和升级模式。**

|工作模式|Normal 模式|升级模式|
|-----|-----|-----|
|启动介质|eMMC 接口/SDMMC 接口|
|描述|Normal 模式就是正常的启动过程，各个组件依次加载，正常进入系统。|目前支持3种升级模式，各有优缺点：<br> 1. [MaskRom 升级模式](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/04-maskrom_mode.html) <br> 2. [Loader 升级模式](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/loader_mode.html) <br> 3. [SD 升级模式](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/05-upgrade_firmware_sd.html)|

2. **其中升级模式中，不同升级模式之间的对比：**

|升级模式|[MaskRom 升级模式](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/04-maskrom_mode.html)|[Loader 升级模式](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/loader_mode.html)|[SD 升级模式](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/05-upgrade_firmware_sd.html)|
|---|---|---|---|
|简单描述| 1. 使用USB线将主板连接到电脑上；<br> 2. 硬件操作使板子进入升级模式；<br> 3. 在PC上使用USB升级单板固件。|1. 使用USB线将主板连接到电脑上；<br> 2. 软件或按键操作使板子进入升级模式；<br> 3. 在PC上使用USB升级单板固件。|1.通过升级卡制作工具，将MicroSD卡制作为升级卡；<br> 2. 将升级卡插入主板，上电开机，机器自动执行升级。|
|连接方式|USB|USB|TF卡（少数为SD卡槽）|
|升级工具 <br> Windows PC <br> Linux PC|[Windows 上升级固件](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/Windows_upgrade_firmware.html) <br> [Linux 上升级固件](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/Linux_upgrade_firmware.html)|[Windows 上升级固件](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/Windows_upgrade_firmware.html) <br> [Linux 上升级固件](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/Linux_upgrade_firmware.html)|[Windows 上制作升级卡](https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC-SE/05-upgrade_firmware_sd.html) <br> 不支持|
|进入方法|需要硬件操作|按键或软件进入|上电直接进入|
|使用条件|硬件操作进入|能正常使用uboot|无|
|使用场景推荐|1. 当板子无法正常启动时候；<br> 2. 在切换烧写Linux和Android固件的情况下。|1. 有完整uboot或能正常进入系统；<br> 2. 需要单独烧写分区(uboot或boot分区等)。|1. 工人操作方便，适合产品批量生产时候；<br> 2. 产品定型后升级，方便最终客户操作。|
|优点|1. 最基本的烧写方式；<br> 2. 非固件和硬件问题，一般都能成功烧写；<br> 3. 不需要uboot支持，拯救变砖的单板；<br> 4. 支持跨系统升级(Linux和安卓等)。|1. 烧写效果MaskRom 升级模式差不多；<br> 2. 能单独烧写分区；<br> 3. 进入loader模式方便。|1. 操作方便，只需插卡启动；<br> 2.集合了MaskRom 升级模式的优点。|
|缺点|1. 进入方式麻烦，不适难拆除外壳的产品；<br> 2. 烧写分区表麻烦，较难单独烧写分区；<br> 3. 需要完全擦除设备再烧写。|1. 需要完整的loader(通常指uboot)；<br> 2. 跨系统升级需要完全擦除设备再烧写。|1. 需要合成完整固件。|

```sh
# ROC-RK3568-PC的ubuntu移植参考文档：https://lixiaogang03.github.io/2025/03/26/RK3568-Ubuntu%E7%A7%BB%E6%A4%8D/
# 出厂默认的Android系统换为Ubuntu系统：https://dev.t-firefly.com/thread-124315-1-1.html
# 1. 将ROC-RK3568-PC不同存储器的升级固件做一个映射表
# 编译成功后将会在 rockdev/ 目录下生成如下镜像文件
MiniLoaderAll.bin       # 引导 uboot、检测启动方式
parameter.txt           # 系统分区表、内核传参
uboot.img               # 引导系统分区
trust.img               # ARM TrustZone 特性分区
misc.img                # 记录 recovery 升级信息
boot.img                # 内核、设备树、logo 分区
recovery.img            # 恢复还原分区
rootfs.img              # 根文件系统分区
oem.img                 # 存放 OEM 资源分区
update-***.img          # 带日期后缀的完整固件 用于整包烧写

# todo...

# others
# sdk的一些私有配置：https://blog.csdn.net/taoshiwu/article/details/142487149
```

#### 三、Linux开发

1. Linux SDK解包和环境搭建

```sh
# 编译固件依赖环境
sudo apt update
sudo apt install -y repo git python

# 解压Linux SDK

# 1. 新建firefly_rk3588_SDK目录并解压到指定目录，恢复解压的SDK
cd rk356x_linux5.10_release_20241220_v1.4.0c
sudo chmod +x ./sdk_tools.sh
mkdir ../firefly_rk3588_SDK
./sdk_tools.sh --unpack -C ../firefly_rk3588_SDK
./sdk_tools.sh --sync -C ../firefly_rk3588_SDK

# 2. 使用repo同步并更新SDk
cd ../firefly_rk3588_SDK
.repo/repo/repo sync -l
.repo/repo/repo start firefly --all
.repo/repo/repo sync -c --no-tags

# 3. 后续更新SDK，只需要执行以下指令
cd ../firefly_rk3588_SDK
.repo/repo/repo sync -c --no-tags
```

2. 编译环境搭建

```sh
# 方式1：直接安装环境
sudo apt-get install repo git ssh make gcc libssl-dev liblz4-tool \
expect g++ patchelf chrpath gawk texinfo chrpath diffstat binfmt-support \
qemu-user-static live-build bison flex fakeroot cmake \
unzip device-tree-compiler python-pip ncurses-dev python-pyelftools

# 方式2：docker搭建，dockerfile如下
# ubuntu上部署docker环境可以参考：https://blog.csdn.net/weixin_44355653/article/details/140267707
# docker源切换参考：https://juejin.cn/post/7447180053975302180
sudo apt-get remove docker docker-engine docker.io containerd runc  # 卸载老版本的docker
sudo apt-get install ca-certificates curl gnupg lsb-release         # 安装docker依赖
curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu/gpg | sudo apt-key add - # 配置 Docker GPG 密钥，使用清华源
sudo add-apt-repository "deb [arch=amd64] https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu $(lsb_release -cs) stable" # 配置清华源Docker镜像
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin # 安装Docker
sudo apt install docker-compose # 安装docker-compose
sudo usermod -a -G docker $USER   # 添加Docker的用户组为kuanghl
sudo reboot # 添加后重启

# Docker使用
systemctl start docker
sudo apt-get -y install apt-transport-https ca-certificates curl software-properties-common
service docker restart
sudo docker run hello-world

# Docker版本和镜像查看
sudo docker version
sudo docker images
```

```dockerfile
# firefly Linux SDK env
FROM ubuntu:18.04
MAINTAINER firefly "service@t-firefly.com"

ENV DEBIAN_FRONTEND=noninteractive

RUN cp -a /etc/apt/sources.list /etc/apt/sources.list.bak
RUN sed -i 's@http://.*ubuntu.com@http://repo.huaweicloud.com@g' /etc/apt/sources.list

RUN apt update

RUN apt install -y build-essential crossbuild-essential-arm64 \
	bash-completion vim sudo locales time rsync bc python

RUN apt install -y repo git ssh libssl-dev liblz4-tool lib32stdc++6 \
	expect patchelf chrpath gawk texinfo diffstat binfmt-support \
	qemu-user-static live-build bison flex fakeroot cmake \
	unzip device-tree-compiler python-pip ncurses-dev python-pyelftools \
	subversion asciidoc w3m dblatex graphviz python-matplotlib cpio \
	libparse-yapp-perl default-jre patchutils swig expect-dev u-boot-tools

RUN apt update && apt install -y -f

# language support
RUN locale-gen en_US.UTF-8
ENV LANG en_US.UTF-8

# switch to a no-root user
RUN useradd -c 'firefly user' -m -d /home/firefly -s /bin/bash firefly
RUN sed -i -e '/\%sudo/ c \%sudo ALL=(ALL) NOPASSWD: ALL' /etc/sudoers
RUN usermod -a -G sudo firefly

USER firefly
WORKDIR /home/firefly
```
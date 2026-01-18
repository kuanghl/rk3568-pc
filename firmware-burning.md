#### 烧录前必看 

1. 设备进入 Maskrom 模式后，请先切换升级存储器，详细看链接 https://wiki.t-firefly.com/zh_CN/ROC-RK3568-PC/03-upgrade_firmware_with_flash.html
2. rk3566/rk3568 烧写异常问题，详细看链接 https://dev.t-firefly.com/thread-104417-1-1.html

#### 烧录固件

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
```
# n66droid — iPhone 6s Plus (iPhone8,2 / n66) · Android 17

内核 7.3.0-rc1+（By OrchardLinux） · LineageOS 24.0 UNOFFICIAL（snowcastle） · 2026-12 版

n66droid 是这套移植的**运行环境**：iOS 侧的引导器（palera1n）、Pongo 控制台（pongoterm）、
启动镜像与设备树（tools/boot）、GPU 与触摸运行时组件（tools/gpu、tools/touch），
以及 Android 系统镜像的投放位（preboot/）。


---

## 一、仓库内容

```
n66droid/
├── palera1n/
│   └── palera1n                 引导器（checkm8，进 PongoOS）
├── pongoterm/
│   ├── pongoterm.c              Pongo 控制台源码
│   ├── Makefile                 编译入口（Linux 自动加 -DUSE_LIBUSB=1 -lusb-1.0）
│   └── *.py                     通过 Pongo 干活的辅助脚本
├── preboot/
│   ├── active                   slot 标记文件（40 位十六进制，无换行）
│   └── android/
│       ├── system.img           2,267,561,984 B
│       ├── vendor.img             196,116,480 B
│       ├── vendor_dlkm.img        536,870,912 B
│       └── firmware/
│           ├── apple/           aop-s8000.bin, aop-s8000-ext.bin, gfx-s8003.bin,
│           │                    n66-fwstart.z2fw, s8000-smartio.bin, vxd-deva.bin
│           └── brcm/            BCM*.hcd（蓝牙）, brcmfmac4350* 相关 bin/clm/txcap/txt（Wi-Fi）
├── tools/
│   ├── boot/
│   │   ├── m1n1-boot-n66.bin    启动镜像（m1n1 + 设备树 + 内核，cma=512M）
│   │   ├── Image.73gpu          内核 Image（24 MB，可自行重打包）
│   │   ├── m1n1.bin             m1n1 本体
│   │   ├── s8000-n66.dtb        基础设备树
│   │   └── s8000-n66-touch.dtb  带触摸校准（apple,z2-cal-blob）的设备树
│   ├── gpu/
│   │   ├── libEGL.so            Mesa EGL（strip）
│   │   ├── libGLESv2.so         Mesa GLES（strip）
│   │   ├── libgallium_dri.so    Mesa Gallium/Zink 驱动（strip）
│   │   └── libvulkan_powervr.so PowerVR Vulkan ICD（strip）
│   ├── touch/
│   │   └── n66-fwstart.z2fw     触摸控制器固件
│   └── scripts/
│       ├── enable_gpu.sh        GPU 一键部署
│       ├── setup_touch.sh       触摸一键启用
│       ├── set_cpu_freq.sh      频率设置
│       └── verify.sh            状态自检
├── SHA256SUMS.txt
└── README.md
```

文件完整性校验

```bash
sha256sum -c SHA256SUMS.txt
```

只校验已放进仓库的部分时，按目录过滤：

```bash
grep '  tools/' SHA256SUMS.txt | sha256sum -c -
```

---

## 二、主机依赖

```bash
# Debian / Ubuntu
sudo apt install clang libusb-1.0-0-dev usbutils \
                 libimobiledevice-utils rsync openssh-client adb
```

`clang` 与 `libusb-1.0-0-dev` 是必需的：本仓库唯一的发送工具是 pongoterm，必须现编。
macOS 主机只需 `libusb`（`brew install libusb`），并给 palera1n 带上 `DYLD_LIBRARY_PATH`（见 4.2）。

---

## 三、安装到设备

### 3.1 目标位置

Android 镜像存放在 APFS 容器的独立卷中，该卷根目录结构必须是：

```
<APFS Android 卷根>/
├── active
└── android/
    ├── system.img
    ├── vendor.img
    ├── vendor_dlkm.img
    └── firmware/
```

在系统运行时可从 Android 侧确认挂载点：

```bash
adb shell cat /proc/mounts | grep generic_init/android
```

### 3.2 写入

普通未越狱的 iOS 没有 sshd，必须先进入带 OpenSSH 的 rootless 环境（palera1n 或 Dopamine），
再用 UsbMux 把 22 端口转发到主机：

```bash
iproxy 2222 22          # 保持运行
```

另开一个终端，从仓库根目录推送：

```bash
scp -P 2222 -r preboot/active preboot/android root@localhost:/private/preboot/
```

写入后校验（设备侧）：

```bash
ssh -p 2222 root@localhost \
  'cd /private/preboot; ls -l; cat active; wc -c active; ls -l android; find android/firmware -type f | wc -l'
```

`active`必须与 `android/` 同级存在，且与 `/private/preboot` 下同名 slot 目录一致。
注意不要多套一层目录：落点应是 `<卷根>/android`，而不是 `<卷根>/preboot/android`。

> `system.img` 为只读 EROFS + AVB 校验，请勿修改其内容；运行期改动均发生在 `/data`。

---

## 四、启动

设备为 checkm8 链式启动，需要一台 USB 主机（macOS/Linux）执行。

### 4.1 进入 DFU

1. 按住 **电源键 + Home 键** 10 秒
2. 松开电源键，**继续按住 Home 键** 8 秒
3. 松开，屏幕保持全黑

主机确认设备已进入 DFU：

```bash
lsusb | grep 05ac:1227
```

### 4.2 第一阶段：进入 PongoOS

```bash
sudo pkill -9 -f palera1n
sudo ./palera1n/palera1n -p
```

- macOS 主机加 `env DYLD_LIBRARY_PATH=/usr/local/lib`

确认 PongoOS 已枚举：

```bash
lsusb | grep 05ac:4141
```

若失败手机需**长按电源 + Home 完整断电**后重新进 DFU

### 4.3 第二阶段：发送启动镜像

先编译 pongoterm（产物 `pongoterm/pongoterm`）：

```bash
make -C pongoterm
```

编译失败多半是缺头文件，报 `fatal error: libusb-1.0/libusb.h: No such file or directory`，
装 `libusb-1.0-0-dev` 后重跑即可。

再发送并 bootm：

```bash
printf '/send tools/boot/m1n1-boot-n66.bin\nbootm\n' | ./pongoterm/pongoterm
```

期望输出：

```
connected to PongoOS
uploaded <size> bytes
sent: bootm
```

> 两个阶段必须**分开执行**。若把 `palera1n` 与发送合并为一条流程，PongoOS 可能尚未就绪，
> 会得到 `control upload-size failed` 或 `command failed: -4`；此时该 PongoOS 实例已不可用，需重新进入 DFU。

### 4.4 等待开机

约 40~90 秒后设备进入 Android：

```bash
adb devices
```

---

## 五、开机后配置

以下操作在每次重启后都需要重新执行（均为运行时改动）。

### 5.1 设置 CPU 频率

```bash
adb push tools/scripts/set_cpu_freq.sh /data/local/tmp/
adb shell sh /data/local/tmp/set_cpu_freq.sh 1200000
```

或直接写节点：

```bash
adb shell 'echo 1200000 > /sys/devices/system/cpu/cpufreq/policy0/scaling_max_freq'
```

可用频点：

```
300000 396000 600000 912000 1200000 1512000 1800000
```

参考功耗（屏幕关闭）：

| 频率 | 电流 |
|---|---|
| 600 MHz | ≈ -50 mA |
| 1200 MHz | ≈ -90 mA |
| 1512 MHz | 视负载，可达 -800 mA |

### 5.2 启用 GPU 渲染

```bash
adb shell 'mkdir -p /data/local/tmp/gpu'
adb push tools/gpu/libEGL.so            /data/local/tmp/gpu/
adb push tools/gpu/libGLESv2.so         /data/local/tmp/gpu/
adb push tools/gpu/libgallium_dri.so    /data/local/tmp/gpu/
adb push tools/gpu/libvulkan_powervr.so /data/local/tmp/gpu/
adb push tools/scripts/enable_gpu.sh    /data/local/tmp/
adb shell sh /data/local/tmp/enable_gpu.sh
```

脚本完成后**必须重启 SurfaceFlinger**（`start` 对已运行的服务不生效）：

```bash
adb shell 'stop surfaceflinger; sleep 1; start surfaceflinger'
```

验证：

```bash
adb shell 'dumpsys SurfaceFlinger | grep ^GLES:'
# GLES: Mesa, zink Vulkan 1.2(PowerVR Apple A9 (IMAGINATION_OPEN_SOURCE_MESA)), OpenGL ES 3.1 Mesa ...
```

### 5.3 启用触摸

```bash
adb shell 'mkdir -p /data/local/tmp/fw/apple'
adb push tools/touch/n66-fwstart.z2fw /data/local/tmp/fw/apple/
adb push tools/scripts/setup_touch.sh /data/local/tmp/
adb shell sh /data/local/tmp/setup_touch.sh
```

验证：

```bash
adb shell ls /dev/input/            # event0（触摸）+ event1
adb shell dmesg | grep apple-z2     # family / sensor / surface 三行
```

### 5.4 一键自检

```bash
adb push tools/scripts/verify.sh /data/local/tmp/
adb shell sh /data/local/tmp/verify.sh
```

输出包含：渲染器、GPU 电源状态、输入设备、CMA、CPU 频率、电池。

---

## 六、常见问题

### 6.1 屏幕全黑但系统仍在运行

表现为 `adb` 可连、进程正常，但屏幕无显示。检查：

```bash
adb shell cat /sys/class/graphics/fb0/blank
```

若为 `4`（powerdown），恢复：

```bash
adb shell 'echo 0 > /sys/class/graphics/fb0/blank'
```

可通过延长息屏时间降低触发概率：

```bash
adb shell 'settings put system screen_off_timeout 1800000'
```

### 6.2 充电电流偏低

本内核的 USB 控制器驱动未实现 BC1.2/DCP 充电器类型检测，输入电流按标准下行口
（SDP，500 mA）处理，`/sys/class/power_supply/usb/current_max` 上限为 500000 且只读。
系统运行时功耗接近或超过该上限时会呈净放电。

建议：低电量时优先关机充电；开机使用前确保电量高于 15%。

### 6.3 首次开机较慢

首次启动会执行 `dex2oat`（1~2 分钟），此阶段电流较高。低电量设备可能因此关机；
建议电量 ≥ 15% 再开机。

### 6.4 启动日志反复出现 Missing block device

```
Missing block device for firmware dir
Missing block device for android dir
SELinux is disabled, skipping restorecon
```

最后一条是该移植系统的正常输出，可忽略；前两条说明内核按约定找不到 `android` / `firmware`
对应的块设备。按顺序排除：

```bash
# 1) iOS 侧：结构与内容是否正确
ssh -p 2222 root@localhost \
  'cd /private/preboot; ls -l; cat active; wc -c active; ls -l android; find android/firmware -type f | wc -l'

# 2) 卷根是否就是 /private/preboot（独立 APFS 卷时不是）
ssh -p 2222 root@localhost 'mount | grep -iE "android|preboot"'
# Android 运行中也可从另一侧确认
adb shell cat /proc/mounts | grep generic_init/android
```

常见成因：`active` 与 `android/` 不同级（多了 `preboot/` 一层）、`active` 被清空或改坏
（须为 40 个十六进制字符、无换行、不能带 CRLF）、只推了三个 `.img` 没推 `firmware/`、
镜像尺寸与分发包不一致、写入的不是 Android 卷根。

### 6.5 日志中的已知提示

```
zink: depth attachment/format mismatch (continuing)
zink: stencil attachment/format mismatch (continuing)
```

驱动未上报全部 stencil 格式时的保护性告警，不影响渲染。

```
WARNING: drivers/gpu/drm/imagination/pvr_vm.c pvr_vm_unmap_all
```

应用进程退出时 PowerVR 驱动的清理告警，目前未观察到实际影响。

---

## 七、包含的修复

| 项目 | 文件 | 说明 |
|---|---|---|
| gralloc 后端识别 | `libEGL.so` | Mesa 仅接受 `"GBM Memory Allocator"` 模块名，而本平台 gralloc HAL 名为 `"Graphics Memory Allocator Module"`，此前退化为启发式解析（stride/format 推断），导致 EGL 窗口表面偶发创建失败 |
| Zink 断言 | `libgallium_dri.so` | `begin_rendering()` 中 depth/stencil 格式不一致时由 `assert` 终止进程，改为记录一次告警后继续 |
| CMA 容量 | 启动参数 | `cma=512M`，同时库文件经过 strip（110 MB→20.8 MB、83 MB→14.6 MB），避免页缓存占满 CMA 区域 |
| Vulkan 放行 | `libvulkan_powervr.so` | 默认允许非 conformant 设备枚举；设置 `PVR_REQUIRE_CONFORMANT=1` 可恢复严格模式 |
| 触摸固件加载 | 设备树 + 固件 | 触摸控制器在启动早期（0.45 s）探测，早于 `/vendor` 挂载，改为运行时指定固件路径后重新绑定；设备树包含 `apple,z2-cal-blob` 校准数据 |

稳定性实测（1200 MHz，512 MB CMA）：连续 60 秒采样，SystemUI 进程号不变，
无 `hwui` 中止、无 `no surface` 崩溃、无临时资源分配失败。

---

## 八、已知问题

1. **R8_UNORM 4× MSAA** 的临时渲染目标可能创建失败（PowerVR 仅对 4 字节色格式开放 4×），
   失败时跳过当帧绘制（表现为偶发缺帧），不会崩溃。日志：
   `ZINK: transient resource failed: fmt=PIPE_FORMAT_R8_UNORM samples=4`
2. 充电输入电流受限于 500 mA（见 6.2），需内核补充充电器类型检测。
3. GPU / 触摸配置为运行时改动，重启后失效，需按第五节重新执行。

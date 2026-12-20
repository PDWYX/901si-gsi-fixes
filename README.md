# 901si GSI 修复模块

给 **SoftBank 901si**（KYV41 同平台，高通 msm8909 + Adreno 304）刷 **Android 9 GSI** 之后用的一套 Magisk 修复模块。共 5 个模块，彼此独立，可以只装需要的；全部通过 Magisk 挂载/运行时属性实现，**不刷 boot、不改分区**，禁用模块并重启即可回滚。


## AI 辅助声明

本仓库的代码、脚本、文档与排查记录在编写过程中使用了 **AI 辅助**（DeepSeek Harness 中的编码智能体）。所有修改均在真实设备（901si，Android 9 GSI）上实际安装、运行和验证，结论以设备日志与实测结果为准。

但 AI 生成的内容仍可能包含错误、过时信息，或对你所用设备/系统版本不成立的假设。**刷入任何模块前，请自行阅读源码、核对校验值并备份原厂镜像。** 因使用本仓库内容造成的设备损坏、数据丢失或功能异常，由使用者自行承担。

## 为什么会有这个仓库

这台机器原厂是 Android 8.1，vendor 分区停留在 2020-04-09 的版本。换上 Android 9 GSI（phh v23 / LineageOS 16）后，系统能启动，但有几处“8.1 的 vendor 与 9 的 framework 对不上”的硬伤：

- 界面闪屏、黑块、上一屏残影；
- 视频只有声音没有画面；
- 拍照后相机定格、照片不落盘；
- 自动旋转永远不工作；
- 红/绿状态灯不亮，或开机一直亮绿灯；
- VoLTE 不可用；
- 原厂相机「カメラ」启动即崩。

## 适用条件

| 项 | 值 |
|---|---|
| 设备 | SoftBank 901si（KYV41 同平台），msm8909，Adreno 304 |
| 系统 | Android 9 GSI，A-only，32 位（测试：phh v23 / LineageOS 16.0） |
| 原厂底包 | Android 8.1.0，vendor 2020-04-09，内核 3.18.71 |
| 前提 | 已 root（Magisk）；能使用 `resetprop`、`magiskpolicy` |
| 不适用 | 64 位 GSI、A/B 分区机型、非 msm8909 / 非 SLG4AX 灯控 / 非 LIS2DS12 加速度计 |

模块只针对上述基线验证过。相同 SoC 的其它机型可以借鉴思路，但路径、寄存器、HAL 名称可能不同，不要直接照搬。

## 模块一览

| 模块 | 版本 | 解决的问题 | 发布件 |
|---|---|---|---|
| `901si_gsi_fixes` | v1.0 | HWUI 闪屏/残影、venus 硬解、JPEG HAL 拍照 abort | `901si-gsi-fixes-v1.0.zip` |
| `lis2ds12_int` | v1.3 | LIS2DS12 数据就绪中断未路由，自动旋转失效 | `lis2ds12_int-v1.3.zip` |
| `ledlineage` | v1.2 | 厂商灯 HAL 路径不存在 + SELinux 拒绝；v1.2 降低轮询开销并压掉开机绿灯 | `ledlineage-v1.2.zip` |
| `volte_caf` | v0.1 | GSI 缺 CAF IMS 栈，VoLTE 无法注册 | `volte_caf-v0.1.zip` |
| `stockcam_helpers` | v1.0 | 原厂相机缺少事件日志 provider 与相册组件 | `stockcam_helpers-v1.0.zip` |

发布页的 `SHA256SUMS` 是最终校验值；源码里的版本号与 zip 内 `module.prop` 一致。

## 快速开始

1. 从 [Releases](https://github.com/PDWYX/901si-gsi-fixes/releases) 下载需要的 zip；
2. 传到手机；
3. Magisk App →「模块」→「从本地安装」→ 选择 zip；
4. 重启。

也可以命令行安装（注意：这台机器的 `adb shell su -c` 会话看不到 `/data/adb`，要用 `magisk --install-module`）：

```sh
adb push 901si-gsi-fixes-v1.0.zip /data/local/tmp/
adb shell su -c 'magisk --install-module /data/local/tmp/901si-gsi-fixes-v1.0.zip'
adb reboot
```

推荐顺序：先装 `901si_gsi_fixes`，确认显示/视频/相机正常；再按需装其它模块。互不依赖。



## 验证

```sh
# 属性
adb shell su -c 'getprop debug.hwui.use_buffer_age'          # false
adb shell su -c 'getprop vendor.vidc.disable.split.mode'    # 1
adb shell su -c 'getprop persist.dbg.ims_volte_enable'      # 1

# 加速度计：5 秒计数差约 250（50 Hz）
adb shell su -c 'grep lis2ds12 /proc/interrupts; sleep 5; grep lis2ds12 /proc/interrupts'

# 寄存器
adb shell su -c 'echo 0x23 > /sys/bus/i2c/devices/1-001d/reg_addr; cat /sys/bus/i2c/devices/1-001d/reg_value'
# 0x01

# 状态灯节点
adb shell su -c 'ls /sys/class/leds/red /sys/class/leds/green'

# IMS 注册（state: 2 = 已注册）
adb shell su -c 'dumpsys telephony.registry | grep -i ims'
```

也可以直接跑 `tools/verify.sh`（需要 adb + root）。

## 从源码构建

```sh
# 重新打 5 个 Magisk 模块 -> dist/
tools/build-release.sh

# 重新编译两个相机辅助 APK（需要 Android SDK）
ANDROID_HOME=/path/to/android-sdk tools/build-apks.sh

# 重新编译 VoLTE RRO
ANDROID_HOME=/path/to/android-sdk tools/build-overlay.sh
```

发布件不提交到 git，由 GitHub Releases 托管；`dist/` 和 `build/` 已在 `.gitignore` 里。

## 目录结构

```
.
├── modules/                 # 5 个模块的源码（zip 内容）
│   ├── 901si_gsi_fixes/
│   ├── lis2ds12_int/
│   ├── ledlineage/
│   ├── stockcam_helpers/
│   └── volte_caf/
├── patches/jpeg/            # JPEG HAL 的 8 字节补丁 + 说明
├── apk-src/                 # 两个相机辅助 APK 的 Java 源码
├── overlay-src/ims/         # VoLTE RRO 源码
├── tools/                   # 打包、编译、提取、验证脚本
├── docs/                    # 逐项根因与实验记录
├── README.md                # 中文
├── NOTICE.md                # 第三方组件与许可
└── LICENSE                  # MIT（仅仓库内脚本/源码）
```

## 回滚

- 通用：Magisk App 里关闭对应模块 → 重启；
- 或 `touch /data/adb/modules/<id>/disable` → 重启；
- 或 `rm -rf /data/adb/modules/<id>` → 重启。

模块本身不改分区：属性是运行时 `resetprop`，文件是 Magisk magic mount，`ledlineage` 的 tmpfs/bind mount 也在重启后消失。唯一留在 `/data` 的是 `stockcam_helpers` 安装的两个普通 APK；不需要时手动 `pm uninstall com.dsh.eventlogstub org.codeaurora.gallery`。

## 研究记录

- [01 · HWUI 缓冲代龄与闪屏](docs/01-buffer-age.md)
- [02 · venus DPB/OPB split 与硬解](docs/02-video-decode.md)
- [03 · JPEG HAL 二次销毁互斥锁](docs/03-camera-jpeg.md)
- [04 · LIS2DS12 中断路由实验](docs/04-accelerometer.md)
- [05 · SLG4AX 状态灯与 SELinux](docs/05-led.md)
- [06 · CAF IMS 与 VoLTE](docs/06-volte.md)
- [07 · 原厂相机依赖](docs/07-stock-camera.md)
- [08 · 死路与未采纳方案](docs/08-dead-ends.md)
- [09 · 早期原厂 8.1 镜像工作](docs/09-legacy-stock-8.1.md)

## 致谢

- [phhusson/treble_experimentations](https://github.com/phhusson/treble_experimentations)：GSI 与平台签名基线；
- [khrj/volte-fix](https://github.com/khrj/volte-fix)：为 phh GSI 重编的 CAF IMS 栈；
- AOSP / LineageOS：HWUI、ACodec、Gallery2；
- Magisk / topjohnwu：模块与 `resetprop` / `magiskpolicy`。

## 许可

仓库内脚本与自行编写的 Java 源码采用 MIT，见 [LICENSE](LICENSE)。
模块中包含的厂商二进制（`libmmqjpeg_codec.so`、`ims.apk` 及其 `.so`、RRO 等）版权归各自权利人所有，**不适用 MIT**，仅用于个人设备修复；详见 [NOTICE.md](NOTICE.md)。

---

**免责声明**：这些修改直接作用于相机 HAL、视频解码器、IMS 和状态灯驱动，存在设备不稳定/无法开机的风险。请先确认你有原厂镜像和救砖手段。按 MIT 许可“按原样”提供，不提供任何担保。

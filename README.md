# cn.org.linyaps.qemu — 在玲珑沙箱里跑虚拟机（自带 demo 镜像）

把 QEMU/KVM 打包成如意玲珑应用：应用运行在玲珑容器（crun + namespace）里，
容器内直接打开 `/dev/kvm` 走硬件加速，启动真正的虚拟机。

**开箱即用**：内置 Alpine virt ISO，零参数启动就进 Alpine 登录界面；想跑自己的系统再传
`--iso` / `--disk`。

## 目录结构

```
linglong.yaml              # sources 拉 ISO + buildext 装 qemu + 脚本自选文件
files/
└── bin/qemu-launch        # 启动器（参数解析、加速器探测、显示模式、内置 ISO）
```

qemu 由 `buildext.apt.build_depends` 装进构建容器，build 脚本只挑需要的文件：
2 个二进制（`qemu-system-x86_64`、`qemu-img`）+ `ldd` 闭包（47 个 .so，跳过 glibc）+
BIOS/keymaps/ipxe/OVMF 数据 + `ui-gtk.so`/`ui-opengl.so` 显示模块 + 内置 ISO。

体积：`depends` 全自动 217MB（layer 114MB）→ 本方案 **138MB（layer 91MB）**，
其中 ISO 占 65MB。

## 构建与安装

```bash
cd ~/Src/linglong-qemu
ll-builder build                  # 首次会从 sources 下载 ISO（约 65MB）
ll-builder export --layer
ll-cli install ./cn.org.linyaps.qemu_8.2.2.0_x86_64_binary.layer
```

构建全程普通用户权限；`ll-cli install` 走系统仓库，会弹一次 polkit 授权。

## 运行

```bash
# 开箱即用：内置 Alpine，图形窗口（有 X/Wayland 时自动用 GTK）
ll-cli run --device-mode passthru cn.org.linyaps.qemu

# 同上但走串口控制台（root 免密码，适合脚本/演示录屏）
ll-cli run --device-mode passthru --env QEMU_DISPLAY=nographic cn.org.linyaps.qemu

# 自己的 ISO / 磁盘
ll-cli run --device-mode passthru --env QEMU_ISO=$HOME/x.iso cn.org.linyaps.qemu
ll-cli run --device-mode passthru --env QEMU_CREATE=win11 --env QEMU_MEMORY=8192 cn.org.linyaps.qemu

# VNC
ll-cli run --device-mode passthru --env QEMU_DISPLAY=vnc --env QEMU_VNC_ADDR=127.0.0.1:1 cn.org.linyaps.qemu
```

启动器参数：`--iso`、`--disk`、`--create NAME`、`--memory MB`、`--cpus N`、`--vnc [ADDR]`、
`--nographic`、`--uefi`；同名环境变量为 `QEMU_ISO`、`QEMU_DISK`、`QEMU_CREATE`、`QEMU_MEMORY`、
`QEMU_CPUS`、`QEMU_VNC_ADDR`、`QEMU_DISPLAY`、`QEMU_UEFI`、`QEMU_EXTRA_ARGS`。

显示模式默认：有 X/Wayland 且带 `ui-gtk.so` → GTK 窗口；否则 → VNC；无图形会话 → 串口。

## 沙箱约束（踩过的坑）

1. **必须 device passthru。** 默认 `/dev` 是 64MB tmpfs，只 bind `snd`/`dri`/`video*`/`nvidia*`，
   没有 `/dev/kvm`。加 `--device-mode passthru`（或运行时配置 `"device_mode": ["passthru"]`）。
2. **`ll-builder run` 没有 passthru**，调试要验证 KVM 得用 `ll-cli run`。
3. **用户必须在宿主 `kvm` 组**；否则启动器回退 `-accel tcg`（极慢）。
4. **无任何 capability**（容器内 `CapEff=0`），tap/桥接网络不可用，只能 `-netdev user`。
5. **base 版本必须三段**（`org.deepin.base/25.2.2`），写 `25.2.2.8` 会被 ll-builder 1.14.3 拒绝。

## buildext / sources 的坑

1. **`build_depends` 和 `depends` 要分清楚**：`depends` 在 build 脚本**之后**收集安装，
   会连同 Recommends 一起收（qemu 的 GUI/SPICE/ceph/flite，约 100MB，外加 i386 等 33MB 二进制）。
   要瘦就用 `build_depends` + 脚本自选文件。
2. **`buildext` 只收 `bin/` 和 `lib/`，不收 `/usr/share`**；BIOS、keymaps、OVMF、ipxe rom
   都要在 build 脚本里 `cp` 进 `$PREFIX`，否则 `could not load PC BIOS 'bios-256k.bin'`。
3. **`sources` 的 `digest` 必须写裸 hex**。文档示例的 `sha256:...` 前缀会让校验失败：
   `File SHA256 digest is 93cc..., expected sha256:93cc...`。
4. **国内镜像可用**：`mirrors.tuna.tsinghua.edu.cn`（实测 2.2MB/s）、`mirrors.nju.edu.cn`；
   `mirrors.ustc.edu.cn` 对该 ISO 返回 403。
5. **`ui-gtk.so` 必须和 `ui-opengl.so` 一起带**，否则 dlopen 报
   `undefined symbol: qemu_egl_destroy_context`，qemu 只说 `Display 'gtk' is not available`。
   GTK 栈其余 79 个依赖 base 都有，只额外需要 `libvte-2.91.so.0`（787K）。
6. **多行 `case` 模式列表会让 entry.sh 语法错误**（`a |\n b)` 在 dash/bash 都不合法），
   `case` 分支模式必须写在一行。
7. **没有 qemu 音频模块时会刷 `module audio-* not found`**，启动器默认 `-audiodev none,id=silent` 关掉。
8. **glibc 不会被收集**，不会和 base 的 glibc 冲突。

## 实测结果

```console
$ ll-cli run --device-mode passthru --env QEMU_DISPLAY=nographic cn.org.linyaps.qemu
未指定镜像，使用内置 Alpine 演示镜像（root 免密码登录）
Welcome to Alpine Linux 3.22
Kernel 6.12.115-0-virt on x86_64 (/dev/ttyS0)
localhost login:
```

零参数（GTK 窗口）同样可用，日志里只有两条无害的
`GLib-GObject: g_value_set_boxed` 断言。CirrOS 日志可见 `Hypervisor detected: KVM`。

## 调试技巧

- `ll-builder build -- /bin/sh` 直接进构建容器看 apt 装了什么、文件在哪。
- 应用内容更新但不想重装：先 `ll-builder export --layer`，再 `ll-cli install`（需授权）。
- 工程里 `linglong/` 是构建缓存（apt lists + overlay，约 1GB），`ll-builder clean` 可清。

# Arch Linux 与 Win + Arch 双系统安装指南

> I use Arch btw.

本文档参考 `arch-guide/`（派生自 [ArchLinuxTutorial](https://github.com/ArchLinuxStudio/ArchLinuxTutorial)），面向**已经装好 Windows 10/11，想在同一台机器上再装一份 Arch Linux** 的读者。

默认方案：

- 启动方式：`UEFI + GPT`
- 文件系统：`Btrfs`（含子卷与透明压缩）
- 引导器：`GRUB`（通过 `os-prober` 自动识别 Windows）
- 安装顺序：**先有 Windows，再装 Arch**（反过来也行，但需要回头处理引导）

> ⚠️ 分区、格式化属于高危操作。**动手前请务必备份 Windows 中的重要数据**。本文中所有形如 `/dev/sdXn` 或 `/dev/nvmeXnYpZ` 的路径都是占位符，请用 `lsblk` 反复确认后再替换为自己机器上的真实路径。

---

## 第一部分：认识 Arch Linux

### 1.1 它从哪里来

Arch Linux 于 2002 年 3 月 11 日由加拿大程序员兼吉他手 Judd Vinet 发布 0.1 版，灵感来自 Slackware、BSD、PLD Linux 和 CRUX。彼时这些发行版还没有像样的包管理器，于是 Judd 顺手写了 `pacman`，让安装、卸载、升级都能由一个工具搞定。

Arch 长期由社区创建、维护、拥有，没有商业公司在背后撑腰（不像 Ubuntu 之于 Canonical、Fedora 之于 Red Hat）。

### 1.2 Arch 的几个核心特征

1. **简洁（Simplicity）**：避免任何不必要的添加、修改和复杂增加。Arch 给你一个最小化的基础系统，剩下的全靠你自己拼。代价就是配置过程繁琐，但繁琐是自由的代价。
2. **滚动更新（Rolling Release）**：没有版本号概念，永远是最新状态。`pacman -Syu` 一条命令把内核、应用、库一起换成最新版。
3. **实用至上（Pragmatism）**：技术决策基于事实和讨论，不掺入意识形态。仓库里既有开源软件，也有闭源软件（多数在 AUR）。
4. **以用户为中心，而非「用户友好」**：Arch 不打算讨好尽可能多的用户，它服务那些愿意花时间读文档、解决自己问题的人。
5. **AUR（Arch User Repository）**：用户贡献的 `PKGBUILD` 仓库，几乎覆盖了 Linux 上所有能见到的软件。借助 `makepkg` + `pacman` 就能装。
6. **激进的内核更新**：升级 `linux` 包会立即删掉旧内核。所以**升级内核后建议重启**，否则当前运行的旧内核某些没加载的模块会永久丢失（插上声卡突然不工作之类的诡异故障多半源于此）。
7. **单一包管理体系**：只有 `pacman` 一套，安装与构建门槛都低，这也是 AUR 能繁荣的根因。代价是 `pacman` 不支持虚包。

### 1.3 和其他主流发行版的差别

| 发行版 | 与 Arch 的核心差别 |
| --- | --- |
| **Ubuntu** | Debian 系，由 Canonical 商业支持；半年一个版本；预装齐全；用 `apt + .deb` |
| **Linux Mint** | 基于 Ubuntu（或 Debian），桌面环境开箱即用；半年一发布 |
| **Manjaro** | 基于 Arch，但拥有**独立软件仓库**，软件版本比 Arch 滞后 1–2 周；预装桌面；用 AUR 时容易因为依赖版本错位而构建失败。**Manjaro ≠ Arch**，Arch 的解决方案套不上 Manjaro |
| **Fedora / openSUSE** | 半年/一年发布；有 Red Hat / SUSE 商业背景；用 `dnf` / `zypper` |

### 1.4 它适合我吗

在动手之前请诚实地回答自己三个问题：

1. **是否具备一定 Linux 基础？** 没有的话，建议先用一段时间 Ubuntu / Fedora，把基本概念（用户、权限、包管理、文件系统、systemd）跑顺再来 Arch。
2. **是否愿意为系统折腾投入时间？** Arch 装出来只是一个无图形界面的最小系统，桌面、驱动、输入法、字体、声卡都要自己来。
3. **遇到难解的问题能不能冷静处理？** 滚挂了别第一反应重装，多数情况下能用安装盘 `arch-chroot` 进原系统修。

三条全是 yes，那就继续往下读。

---

## 第二部分：安装前的准备

### 2.1 Windows 侧的准备

在 Windows 中先做这些事：

1. **备份重要数据**：分区操作一旦出错很难挽回。
2. **备份 BitLocker 恢复密钥**（如果启用了 BitLocker 加密）。GRUB 第一次引导 Windows 时可能要求输入。一般可在 [aka.ms/myrecoverykey](https://aka.ms/myrecoverykey) 用相同微软账号查到。
3. **关闭快速启动**：控制面板 → 电源选项 → 选择电源按钮的功能 → 更改当前不可用的设置 → 取消「启用快速启动」。否则 Windows 会以「混合休眠」状态关机，Linux 挂载 NTFS 分区可能只读甚至损坏数据。
4. **让 Windows 使用 UTC 硬件时钟**（推荐，避免双系统时间错乱）：

   ```powershell
   reg add "HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /d 1 /t REG_DWORD /f
   ```

5. **在 Windows 磁盘管理中压缩出空闲空间**给 Arch：
   - 右键开始 → 磁盘管理 → 右键 Windows 主分区 → 压缩卷
   - 至少 `128 GB`（131072 MB）。游戏、虚拟机、开发环境多准备点
   - **不要在压缩出的空间里新建分区**，保持「未分配」状态

6. **检查 EFI 分区容量**：用 DiskGenius 之类工具看看那个 100 MiB 左右的 ESP 是否 ≥ 256 MiB。太小可能挤不下 Arch 内核 + initramfs + 微码，必要时扩容或参照 ArchWiki 设置独立挂载点。

### 2.2 网络环境

- 安装过程**必须联网**。能用网线 DHCP 直接上是最省事的方案。
- 如果只能用 Wi-Fi，先在路由器把 SSID 改成**纯 ASCII**（英文+数字+短横）。安装环境 TTY 不支持中文/emoji 输入，看到一堆方块就抓瞎了。

### 2.3 下载安装镜像

在官网下载最新的 `archlinux-YYYY.MM.DD-x86_64.iso`：<https://archlinux.org/download/>

也可以去任一国内镜像站：

- 中科大：<https://mirrors.ustc.edu.cn/archlinux/iso/>
- 清华：<https://mirrors.tuna.tsinghua.edu.cn/archlinux/iso/>

Arch 是滚动发行版，**只用最新镜像**，没有「旧镜像装旧版」一说。每月 1 号会出新版。

建议验证下载的镜像文件的签名。

### 2.4 刻录安装 U 盘

准备一个 ≥ 2 GB 的 U 盘（**所有数据会被清空**）。

Windows 下推荐：

- **Ventoy**：复制 ISO 进 U 盘即可，可同时塞多个 ISO，还能继续当普通盘用；但部分 Secure Boot / 主板组合下兼容性一般
- **Rufus**：选 ISO 后写入，最稳
- **balenaEtcher**：操作最傻瓜；缺点是写完后 U 盘想重新当普通盘用要先重建分区表

如果用 Ventoy 卡在启动菜单、找不到介质，换 Rufus 或 Etcher。

Linux 下可用 `dd`：

```bash
sudo dd if=archlinux-*.iso of=/dev/sdX bs=4M status=progress oflag=sync
# /dev/sdX 是 U 盘整盘，不是分区！弄错盘会毁数据
```

### 2.5 BIOS / UEFI 设置

插上 U 盘，开机时狂按 `F2` / `F8` / `F10` / `F12` / `Del`（不同主板按键不同）进入 BIOS。Windows 里也可以按住 `Shift` 点重启 → 疑难解答 → 高级选项 → UEFI 固件设置。

在 BIOS 里要做的事：

1. **关闭 Secure Boot**：Arch 安装镜像默认不带签名。在 `Security` 选项卡里把它 Disable。
2. **启动模式设为 UEFI only**：在 `Boot` 选项卡，找到 `Boot Mode`，确保不是 Legacy/CSM。
3. **把 U 盘调到启动项第一位**（或用一次性启动菜单选 U 盘）。
4. `F10` 保存退出。

---

## 第三部分：进入 Arch 安装环境

正常启动后，回车进入第一项即可登录 root 的 zsh shell。

### 3.1 确认 UEFI 模式

```bash
ls /sys/firmware/efi/efivars
```

输出一堆 EFI 变量文件 → UEFI 模式 OK。如果目录不存在，**不要继续**，先回 BIOS 把启动模式改对。

### 3.2 联网

**有线**：插上线一般就自动 DHCP 联通。

**无线**：用 `iwctl` 交互式连接：

```bash
iwctl
device list                           # 看无线网卡设备名，通常 wlan0
station wlan0 scan                    # 扫描
station wlan0 get-networks            # 列出附近 Wi-Fi
station wlan0 connect "Your-SSID"     # 回车后输密码
exit
```

如果网卡被 RF-kill 阻塞：

```bash
rfkill list
rfkill unblock wifi
ip link set wlan0 up
```

测试连通性：

```bash
ping -c 3 archlinux.org
```

### 3.3 同步系统时钟

```bash
timedatectl set-ntp true
timedatectl status
```

### 3.4 更换为国内镜像源

```bash
vim /etc/pacman.d/mirrorlist
```

把以下几行**放在文件最上面**（pacman 从上往下挨个试）：

```
Server = https://mirrors.ustc.edu.cn/archlinux/$repo/os/$arch
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch
```

> ⚠️ 这一步**不要**在 `/etc/pacman.conf` 里加 `archlinuxcn` 源，那是装完进系统以后的事。

---

## 第四部分：分区、格式化与挂载

### 4.1 识别磁盘

```bash
lsblk -f
fdisk -l
```

重点辨认：

- Windows 的 **EFI 分区**：FAT32，常见 `100M`–`512M`，类型 `EFI System`
- Windows 主分区：NTFS（不要碰）
- Windows 留下的恢复分区、MSR 分区（不要碰）
- 你之前压缩出来的**未分配空间**

记下目标磁盘路径（SATA 是 `/dev/sdX`，NVMe 是 `/dev/nvmeXnY`）。

### 4.2 分区方案

| 用途 | 分区 | 文件系统 | 大小 |
| --- | --- | --- | --- |
| `/boot/efi`（EFI System） | **复用 Windows 已有 ESP** | FAT32（不要重新格式化） | 已存在 |
| Swap | 新建 | swap | ≥ 内存的 60%（要休眠就 ≥ 内存） |
| `/` + `/home`（含 `/boot`） | 新建 | Btrfs（用子卷分） | 剩余空间 |

> 这里**把 Windows 的 ESP 挂到 `/boot/efi`**，而不是 `/boot`。原因是 Windows 自带的 ESP 通常不到 300 MiB，如果挂在 `/boot` 上，内核、initramfs、微码全要塞进去，很快就会爆。

### 4.3 用 cfdisk 分区

```bash
cfdisk /dev/nvmeXnY      # 或 /dev/sdX
```

操作要点：

- 只在 `Free space` 上 `[ New ]`
- 第一个新分区：Swap，大小 = 内存的 60% 左右，`[ Type ]` 改为 `Linux swap`
- 第二个新分区：剩余全部空间，类型保留默认 `Linux filesystem`
- `[ Write ]` → 输入 `yes` 写入分区表 → `[ Quit ]` 退出

> ☢️ 写盘前再核对一次！Windows 分区一个都不要动。

复查：

```bash
lsblk -f
```

### 4.4 格式化

**EFI 分区**：**不要格式化**（复用 Windows 的）。

**Swap**：

```bash
mkswap /dev/nvmeXnYpB
```

**Btrfs 根**：

```bash
mkfs.btrfs -L arch /dev/nvmeXnYpC # -L arch 是分区标签名，可以换
```

> 如果你坚持用 ext4：`mkfs.ext4 -L arch /dev/nvmeXnYpC`。后续没有子卷概念，也没有原生快照。

### 4.5 创建 Btrfs 子卷

```bash
mount -t btrfs -o compress=zstd /dev/nvmeXnYpC /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume list -p /mnt
umount /mnt
```

> 保持 `@` 和 `@home` 这个命名，后面要装的快照工具 `timeshift` 只认这种布局。

### 4.6 挂载（顺序重要，从根开始）

```bash
# 挂根
mount -t btrfs -o subvol=/@,compress=zstd /dev/nvmeXnYpC /mnt

# 挂 home
mkdir /mnt/home
mount -t btrfs -o subvol=/@home,compress=zstd /dev/nvmeXnYpC /mnt/home

# 挂 EFI（复用 Windows 的）到 /boot/efi
mkdir -p /mnt/boot/efi
mount /dev/nvmeXnYpA /mnt/boot/efi

# 启用 swap
swapon /dev/nvmeXnYpB
```

确认：

```bash
df -h
free -h
```

---

## 第五部分：安装基础系统

### 5.1 pacstrap 拉包

```bash
pacstrap /mnt base base-devel linux linux-firmware btrfs-progs
pacstrap /mnt networkmanager vim sudo zsh zsh-completions
```

> 如遇 GPG 错误，多半是镜像旧：`pacman -S archlinux-keyring` 后重试。

不要漏装 `btrfs-progs`（否则进系统挂不了 Btrfs）和 `networkmanager`（否则进系统连不上网）。

### 5.2 生成 fstab

```bash
genfstab -U /mnt > /mnt/etc/fstab
cat /mnt/etc/fstab           # 复查，应该有 / /home /boot/efi swap 四条
```

### 5.3 进入新系统

```bash
arch-chroot /mnt
```

提示符变样后，**你已经身处新系统**，下文都在 chroot 环境里。

### 5.4 主机名与 hosts

```bash
echo 'arch' > /etc/hostname # arch 是主机名，可以改
```

```bash
vim /etc/hosts
```

写入：

```
127.0.0.1   localhost
::1         localhost
127.0.1.1   arch.localdomain arch
```

> 按 i 进入编辑模式，按 Esc 回到普通模式，输入 `:wq` 保存退出。arch 是主机名。

### 5.5 时区与硬件时钟

```bash
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
hwclock --systohc
```

### 5.6 Locale

```bash
vim /etc/locale.gen
```

去掉 `en_US.UTF-8 UTF-8` 和 `zh_CN.UTF-8 UTF-8` 前面的 `#`，保存。

```bash
locale-gen
echo 'LANG=en_US.UTF-8' > /etc/locale.conf
```

> ⚠️ `/etc/locale.conf` **不要**设成 `zh_CN.UTF-8`，TTY 会乱码。中文显示等装完桌面再说。

### 5.7 root 密码

```bash
passwd root
```

输入时不会显示字符，正常现象。

### 5.8 微码

```bash
pacman -S intel-ucode     # Intel CPU
pacman -S amd-ucode       # AMD CPU
```

---

## 第六部分：安装双系统引导（GRUB + os-prober）

### 6.1 装包

```bash
pacman -S grub efibootmgr os-prober
```

- `grub`：引导器本体
- `efibootmgr`：写 NVRAM 启动项
- `os-prober`：让 GRUB 自动识别 Windows Boot Manager

### 6.2 把 GRUB 装到 EFI 分区

```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ARCH
```

`--efi-directory` 指向我们刚刚挂载 Windows ESP 的位置。安装完后 `grubx64.efi` 会出现在 `/boot/efi/EFI/ARCH/` 下，跟 Windows 自己的 `/boot/efi/EFI/Microsoft/` 互不打架。

### 6.3 修改 GRUB 默认配置

```bash
vim /etc/default/grub
```

调整三处：

1. 把 `GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet"` 改成
   `GRUB_CMDLINE_LINUX_DEFAULT="loglevel=5 nowatchdog"`
   （去掉 `quiet`，把日志级别调到 5，加 `nowatchdog` 关闭通用看门狗以提升开关机速度）
   如果是 Intel 平台且仍看到 `iTCO_wdt` 相关看门狗没有被禁用，说明 `nowatchdog` 没关掉 Intel TCO 硬件看门狗，改成 `modprobe.blacklist=iTCO_wdt` 即可。
2. **新增一行**让 os-prober 工作：
   ```
   GRUB_DISABLE_OS_PROBER=false
   ```
3. 联想小新 / YOGA 14s 2021 之类机型如果出现键盘失灵，再加 `i8042.dumbkbd`。

### 6.4 生成最终配置

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

输出里如果看到类似：

```
Found Windows Boot Manager on /dev/nvmeXnYpA@/EFI/Microsoft/Boot/bootmgfw.efi
```

说明 Windows 已经被识别，GRUB 菜单里会出现 Windows 条目。

> 如果 Windows 装在另一块物理硬盘上，chroot 里的 `os-prober` 可能识别不到。先继续安装，进入系统后再 `grub-mkconfig` 一次。

> 某些主板（如部分微星 Z170）不认自定义 EFI 名，GRUB 引导项无法出现。重新挂载并 chroot 后追加 `--removable` 参数：
> `grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ARCH --removable`

### 6.5 退出、卸载、重启

```bash
exit                # 退出 chroot
umount -R /mnt
reboot
```

**重启前先拔 U 盘**，不然又进安装环境。

---

## 第七部分：第一次进入新系统

GRUB 菜单里应该能看到 `Arch Linux` 和 `Windows Boot Manager` 两项。如果第一次进 Windows 被要求输入 BitLocker 恢复密钥，把准备好的密钥贴进去就行。

进入 Arch 后用 `root` 登录，然后：

### 7.1 启用网络

```bash
systemctl enable --now NetworkManager
```

无线连接：

```bash
nmcli dev wifi list
nmcli dev wifi connect "SSID" password "你的密码"
# 或者交互式
nmtui
```

### 7.2 看一眼系统信息

```bash
pacman -S fastfetch
fastfetch
```

到这一步，一个**最小可用的 Arch Linux** 已经装好了。

---

## 第八部分：安装桌面环境

到目前为止系统只有 TTY 命令行。这一节装图形桌面，**默认走 KDE Plasma**，再简单介绍其他常见选择（GNOME / Cinnamon / Xfce / Hyprland / Niri / Sway·i3）。

### 8.1 前置准备（任意桌面都要做）

#### 8.1.1 创建普通用户

用 root 长期跑桌面是坏习惯。先建一个普通用户，加入 `wheel` 组，给它 sudo 权限。

```bash
useradd -m -G wheel -s /bin/bash myusername
passwd myusername
EDITOR=vim visudo
```

在 visudo 里去掉 `%wheel ALL=(ALL:ALL) ALL` 前的 `#`，保存退出。

如果想把默认 shell 从 Bash 换成 Zsh，有两种做法：

```bash
# 创建用户时直接指定
useradd -m -G wheel -s /bin/zsh myusername

# 已经创建过用户，之后再改
chsh -s /bin/zsh myusername
```

改完重新登录生效。想确认可用 shell 路径，先看 `/etc/shells`；例如 `chsh -s /usr/bin/fish myusername` 也同理。

#### 8.1.2 开启 multilib 和 archlinuxcn 源

```bash
vim /etc/pacman.conf
```

- 去掉 `[multilib]` 一节两行的 `#`（32 位库，Steam 等要用）
- 文件末尾追加 archlinuxcn：

```
[archlinuxcn]
Server = https://mirrors.ustc.edu.cn/archlinuxcn/$arch
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch
```

刷新数据库、装密钥、装 AUR helper：

```bash
pacman -Syyu
pacman -S archlinuxcn-keyring     # cn 源的 GPG 密钥
pacman -S yay                     # AUR helper
```

> 如果 `archlinuxcn-keyring` 装不上提示 `marginal trust`：
> 先执行 `sudo pacman-key --lsign-key "farseerfc@archlinux.org"` 再装。

### 8.2 默认方案：KDE Plasma

KDE Plasma 是基于 Qt 的现代桌面，布局类 Windows（任务栏、开始菜单、系统托盘），开箱即用程度高、可调项多，从 Windows 迁移过来阻力最小。

#### 8.2.1 安装

```bash
pacman -S plasma-meta konsole dolphin
```

- `plasma-meta`：KDE Plasma 元包，含合成器、面板、系统设置等
- `konsole`：默认终端
- `dolphin`：默认文件管理器

KDE 默认是 X11 会话。要走 Wayland 再追加：

```bash
pacman -S plasma-workspace xdg-desktop-portal xdg-desktop-portal-kde
# N 卡用户再加: pacman -S egl-wayland
```

登录界面会同时列出 Plasma (X11) 和 Plasma (Wayland) 两个会话，可任选。

#### 8.2.2 启用 SDDM

```bash
systemctl enable sddm
reboot
```

重启后用 8.1.1 建的普通用户名 + 密码登录，就能看到 Plasma 桌面了。

#### 8.2.3 进桌面后的基础包

打开 Konsole：

```bash
# 声音固件 / NTFS 读写 / 中文字体 / 浏览器 / 压缩 / 看图
sudo pacman -S sof-firmware alsa-firmware alsa-ucm-conf
sudo pacman -S ntfs-3g
sudo pacman -S noto-fonts noto-fonts-cjk noto-fonts-emoji wqy-zenhei
sudo pacman -S firefox chromium ark gwenview

# Discover（KDE 软件中心）需要
sudo pacman -S packagekit-qt6 packagekit appstream-qt appstream

# 蓝牙（若有）
sudo systemctl enable --now bluetooth
```

#### 8.2.4 中文输入法（fcitx5）

```bash
sudo pacman -S fcitx5-im fcitx5-rime
```

如果想要装完就能用的普通拼音，而不是折腾 Rime 方案：

```bash
sudo pacman -S fcitx5-im fcitx5-chinese-addons
```

> `fcitx5-im` 是元包（含 fcitx5、配置工具、Qt/GTK 模块）；`fcitx5-rime` 提供中州韵（Rime）引擎，自带英文、朙月拼音等基础方案。
>
> `fcitx5-chinese-addons` 提供 Fcitx 5 自带的智能拼音 / 双拼 / 五笔等方案，配置少、开箱即用，但词库和现代化程度不如雾凇 / 万象这类 Rime 社区方案。
>
> Rime 是一个**输入法引擎**，本身只附带几个粗糙的基础方案；真正好用的是上层的社区配置（雾凇拼音 / 万象拼音 等），见 12.10。

环境变量：

```bash
mkdir -p ~/.config/environment.d
cat > ~/.config/environment.d/im.conf <<'EOF'
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
SDL_IM_MODULE=fcitx
EOF
```

> 走 Wayland 的话只保留 `XMODIFIERS=@im=fcitx` 一行，并在「系统设置 → 输入设备 → 虚拟键盘」里把 Fcitx 5 设为默认；Chromium / Electron 类程序额外加启动参数 `--enable-features=UseOzonePlatform --ozone-platform=wayland --enable-wayland-ime`。

注销重登；进「系统设置 → 区域设置 → 输入法」→ 添加 **Rime** 或 **Pinyin**。`Ctrl+空格` 切换中英文。

如果选的是 Rime，下一步建议换成现代化的社区方案（雾凇拼音 / 万象拼音），见 **12.10 输入法补充**。

#### 8.2.5 把系统语言改成中文

系统设置 → 区域设置 → 语言 → Add languages → 选「中文」拖到第一位 → Apply → 注销重登。

> **不要**改 `Formats` 里的值，保持 `en_US` 或 `zh_CN`，否则会出现「一半中文一半英文」的尴尬。

### 8.3 GNOME

GNOME 是 GTK 阵营的旗舰桌面。工作流跟其他桌面差别明显：**没有传统任务栏**，靠 Super 键唤起活动概览 + 动态工作区串起来；触屏 / 触控板手势体验好；定制性弱，需要 GNOME Extensions 来补。

```bash
pacman -S gnome gnome-tweaks            # 核心
pacman -S gnome-extra                   # 可选：附带更多 GNOME 应用
systemctl enable gdm                    # 配套的 greeter
```

- 默认终端：`gnome-terminal`（或较新版的 `kgx` / Console）
- 默认文件管理器：`nautilus`（叫「文件」）
- Wayland 是默认会话

#### 8.3.1 中文输入法（ibus）

GNOME 和 ibus 集成最深，**GNOME 下优先用 ibus，不建议照搬 KDE 小节里的 fcitx5 环境变量**。

```bash
pacman -S ibus ibus-rime
```

如果想要装完就能用的普通拼音，而不是折腾 Rime 方案：

```bash
pacman -S ibus ibus-libpinyin
```

注销重登后，进「设置 → 键盘 → 输入源」添加 **Chinese (Rime)** 或 **Chinese (Intelligent Pinyin)**。GNOME 会通过 ibus 自己接管输入法，不需要额外写 `GTK_IM_MODULE` / `QT_IM_MODULE` / `XMODIFIERS`。

适合人群：喜欢极简、不爱折腾、习惯 macOS 手势的人。

### 8.4 Cinnamon

Cinnamon 是 Linux Mint 团队从 GNOME 3 早期 fork 出来的桌面，保留了「任务栏 + 开始菜单 + 系统托盘」的传统布局，注重稳定和易用，是 Windows 移民最熟悉的那种界面。

```bash
pacman -S cinnamon
pacman -S lightdm lightdm-gtk-greeter   # 配套显示管理器
systemctl enable lightdm
```

- 默认终端：`gnome-terminal`（Cinnamon 没自带，借用 GNOME 的）
- 默认文件管理器：`nemo`

适合人群：从 Windows 7 / 10 迁移过来、想要「桌面就是桌面」的人。

### 8.5 Xfce

老牌轻量级桌面，GTK 2/3 混编，资源占用低，对老硬件和虚拟机非常友好。面板可任意拖动摆放，布局自由。

```bash
pacman -S xfce4 xfce4-goodies
pacman -S lightdm lightdm-gtk-greeter
systemctl enable lightdm
```

- 默认终端：`xfce4-terminal`
- 默认文件管理器：`thunar`

适合人群：低配机器、虚拟机、追求稳定不折腾、不在乎现代特效的人。

### 8.6 Hyprland

从这里开始进入**窗口管理器（WM）**的世界 —— 不再是「装一个包就齐活」，而是要自己把状态栏、launcher、终端、锁屏、壁纸、portal 一件件拼起来。

Hyprland 是基于 wlroots 的动态平铺 Wayland 合成器，主打**视觉特效**（毛玻璃、动画、过渡曲线）和**高可配**。配置文件驱动（`~/.config/hypr/hyprland.conf`），社区活跃，是近两年 r/unixporn 上的常客。

最小一套：

```bash
pacman -S hyprland kitty wofi waybar    # 合成器 + 终端 + 启动器 + 状态栏
pacman -S hyprpaper hypridle hyprlock   # 壁纸 / 空闲 / 锁屏（Hyprland 生态自家组件）
pacman -S xdg-desktop-portal-hyprland   # 截图 / 录屏 / 文件选择对话框
pacman -S polkit-kde-agent              # 图形 polkit 鉴权（弹密码框）
```

不带显示管理器也能用：在 TTY 登录后执行 `hyprland` 即可。需要 greeter 的话 `pacman -S sddm; systemctl enable sddm`，SDDM 会自动识别 Hyprland 会话。

适合人群：愿意花一晚上读 `hyprland.conf`、追求视觉效果、想要可炫耀截图的人。

### 8.7 Niri

Niri 是相对新的**卷动式（scrollable）平铺** Wayland 合成器，灵感来自 GNOME 的 PaperWM 扩展。**没有传统的工作区或 master/stack 概念**，所有窗口排在一条无限长的水平卷轴上，左右滚动浏览。

```bash
pacman -S niri waybar fuzzel alacritty
pacman -S xdg-desktop-portal-gnome      # niri 官方推荐配 GNOME 的 portal
```

进 TTY 后直接 `niri-session` 启动；也能被 SDDM / GDM 识别。

适合人群：长期被「找窗口」「切工作区」困扰、想试新工作流的人。不适合需要稳定可玩多年生态的人（Niri 还在快速迭代，API 经常变）。

### 8.8 Sway / i3

**i3** 是 X11 上的经典手动平铺 WM，2009 年发布，文档清晰、配置简单（一个文本文件搞定）、生态最成熟，多年来几乎是 Linux WM 教学的标准教材。

**Sway** 是 Wayland 上的 i3 兼容实现，i3 配置文件几乎可以直接复用（差异主要在输入设备和输出配置）。

```bash
# Wayland 路线（推荐）
pacman -S sway swaylock swayidle waybar wofi foot
pacman -S xdg-desktop-portal-wlr

# X11 路线
pacman -S i3-wm i3status i3lock dmenu rxvt-unicode xorg-server xorg-xinit
```

启动：

- Sway：TTY 登录后输入 `sway`
- i3：先在 `~/.xinitrc` 写 `exec i3`，然后 `startx`

适合人群：键盘党、想要可移植配置（一份配置跑遍多台机器和发行版）、追求最小依赖和长期稳定的人。

### 8.9 怎么选

| 选项 | 类型 | 一句话定位 |
| --- | --- | --- |
| **KDE Plasma** | DE / Qt | 默认推荐；功能齐全、可调项多、Windows 移民友好 |
| **GNOME** | DE / GTK | macOS 风格、活动概览工作流、触控板友好 |
| **Cinnamon** | DE / GTK | Win7 风格、稳定保守 |
| **Xfce** | DE / GTK | 老硬件、虚拟机；轻量稳定 |
| **Hyprland** | WM / Wayland | 视觉特效，r/unixporn 主力 |
| **Niri** | WM / Wayland | 卷动式平铺，新颖工作流 |
| **Sway / i3** | WM / Wayland·X11 | 经典手动平铺，生态成熟 |

DE 和 WM 也可以同时装多套，SDDM / GDM 在登录时让你选会话。但混装可能造成 GTK/Qt 主题不一致、portal 冲突等小问题，不建议在主力系统上长期混用。

---

## 第九部分：Timeshift 快照与 grub-btrfs

Btrfs 最大的好处之一就是**原生快照** —— 想搞事之前先拍一张，搞挂了一键回滚。这一节配 Timeshift（图形化快照管理）+ grub-btrfs（把快照塞进 GRUB 启动菜单），下一节装显卡驱动时再翻车就有兜底。

### 9.1 装 Timeshift

```bash
sudo pacman -S timeshift
sudo systemctl enable --now cronie       # Timeshift 用 cron 跑定时快照
```

### 9.2 配置（首次启动向导）

开始菜单打开 Timeshift（或终端 `sudo timeshift-gtk`），第一次启动会进入设置向导：

1. **快照类型**：选 `BTRFS`
2. **快照位置**：选你装 Arch 的那块 Btrfs 分区
3. **快照计划**：按需勾选 每小时 / 每天 / 每周 / 每月 及保留张数。Btrfs 快照本身是 copy-on-write，几乎不占空间，可以放心多留几张
4. **要快照的子卷**：`@`（根）必选；想连家目录一起快照就勾上 `@home`
5. 完成

> Timeshift **只认 Ubuntu 式子卷布局**（`@` / `@home`）。第四部分要求这么命名子卷就是为了这一步。

### 9.3 删掉 fstab 里的 subvolid

```bash
sudo sed -i -E 's/(subvolid=[0-9]+,)|(,subvolid=[0-9]+)//g' /etc/fstab
```

子卷除了名字（`subvol=@`）还有数字 ID（`subvolid=256`）。Timeshift 回滚时会**新建一个同名子卷**装快照内容，新子卷的 ID 跟原来不一样。如果 fstab 用 `subvolid=` 挂载，下次开机找不到根 → 卡 emergency shell。删掉 subvolid、只按名字 `subvol=@` 挂载，回滚之后才能正常开机。

### 9.4 立刻拍第一张快照

Timeshift GUI → 点 **Create** → 描述写「桌面装完、装显卡驱动前」之类 → 等几秒搞定。

也可以走命令行：

```bash
sudo timeshift --create --comments "before-graphics-driver" --tags D
sudo timeshift --list
```

### 9.5 配 grub-btrfs（启动菜单里直接进快照）

```bash
sudo pacman -S grub-btrfs inotify-tools
sudo systemctl enable --now grub-btrfsd.service
```

默认 `grub-btrfsd` 监视的是 `/.snapshots`（snapper 的目录），需要改成监视 Timeshift：

```bash
sudo systemctl edit grub-btrfsd.service
```

在打开的编辑器空白处粘贴：

```
[Service]
ExecStart=
ExecStart=/usr/bin/grub-btrfsd --syslog --timeshift-auto
```

保存退出，然后：

```bash
sudo systemctl daemon-reload
sudo systemctl restart grub-btrfsd.service
```

之后每次 Timeshift 创建快照，`grub-btrfsd` 都会自动跑 `grub-mkconfig`，把快照塞进 GRUB 启动菜单。

### 9.6 怎么用：回滚

**还能进桌面**：打开 Timeshift → 选目标快照 → Restore → 重启。

**进不去桌面 / 黑屏**：

1. 开机时在 GRUB 菜单选 `Arch Linux snapshots`，再选要恢复的快照进入
2. 这个快照默认**只读**挂载，先在里面做点检查，确认是想要回滚的那张
3. 然后跑：
   ```bash
   sudo timeshift --list                    # 找到快照名
   sudo timeshift --restore --snapshot '2026-05-19_22-00-01' # 例子
   ```
   或在 Timeshift GUI 里点 Restore。
4. 重启

> 进阶：装 `grub-btrfs-overlayfs` initramfs hook 后，只读快照启动时所有写操作会自动重定向到内存（overlayfs），用起来像 live-cd，不会污染快照本身。配置见 `arch-guide/docs/guide/rookie/desktop-env-and-app.md` 13 节。

---

## 第十部分：显卡驱动

虚拟机 / 仅核显的台式机大多数情况下装好 `mesa` 就齐活；但 NVIDIA 独显、双显卡笔记本、AMD 老 APU 都有各自的坑。这一节按集显 / 独显 / 双显卡分开说明。

> 按第九部分的顺序，到这一步 **Timeshift 应该已经配好并拍过快照**。装显卡驱动黑屏不算罕见，有快照就能从 GRUB 滚回去。
>
> 黑屏不要慌：用 `Ctrl + Alt + F2`–`F6` 切到 TTY，从 TTY 里改回配置 / 卸载错误的包 / `sudo timeshift --restore` 都行。

### 10.1 Intel 核显

最省心的一档，开箱即用：

```bash
sudo pacman -S mesa lib32-mesa vulkan-intel lib32-vulkan-intel intel-media-driver
```

- `vulkan-intel`：Intel HD 4000 及之后支持 Vulkan
- `intel-media-driver`：硬件视频编解码（VAAPI），Broadwell 及之后；更老的 CPU 改用 `libva-intel-driver`
- **不要装** `xf86-video-intel`（已弃用，反而会引起卡顿/撕裂）。Xorg 用内置 `modesetting` 即可

### 10.2 AMD 集显 / 独显

AMD 桌面端**全部用开源驱动**就行，按架构分两档：

- **GCN 3 及之后**（Polaris / Vega / RDNA，含锐龙 APU、所有 RX 系列）：用 **AMDGPU**
  ```bash
  sudo pacman -S mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon libva-mesa-driver mesa-vdpau
  ```
- **GCN 2 及之前**（HD 5000–8000 系列、第一代 A 系列 APU）：用开源 **ATI**
  ```bash
  sudo pacman -S mesa lib32-mesa xf86-video-ati
  ```

> 不知道架构？查显卡型号 → [TechPowerUp GPU 数据库](https://www.techpowerup.com/gpu-specs/) → 看 *Architecture* 字段。
> 闭源 AMDGPU PRO（专业图形/计算才需要）和已弃用的 Catalyst 都不要装。

### 10.3 NVIDIA 独显

NVIDIA 在 Linux 下必须装专有驱动才能跑出正常性能。按代际选包：

| 显卡代际 | 推荐包 |
| --- | --- |
| Turing（RTX 20 / GTX 16）及之后 | `nvidia-open` |
| Maxwell – Pascal（GTX 9xx / 10xx） | `nvidia` |
| Kepler（GTX 6xx / 7xx） | 官方停止支持，用 `nvidia-470xx-dkms`<sup>aur</sup> |
| Fermi（GTX 4xx / 5xx） | 用 `nvidia-390xx-dkms`<sup>aur</sup> |
| 更老 | 只能用开源 `xf86-video-nouveau`（性能差，能亮屏而已） |

主线推荐：

```bash
# Turing 及之后
sudo pacman -S nvidia-open nvidia-utils lib32-nvidia-utils nvidia-settings

# Maxwell – Pascal
sudo pacman -S nvidia nvidia-utils lib32-nvidia-utils nvidia-settings
```

> 跑非 `linux` 内核（`linux-zen` / `linux-lts` / `linux-hardened`）就把包名换 dkms 版本：`nvidia` → `nvidia-dkms`，`nvidia-open` → `nvidia-open-dkms`。

装完之后改 mkinitcpio 避免 nouveau 冲突：

```bash
sudo vim /etc/mkinitcpio.conf
# 找到 HOOKS 行，确保里面没有 "kms"。如果有，删掉它。
sudo mkinitcpio -P
```

重启生效。

#### 10.3.1 Wayland 下 N 卡

KDE / GNOME 上 N 卡 Wayland 在驱动 565+ 之后已经基本可用，但仍需要：

1. 额外装 `egl-wayland`
2. 启用 `nvidia-drm.modeset=1`：编辑 `/etc/default/grub`，在 `GRUB_CMDLINE_LINUX_DEFAULT` 里追加 `nvidia-drm.modeset=1`，然后 `sudo grub-mkconfig -o /boot/grub/grub.cfg`

### 10.4 双显卡笔记本（Intel / AMD 核显 + NVIDIA 独显）

先**按 10.1 / 10.2 + 10.3 各自装好两套驱动**。

> 老 Arch 教程里常见的 **`optimus-manager` 已停止积极维护、不支持 Wayland**。

#### 10.4.1 方案 A：PRIME render offload（默认推荐）

最轻量，无需切档。装 `nvidia-prime` 后用 `prime-run` 前缀启动需要独显的程序：

```bash
sudo pacman -S nvidia-prime
prime-run glxinfo | grep "OpenGL renderer"     # 验证：应输出 NVIDIA
prime-run steam                                # 用独显跑 Steam
```

Steam 单游戏 → 属性 → 启动选项填 `prime-run %command%`。

KDE Plasma 6 / GNOME 在文件管理器和任务栏的应用右键菜单里都内置了「使用独显运行 / Launch using dedicated GPU」入口，比命令行前缀更顺手。

> AMD 独显 + AMD/Intel 核显的笔记本更简单：`DRI_PRIME=1 %command%`，无需额外包。

#### 10.4.2 方案 B：系统级 GPU 模式切换（需要时切，重启生效）

PRIME offload 模式下独显仍处于待命状态，有少量空载功耗。**完全关闭独显省电**可用下面两个工具之一（二选一，不要同时装）：

**supergfxctl**（来自 asus-linux 项目，通用，社区活跃）：

```bash
yay -S supergfxctl
sudo systemctl enable --now supergfxd
supergfxctl -g                        # 查看当前模式
sudo supergfxctl -m Integrated        # 切到仅核显（彻底关 dGPU）
sudo supergfxctl -m Hybrid            # 切到按需混合
sudo supergfxctl -m AsusMuxDgpu       # 切到仅独显（仅部分笔记本支持）
```

**envycontrol**（Python 写的轻量 CLI，配置最少）：

```bash
yay -S envycontrol
sudo envycontrol -s integrated        # 仅核显
sudo envycontrol -s hybrid            # 混合（等同 PRIME offload）
sudo envycontrol -s nvidia            # 仅独显
sudo envycontrol -q                   # 查询当前
```

两者切换后**都必须重启**才生效（系统级换驱动加载）。日常推荐 `hybrid` 模式 + PRIME offload，电池续航在意时再切 `integrated`。

### 10.5 装完验证

```bash
sudo pacman -S mesa-utils vulkan-tools
glxinfo | grep "OpenGL renderer"     # 看当前在用哪块 GPU
vulkaninfo --summary                 # 看 Vulkan 是否就绪
```

跑分可装 `glmark2`（OpenGL）或 `vkmark`<sup>aur</sup>（Vulkan），有图形界面的小测试。

---

## 第十一部分：功耗管理

> 台式机可以略过这一节，直接跳到第十二部分。
>
> 笔记本想要正常续航**必须**装一套电源管理工具。

### 11.1 TLP（推荐，开箱即用）

[TLP](https://linrunner.de/tlp/) 是社区最成熟的电源管理工具，默认配置就够用：

```bash
sudo pacman -S tlp tlp-rdw
sudo systemctl enable tlp.service
sudo systemctl enable NetworkManager-dispatcher.service
# 屏蔽冲突服务
sudo systemctl mask systemd-rfkill.service
sudo systemctl mask systemd-rfkill.socket
sudo tlp start
```

可选图形界面：

```bash
yay -S tlpui
```

查看状态：

```bash
sudo tlp-stat -b     # 电池
sudo tlp-stat -p     # CPU
sudo tlp-stat -g     # GPU
tlp-stat -s          # 服务运行情况
```

ThinkPad 用户额外参阅 [TLP ThinkPad 说明](https://linrunner.de/tlp/installation/arch.html#thinkpads-only)。

> ⚠️ **TLP 与 GNOME 的 `power-profiles-daemon` 互斥**，二选一。装 GNOME 时会带上 ppd，要用 TLP 先：
> `sudo systemctl disable --now power-profiles-daemon`

### 11.2 auto-cpufreq（备选）

更现代、更自动化、与 ppd 不冲突的方案，适合不想看 TLP 一堆配置项的人：

```bash
yay -S auto-cpufreq
sudo systemctl enable --now auto-cpufreq
```

### 11.3 thermald（Intel 推荐叠加）

Intel CPU 用户额外开启热管理 daemon，温度过高时主动降频：

```bash
sudo pacman -S thermald
sudo systemctl enable --now thermald
```

可与 TLP / auto-cpufreq 共存。

### 11.4 其他实用小工具

```bash
sudo pacman -S powertop                 # 实时功耗分析；运行后看 Tunables 标签
sudo pacman -S s-tui                    # TUI 形式的温度 / 频率 / TDP 监控
sudo pacman -S brightnessctl            # 调亮度（Wayland 也能用）
```

`sudo powertop --auto-tune` 可以一键应用所有省电建议，但某些设置会影响外设响应（如 USB 自动挂起、网卡省电延迟）。建议先逐项试，确认无副作用后再写进 systemd 服务里持久化。

### 11.5 关于休眠

- **挂起到内存（suspend / S3）**：默认可用，合盖即生效
- **休眠到磁盘（hibernate / S4）**：**Swap 必须 ≥ 物理内存大小**，并在 GRUB 里加 `resume=UUID=<swap-uuid>` 参数。本指南第四部分默认 Swap 是「内存的 60%」 —— 要 hibernate 请回头把 Swap 调到 ≥ 内存
- **混合休眠（hybrid-sleep）**：同样要够大的 Swap

---

## 第十二部分：日常软件选择

Arch 仓库 + AUR 几乎覆盖了所有 Linux 上能跑的软件。这里只列高频和「装了就少一桩心事」那一档；完整目录见 `arch-guide/docs/app/`。

> 带 <sup>aur</sup> 的包来自 AUR，需要 `yay`（见 8.1.2）。
> 带 <sup>cn</sup> 的包来自 archlinuxcn 社区源。

### 12.1 浏览器

```bash
sudo pacman -S firefox firefox-i18n-zh-cn    # Firefox + 中文语言包
sudo pacman -S chromium                       # 开源版 Chrome
yay -S google-chrome microsoft-edge-stable-bin # Chrome / Edge 
sudo pacman -S vivaldi                        # Vivaldi
yay -S brave-bin zen-browser-bin              # Brave / Zen Browser
```

> 如果启用了 archlinuxcn 源，Brave / Zen 也可以用 `sudo pacman -S brave-bin zen-browser zen-browser-i18n-zh-cn`。
>
> Wayland 下 Chromium 系浏览器默认仍走 X11。要原生 Wayland 加启动参数：`--enable-features=UseOzonePlatform --ozone-platform=wayland`

### 12.2 即时通讯

```bash
yay -S linuxqq                                # 腾讯官方 QQ Linux 版
yay -S wechat wechat-bin                      # 微信 Linux 版，自带沙箱隔离功能
yay -S feishu-bin                             # 飞书
```

历史上的 wine 微信 / 第三方 QQ 客户端，在腾讯 2024 年放出 Linux 原生版后基本不需要了。

### 12.3 办公

```bash
sudo pacman -S libreoffice-fresh libreoffice-fresh-zh-cn   # Libre Office
yay -S wps-office wps-office-mui-zh-cn ttf-wps-fonts        # WPS
yay -S onlyoffice-bin                                        # Only Office
```

> 如果启用了 archlinuxcn 源，也可以 `sudo pacman -S onlyoffice-bin`。

### 12.4 媒体播放

```bash
sudo pacman -S mpv                  # 万能播放器，几乎一切格式
sudo pacman -S vlc                  # 备选播放器
sudo pacman -S strawberry           # 音乐播放器（Clementine 的活跃 fork）
yay -S netease-cloud-music-gtk4     # 网易云音乐第三方客户端
```

### 12.5 图像 / 创意

```bash
sudo pacman -S flameshot            # 截屏
sudo pacman -S gimp                 # Photoshop 替代
sudo pacman -S krita                # 数字绘画，比 GIMP 更适合手绘
sudo pacman -S inkscape             # 矢量图（Illustrator 替代）
sudo pacman -S darktable            # RAW 处理（Lightroom 替代）
sudo pacman -S blender              # 3D 建模 / 渲染 / 动画
sudo pacman -S obs-studio           # 录屏 / 直播
```

### 12.6 开发

```bash
# 编辑器
sudo pacman -S code                       # VS Code 开源构建（无遥测）
yay -S visual-studio-code-bin              # 官方构建（有遥测、含 Live Share 等）
yay -S vscodium-bin                        # VSCodium，无微软品牌和遥测
sudo pacman -S zed                         # Zed，现代图形代码编辑器
sudo pacman -S neovim helix                # 终端编辑器
sudo pacman -S emacs                       # Emacs 普通版
sudo pacman -S emacs-wayland               # Emacs PGTK 版，Wayland 用户二选一
sudo pacman -S gedit kate                  # GNOME / KDE 图形文本编辑器
sudo pacman -S nano msedit                 # 简单终端文本编辑器

# Shell
sudo pacman -S fish nushell                # 现代交互式 shell，不兼容 bash

# 现代 CLI
sudo pacman -S kitty alacritty wezterm ghostty          # GPU 加速终端
sudo pacman -S starship                    # 提示符
sudo pacman -S fzf ripgrep fd bat eza zoxide   # 现代化命令行工具
sudo pacman -S yazi                           # 命令行文件浏览器 
```

### 12.7 游戏

```bash
sudo pacman -S steam                  # Steam（必须先开 multilib，见 8.1.2）
sudo pacman -S lutris                 # 非 Steam 游戏管家
sudo pacman -S wine wine-mono wine-gecko winetricks   # Wine，Windows 兼容层
yay -S protonup-qt                    # 一键安装 / 更新 Proton-GE
sudo pacman -S gamemode lib32-gamemode mangohud lib32-mangohud
```

Steam 游戏 → 属性 → 启动选项 填 `gamemoderun mangohud %command%`，即可启用 CPU 调度优化 + 帧率叠加显示。

### 12.8 系统工具

```bash
sudo pacman -S htop btop             # 进程查看（btop 更好看）
sudo pacman -S fastfetch             # 系统信息（neofetch 已停更）
sudo pacman -S gparted               # 图形分区
sudo pacman -S gdu filelight         # 磁盘空间查看
sudo pacman -S flatpak               # 跨发行版包管理（沙盒）
```
### 12.9 更多字体

```bash
# 思源系列
sudo pacman -S adobe-source-han-sans-cn-fonts adobe-source-han-serif-cn-fonts adobe-source-han-mono-cn-fonts

# Noto 全家桶
sudo pacman -S noto-fonts noto-fonts-cjk noto-fonts-emoji noto-fonts-extra

# 微软系字体
yay -S ttf-ms-fonts

# 等宽字体
sudo pacman -S ttf-jetbrains-mono ttf-jetbrains-mono-nerd
yay -S nerd-fonts-meta                # 完整 Nerd Fonts
```

### 12.10 输入法补充：Rime 方案

8.2.4 已经装好了 fcitx5 + Rime 引擎。Rime 自带的朙月 / 地球拼音功能朴素，几乎所有人都会再装一套现代化的社区方案。下面两个最流行：

#### 12.10.1 雾凇拼音 rime-ice

近两年 GitHub 上最火的 Rime 配置之一，主打**开箱即用** —— 词库丰富、智能纠错、英文混输、模糊音、自定义符号都已经调好，复制粘贴就能用。


```bash
yay -S rime-ice-git
# 如果启用了 archlinuxcn 源，也可以直接用 pacman 安装同名包
```

Fcitx5 用户编辑 `~/.local/share/fcitx5/rime/default.custom.yaml`，IBus 用户编辑 `~/.config/ibus/rime/default.custom.yaml`：

```yaml
patch:
  schema_list:
    - schema: rime_ice
```

之后右键托盘 Fcitx 5 图标 → **重新部署**（或终端跑 `fcitx5 -r`），再点托盘的输入方案切换，就能看到「雾凇拼音」「雾凇拼音·简体」等条目。更多配置见 [雾凇拼音文档](https://github.com/iDvel/rime-ice)。

#### 12.10.2 万象拼音 rime-wanxiang

更"现代化"也更激进的方案：支持**云词库**（在线纠错 / 联想）、AI 同音字优化、按字频学习、丰富的模糊音和方言拼写。功能多、配置项也多，适合愿意调一调的人。

万象按拼写方案拆包，基础版包名形如 `rime-wanxiang-[拼写方案名]`，双拼辅助码增强版形如 `rime-wanxiang-pro-[拼写方案名]`：

```bash
yay -Ss rime-wanxiang
yay -S rime-wanxiang-pinyin      # 示例：全拼基础版
# 如果启用了 archlinuxcn 源，也可以用 pacman 安装对应包
```

Fcitx5 用户编辑 `~/.local/share/fcitx5/rime/default.custom.yaml`，IBus 用户编辑 `~/.config/ibus/rime/default.custom.yaml`。基础版写：

```yaml
patch:
  __include: wanxiang_suggestion:/
```

如果装的是双拼辅助码增强版，改成：

```yaml
patch:
  __include: wanxiang_pro_suggestion:/
```

由于万象拼音深配置了度快捷键，建议删掉所有非必要的 fcitx5 快捷键以免冲突。

然后重新部署。具体应该装哪个包、语法模型和功能开关，见 [万象拼音 Release / README](https://github.com/amzxyz/rime_wanxiang/releases)。

> 雾凇和万象都属于 Rime 方案配置，**不要再把两个项目手动复制到同一个 rime 用户目录里**，会冲突。用包管理器装时按包的说明启用方案即可。

#### 12.10.3 其他方案

- [**oh-my-rime**](https://github.com/Mintimate/oh-my-rime)：薄荷输入法风格，偏重美化、emoji、流行词
- [**薄荷拼音 mintype**](https://github.com/oh-my-rime/oh-my-rime)：oh-my-rime 的下游精简版
- [**plum**](https://github.com/rime/plum)：rime 官方的"包管理器"，可批量装 / 切换多套方案

#### 12.10.4 其他语言 / 词库叠加

```bash
sudo pacman -S fcitx5-anthy           # 日文
sudo pacman -S fcitx5-mozc            # 备选日文（Google 日本語输入开源版）
sudo pacman -S fcitx5-hangul          # 韩文
# 下面的词库仅适用 fcitx5-chinese-addons
yay -S fcitx5-pinyin-moegirl          # 萌娘百科词库
sudo pacman -S fcitx5-pinyin-zhwiki   # 中文维基词库
```
---

## 第十三部分：双系统常见坑位

1. **Windows 时间错乱**：Windows 默认硬件时钟当本地时间，Linux 当 UTC。按 2.1 把 Windows 也改成 UTC 是最干净的解法。
2. **GRUB 没显示 Windows**：确认 `GRUB_DISABLE_OS_PROBER=false` 已写入；进系统后再 `grub-mkconfig -o /boot/grub/grub.cfg`。
3. **Windows 大更新后 GRUB 被 Windows Boot Manager 顶掉**：开机进 BIOS，把启动顺序里的 `ARCH` 调到 `Windows Boot Manager` 之前；或者用 U 盘 chroot 进去重跑 `grub-install`。
4. **挂载 Windows NTFS 分区只读 / 损坏**：检查 Windows 是否关闭了「快速启动」，并且每次都是「关机」而不是「休眠」。
5. **第一次进 Windows 要 BitLocker 密钥**：正常现象，引导链变了。输入恢复密钥后 Windows 会重新信任新的启动环境。
6. **EFI 分区空间不够**：100 MiB 的 ESP 装 GRUB 主体已经偏紧。本指南把 ESP 挂到 `/boot/efi`、把内核留在 Btrfs 根上的 `/boot`，正是为了规避这个问题。如果你执意把 ESP 挂在 `/boot`（即让内核也住进去），那就必须先把 ESP 扩到 ≥ 512 MiB（DiskGenius 之类工具可做）。
7. **滚挂了进不去系统**：插安装 U 盘 → 进安装环境 → 按第四部分挂载好分区 → `arch-chroot /mnt` → 该回滚回滚（Btrfs 快照）、该重装重装。**不要直接重新安装整个系统**。

---

## 第十四部分：参考资料

- [ArchWiki（简体中文）](https://wiki.archlinux.org/title/Main_page_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))
- [Installation guide（ArchWiki）](https://wiki.archlinux.org/title/Installation_guide_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))
- [GRUB（ArchWiki）](https://wiki.archlinux.org/title/GRUB_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))
- [Btrfs（ArchWiki）](https://wiki.archlinux.org/title/Btrfs_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))
- 本仓库 `arch-guide/` 目录下的完整中文教程（派生自 [ArchLinuxStudio/ArchLinuxTutorial](https://github.com/ArchLinuxStudio/ArchLinuxTutorial)）

---

> 🎉 装完别忘了 `pacman -Syu`，然后欢迎来到 Arch 的世界。

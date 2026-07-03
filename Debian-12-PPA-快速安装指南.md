# Debian 12 + CIX PPA 快速安装指南

> 本手册用于指导客户在 CIX P1 平台上安装 Debian 12 系统并通过一键脚本配置 CIX PPA 开源驱动环境。

---

## 目录

1. [快速安装流程总结](#1-快速安装流程总结)
2. [安装 Debian 12 GNOME 桌面](#2-安装-debian-12-gnome-桌面)
3. [一键安装CIX P1驱动环境](#3-一键安装cix-p1驱动环境)

---

## 1. 快速安装流程总结

### 1.1 安装步骤概览
| 阶段 | 关键命令 |
|------|----------|
| **Debian12 下载地址** | [`https://archive.cixtech.com/cdimage_debian/debian-12.13.0-arm64-DVD-cix-20260514.iso`](https://archive.cixtech.com/cdimage_debian/debian-12.13.0-arm64-DVD-cix-20260514.iso) |
| **安装 Debian 12** | 制作 U 盘 → 图形化安装 → 重启 |
| **一键安装P1驱动** | `curl -fsSL https://archive.cixtech.com/cix-repo-community.sh \| sudo sh` → 选择 2 → `sudo reboot` |

### 1.2 硬件要求

- **SoC**: CIX P1 系列芯片
- **平台**: MG、Radxa、BQ、EVB

---

## 2. 安装 Debian 12 GNOME 桌面

### 2.1 下载CIX Debian12 ISO（推荐）

#### CIX ISO下载地址

[https://archive.cixtech.com/cdimage_debian/debian-12.13.0-arm64-DVD-cix-20260514.iso](https://archive.cixtech.com/cdimage_debian/debian-12.13.0-arm64-DVD-cix-20260514.iso)

### 2.2 制作安装 U 盘

使用 **[balenaEtcher](https://etcher.balena.io/)**（支持 Windows/Linux/macOS）：

1. 下载并安装 balenaEtcher（也可以使用Linux系统自带的启动盘制作应用）
2. 插入 U 盘（建议 8GB 以上）
3. 选择 ISO 文件 → 选择 U 盘 → 点击 "Flash"
4. 等待写入完成后再拔掉U盘

### 2.3 安装 Debian12

#### 启动安装程序

1. 插入 U 盘，从 U 盘启动
2. 在启动菜单中选择 `Graphical install`（图形化安装）

#### 安装步骤

| 步骤 | 操作 | 建议 |
|------|------|------|
| **语言/区域** | 选择中文/中国 | 按需选择 |
| **键盘布局** | 选择 `American English` 或 `Chinese` | 根据实际键盘 |
| **网络配置** | 配置主机名和网络 | 建议使用 DHCP |
| **用户设置** | 设置用户名和密码 | **建议**：root 密码留空，普通用户可使用 sudo |
| **分区** | 选择 `Guided - use entire disk` | 推荐自动分区 |
| **软件选择** | ✅ GNOME 桌面环境<br />✅ 标准系统工具 | 必选 |
| **GRUB 安装** | 安装到主硬盘 | 默认即可 |

#### Root 密码设置建议

**推荐方式**：root 密码留空

```
在安装过程中，当提示设置 root 密码时，直接留空跳过。
这样普通用户会自动加入 sudo 组，可使用 sudo 执行管理员命令。
```

**如果已设置 root 密码**：

```bash
# 进入系统后，添加普通用户到 sudo 组
su -
usermod -aG sudo $USER
exit
```

### 2.4 完成安装

1. 安装完成后重启系统
2. 移除 U 盘
3. 进入 Debian GNOME 桌面
4. 打开终端，继续配置 CIX PPA

---

## 3. 一键安装CIX P1驱动环境

### 3.1 执行安装脚本

```bash
# 一行命令完成配置
curl -fsSL https://archive.cixtech.com/cix-repo-community.sh | sudo sh
```

### 3.2 交互式选择

脚本会提示选择驱动版本，选择 **2** 安装开源驱动：

```
✅ Debian 12 (bookworm) detected

Please select the driver package version to install:
  1) cix-debian12-k6.6.89-driver  (Closed-source solution, Linux 6.6)
  2) cix-debian12-k6.6.89-driver-full  (Full closed-source solution, Linux 6.6)
  3) Uninstall CIX packages and configuration

Enter your choice [1-3, default 2]: 2

```

### 3.3 安装完成后的输出

```
🎉 Repository setup completed successfully!

➡ Installing CIX driver package
Installing cix-debian12-k6.6.89-driver-full...
✅ cix-debian12-k6.6.89-driver-full installed successfully

➡ Configuring cix-grub-config
✅ cix-grub-config refreshed successfully

═══════════════════════════════════════════════════
🔄 Reboot to complete driver installation
═══════════════════════════════════════════════════

Target kernel 6.6.89-cix-build-generic is now the first GRUB boot option
```

### 3.4 重启系统

```bash
sudo reboot
```

重启后验证驱动安装：

```bash
# 检查内核版本（应显示 6.6.89-cix-build-generic）
uname -r
```

---

**文档版本**: 1.1
**最后更新**: 2026 年 7 月 3 日
**适用发行版**: Debian 12 (bookworm)
**驱动方案**: 完整CIX P1驱动（内核 6.6.89）

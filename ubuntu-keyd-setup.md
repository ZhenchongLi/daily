# Ubuntu 中使用 keyd 进行按键重映射完整指南

keyd 是一个强大的 Linux 按键重映射工具，可以让你完全自定义键盘布局。本文将详细介绍如何在 Ubuntu 中安装、配置和使用 keyd，包括常见问题的解决方案。

## 1. 什么是 keyd

keyd 是一个现代的按键重映射守护进程，具有以下特点：
- 系统级按键重映射，对所有应用生效
- 支持复杂的按键组合和层级
- 配置简单，语法清晰
- 轻量级，性能优秀
- 支持热重载配置

## 2. 安装 keyd

### 2.1 从源码编译安装

```bash
# 安装依赖
sudo apt update
sudo apt install git build-essential

# 克隆源码
git clone https://github.com/rvaiya/keyd
cd keyd

# 编译和安装
make
sudo make install

# 启用服务
sudo systemctl enable keyd
sudo systemctl start keyd
```

### 2.2 验证安装

```bash
# 检查服务状态
sudo systemctl status keyd

# 查看版本信息
keyd --version
```

## 3. 基础配置

### 3.1 配置文件位置

keyd 的配置文件位于 `/etc/keyd/` 目录下，主配置文件通常命名为 `default.conf`。

### 3.2 基本配置语法

```ini
# /etc/keyd/default.conf

[ids]
*  # 匹配所有键盘设备

[main]
# 基本映射
capslock = ctrl
leftalt = meta
rightalt = altgr

# 组合键映射
ctrl+h = left
ctrl+j = down
ctrl+k = up
ctrl+l = right
```

### 3.3 我们的实际配置演进过程

#### 第一版：基础 CapsLock 映射
```ini
[ids]
*

[main]
capslock = overload(control, esc)
leftcontrol+leftalt = layer(nav)
leftcontrol+rightalt = layer(nav)
rightcontrol+leftalt = layer(nav)
rightcontrol+rightalt = layer(nav)

[nav]
h = left
j = down
k = up
l = right
```

**问题**：组合键太复杂，不够直观。

#### 第二版：改为 Alt + hjkl
```ini
[ids]
*

[main]
capslock = overload(control, esc)
leftalt = layer(nav)
rightalt = layer(nav)

[nav]
h = left
j = down
k = up
l = right
```

**问题**：与系统快捷键冲突严重
- Alt+F 打开文件菜单
- Alt+Tab 切换窗口
- Alt+数字 切换工作区

#### 第三版：CapsLock 层级导航
```ini
[ids]
*

[main]
control = capslock
capslock = overload(nav, esc)

[nav]
h = left
j = down
k = up
l = right
```

**问题**：失去了 Ctrl 功能。

#### 最终版：完美的 CapsLock 解决方案
```ini
[ids]
*

[main]
capslock = overload(control, esc)
control+h = left
control+j = down
control+k = up
control+l = right

[nav]
h = left
j = down
k = up
l = right
```

**功能**：
- 单击 CapsLock → Esc
- 按住 CapsLock → Ctrl
- Ctrl+hjkl → 方向键导航

## 4. 高级配置功能

### 4.1 overload 功能详解

`overload` 是 keyd 的核心功能之一：

```ini
# 语法：key = overload(hold_action, tap_action)
capslock = overload(control, esc)
# 按住 = Ctrl，轻击 = Esc

space = overload(shift, space)
# 按住 = Shift，轻击 = 空格
```

### 4.2 层级（Layer）系统

```ini
[main]
# 激活导航层
rightalt = layer(nav)

# 多层嵌套
leftalt = layer(symbols)

[nav]
h = left
j = down
k = up
l = right
# 在导航层中可以继续定义 overload
space = overload(shift, space)

[symbols]
h = !
j = @
k = #
l = $
```

### 4.3 条件映射

```ini
[main]
# 只在特定应用中生效
[main:firefox]
ctrl+l = ctrl+shift+l

# 排除特定应用
[main:!terminal]
ctrl+c = copy
```

### 4.4 宏定义

```ini
[main]
# 简单宏
f1 = macro(hello world)

# 复杂宏序列
f2 = macro(ctrl+a ctrl+c alt+tab ctrl+v enter)

# 带延迟的宏
f3 = macro(hello sleep(500) world)
```

## 5. 实际使用场景

### 5.1 Vim 用户配置

```ini
[main]
capslock = overload(control, esc)

# Vim 方向键 (Ctrl + hjkl)
control+h = left
control+j = down
control+k = up
control+l = right

# 快速切换窗口
control+w = alt+tab

# 页面滚动
control+u = pageup
control+d = pagedown
```

### 5.2 程序员配置

```ini
[main]
# CapsLock 作为多功能键
capslock = overload(control, esc)

# 符号输入层
rightalt = layer(symbols)

# 快速代码片段
f1 = macro(console.log())
f2 = macro(function() {\n})

[symbols]
# 常用符号
h = (
j = )
k = [
l = ]
semicolon = {
quote = }

# 箭头函数
a = macro(=>, )
```

### 5.3 游戏玩家配置

```ini
[main]
# WASD 映射到方向键
w = up
a = left
s = down
d = right

# 快速操作
space = overload(shift, space)
tab = overload(ctrl, tab)

# 游戏模式层
f12 = layer(gaming)

[gaming]
# 在游戏模式下禁用某些键
leftmeta = noop
rightmeta = noop
```

## 6. 配置管理和调试

### 6.1 重新加载配置

```bash
# 重新加载配置（推荐）
sudo keyd reload

# 重启服务
sudo systemctl restart keyd

# 强制重启
sudo systemctl stop keyd
sudo systemctl start keyd
```

### 6.2 调试和日志

```bash
# 查看服务状态
sudo systemctl status keyd

# 查看详细日志
sudo journalctl -u keyd -f

# 查看最近的日志
sudo journalctl -u keyd --no-pager -n 50

# 测试配置语法
sudo keyd -c /etc/keyd/default.conf
```

### 6.3 检查设备识别

```bash
# 查看 keyd 识别的设备
sudo keyd monitor

# 查看输入设备
ls /dev/input/
cat /proc/bus/input/devices
```

## 7. 常见问题和解决方案

### 7.1 服务无法启动

**问题症状**：
```bash
● keyd.service - key remapping daemon
   Loaded: loaded (/usr/local/lib/systemd/system/keyd.service; enabled)
   Active: failed (Result: exit-code)
```

**解决方案**：
```bash
# 检查配置文件语法
sudo keyd -c /etc/keyd/default.conf

# 检查文件权限
sudo chown root:root /etc/keyd/default.conf
sudo chmod 644 /etc/keyd/default.conf

# 手动启动查看错误
sudo keyd -v
```

### 7.2 重新加载失败

**问题症状**：
```
ERROR: Failed to connect to "/var/run/keyd.socket"
```

**解决方案**：
```bash
# socket 文件问题，重启服务
sudo systemctl restart keyd

# 或者清理 socket 文件
sudo rm -f /var/run/keyd.socket
sudo systemctl start keyd
```

### 7.3 快捷键冲突

**问题**：新配置的快捷键与系统或应用冲突。

**解决方案**：
1. 使用不常用的组合键
2. 使用层级系统避免冲突
3. 针对特定应用配置

```ini
# 使用 Meta 键（Windows 键）避免冲突
meta+h = left
meta+j = down
meta+k = up
meta+l = right

# 或使用特定应用配置
[main:!firefox]  # 除了 Firefox 外的所有应用
ctrl+l = right
```

### 7.4 某些键不响应

**问题**：部分按键映射不生效。

**排查步骤**：
```bash
# 1. 检查键盘是否被 keyd 识别
sudo keyd monitor

# 2. 查看设备匹配情况
sudo journalctl -u keyd | grep DEVICE

# 3. 测试原始输入
evtest  # 需要安装：sudo apt install evtest
```

### 7.5 X11 vs Wayland 兼容性

**Wayland 注意事项**：
- keyd 在 Wayland 下工作良好
- 某些层级功能可能有延迟
- 部分应用特定配置可能不生效

**解决方案**：
```bash
# 检查当前显示服务器
echo $XDG_SESSION_TYPE

# Wayland 优化配置
[main]
# 减少层级嵌套深度
# 使用更直接的映射
```

## 8. 性能优化

### 8.1 配置优化

```ini
# 避免过度复杂的层级
[main]
# 好的配置：直接映射
capslock = overload(control, esc)

# 避免：过深的层级嵌套
# capslock = layer(layer1)
# [layer1]
# space = layer(layer2)
# [layer2]
# ...
```

### 8.2 系统优化

```bash
# 调整 keyd 优先级
sudo systemctl edit keyd

# 添加以下内容：
[Service]
Nice=-10
IOSchedulingClass=1
IOSchedulingPriority=4
```

## 9. 配置备份和同步

### 9.1 备份配置

```bash
# 创建配置备份
sudo cp /etc/keyd/default.conf /etc/keyd/default.conf.backup

# 版本控制管理
cd /etc/keyd
sudo git init
sudo git add .
sudo git commit -m "Initial keyd configuration"
```

### 9.2 配置同步

```bash
# 导出配置
sudo tar -czf keyd-config.tar.gz /etc/keyd/

# 在新系统中恢复
sudo tar -xzf keyd-config.tar.gz -C /
sudo systemctl restart keyd
```

## 10. 扩展应用

### 10.1 结合其他工具

```bash
# 与 xdotool 结合
# 在 keyd 中触发复杂操作
f3 = macro(alt+f2)  # 打开运行对话框

# 与脚本结合
f4 = macro(ctrl+alt+t cmd("/home/user/scripts/quick-note.sh"))
```

### 10.2 多设备配置

```ini
# 针对不同键盘的配置
[ids]
1234:5678  # 特定键盘的 vendor:product ID

[main]
# 针对这个键盘的特殊配置
```

## 总结

keyd 是一个功能强大且灵活的按键重映射工具。通过本文的配置过程，我们学到了：

1. **渐进式配置**：从简单开始，逐步优化
2. **避免冲突**：选择合适的组合键避免与系统冲突
3. **充分利用 overload**：一键多用，提高效率
4. **调试方法**：使用日志和监控工具排查问题
5. **配置管理**：版本控制和备份的重要性

最终我们实现了一个完美的配置：
- CapsLock 单击 = Esc
- CapsLock 按住 = Ctrl
- Ctrl+hjkl = 方向键导航

这个配置既保持了原有功能，又增加了便利的导航方式，没有产生快捷键冲突，是一个理想的解决方案。

记住：好的配置应该是渐进式的，从最基本的需求开始，逐步添加功能，并充分测试每个变更。
---
name: network-device-autoinspection
description: Use when user asks to inspect/巡检/检查 network devices, Linux servers, or other IT equipment. Reads device list from Excel, SSH logs in, runs vendor/OS-specific commands, collects diagnostics, generates inspection report.
version: 2.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [network, inspection, ssh, huawei, ruijie, linux, server, report]
    related_skills: []
merged_from: network-device-inspection (v1.0.0 → v2.0.0)
deprecates: network-device-inspection
---

# IT设备自动巡检 Skill v2.0

## Overview
通用设备巡检框架。从Excel读取设备清单，自动识别设备类型（按厂家/操作系统分类），执行对应的巡检命令，采集全部关键数据，生成深度分析报告。

### 支持的设备类型
| 类型 | 标识字段 | 举例 |
|------|---------|------|
| **锐捷网络设备** | 厂家=锐捷/ruijie | 锐捷路由器、交换机 |
| **华为网络设备** | 厂家=华为/huawei | 华为交换机、路由器 |
| **H3C网络设备** | 厂家=H3C/h3c | H3C交换机、路由器 |
| **Cisco网络设备** | 厂家=cisco/Cisco | Cisco交换机、路由器 |
| **Linux服务器** | 厂家=linux/Linux/OS=linux | CentOS、Ubuntu、RedHat等 |
| **Windows服务器** | 厂家=windows/Windows | Windows Server（WinRM/PowerShell） |

## When to Use
- 主人说"登录设备巡检"、"检查网络设备"、"查交换机/路由器状态"、"深度巡检"
- 主人说"检查服务器"、"看Linux状态"、"查机器负载"
- 主人说"体检"、"做一次全面的设备检查"
- 需要批量检查多台设备的状态和配置

## 前置条件
1. Python + `paramiko` + `openpyxl`
2. 设备SSH可达，账号有足够权限
3. Excel格式：至少要包含**设备名/IP/厂家/用户/密码**这5列
4. Linux服务器推荐用普通用户+sudo免密，或直接用root

---

## 通用工作流程

### Step 1: 读取设备Excel
```python
import openpyxl
wb = openpyxl.load_workbook('path.xlsx')
ws = wb.active
# 自动识别表头：设备名、IP、厂家、协议、用户、密码、（可选：端口、备注）
```

### Step 2: 连通性测试
```
ping -n 2 <ip>
```
不通则跳过，记录原因。

### Step 3: SSH连接 (Paramiko实现)

```python
import paramiko, time

def connect_device(ip, user, password, port=22):
    client = paramiko.SSHClient()
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    client.connect(ip, username=user, password=password, port=port,
                   timeout=15, look_for_keys=False, allow_agent=False)
    channel = client.invoke_shell(width=200, height=500)
    channel.settimeout(10)
    time.sleep(2)
    if channel.recv_ready(): channel.recv(65535)  # drain banner
    return client, channel

def send_cmd(channel, cmd, wait=4, reads=5):
    channel.send(cmd + '\n')
    time.sleep(wait)
    output = b""
    for _ in range(reads):
        while channel.recv_ready():
            output += channel.recv(65535); time.sleep(0.3)
    return output.decode('utf-8', errors='replace')

def send_cmd_paged(channel, cmd, wait=4):
    """Send command + handle --More-- pagination."""
    channel.send(cmd + '\n'); time.sleep(wait)
    output = b""
    for _ in range(20):  # max 20 pages
        while channel.recv_ready():
            chunk = channel.recv(65535); output += chunk; time.sleep(0.3)
        if b'--More--' in output:
            channel.send(' '); time.sleep(1.5)
        else:
            break
    return output.decode('utf-8', errors='replace')
```

**华为先关分页：**
```python
def huawei_init(channel):
    """Must run before any display command on Huawei."""
    channel.send('screen-length 0 temporary\\n')
    time.sleep(1.5)
    if channel.recv_ready(): channel.recv(65535)
```

### Step 4: 分设备类型巡检

---

## 一、锐捷网络设备 (Ruijie/RGOS)

连接后 `enable` 进入特权模式：
```
show version                    # 系统版本、序列号、运行时间
show running-config             # 运行配置
show ip interface brief         # IP接口
show interface brief            # 接口状态概览
show cpu                        # CPU负载
show memory                     # 内存使用
show vlan brief                 # VLAN信息
show ip route                   # 路由表
show arp                        # ARP表
show mac-address-table          # MAC地址表
show logging                    # 日志
show environment                # 温度
show interface                  # 接口详细统计
show ip nat translations        # NAT会话
show lldp neighbors             # LLDP邻居发现
show interface description      # 接口描述
```

---

## 二、华为网络设备 (Huawei/VRP)

连接后先关分页：`screen-length 0 temporary`
```
display version                 # 系统版本、运行时间
display clock                   # 系统时间
display interface brief         # 接口+带宽利用率
display ip interface brief      # IP接口
display cpu-usage               # CPU使用率
display memory-usage            # 内存使用率
display device                  # 设备信息
display vlan                    # VLAN
display ip routing-table        # 路由表
display arp                     # ARP表
display mac-address             # MAC地址表
display logbuffer               # 日志
display lldp neighbor brief     # LLDP邻居
display stp brief               # 生成树
display interface description   # 接口描述
display current-configuration   # 运行配置（可选，数据量大）
```

> 注意：S5700-LI等低端型号不支持 `display device power/fan/temperature`

---

## 三、H3C网络设备 (H3C/Comware)

连接后 `system-view` 或直接用户视图：
```
display version
display clock
display interface brief
display ip interface brief
display cpu-usage
display memory
display device
display vlan
display ip routing-table
display arp
display mac-address
display logbuffer
display lldp neighbor-information brief
display stp brief
display environment
display current-configuration
```

---

## 四、Cisco网络设备 (IOS/IOS-XE)

连接后 `enable` 进入特权模式：
```
show version
show running-config
show ip interface brief
show interface status
show interfaces
show processes cpu
show memory statistics
show vlan brief
show ip route
show ip arp
show mac-address-table
show logging
show environment
show lldp neighbors
show cdp neighbors
show interface description
show ntp associations
show clock
```

---

## 五、Linux服务器

### 基础信息
```
hostnamectl                      # 主机名、系统版本、内核
uptime                           # 运行时间、平均负载
uname -a                         # 内核版本
dmesg -T | tail -20              # 最近内核日志
cat /etc/os-release              # OS发行版
```

### CPU
```
cat /proc/cpuinfo | grep processor | wc -l    # CPU核心数
lscpu                            # CPU详细信息
top -bn1 | head -5               # CPU负载概览
mpstat -P ALL 1 1                # 每核CPU利用率
cat /proc/loadavg                # 1/5/15分钟负载
```

### 内存
```
free -h                          # 内存总量、已用、可用
cat /proc/meminfo                # 详细内存信息
swapon --show                    # Swap使用
```

### 磁盘
```
df -h                            # 各分区使用率（重点关注 >80%）
lsblk                            # 块设备列表
du -sh /* 2>/dev/null | sort -rh | head -10   # 最大目录
```

### 网络
```
ip a                             # 所有网卡IP
ip r                             # 路由表
ss -tlnp                         # 监听端口
ss -tan | wc -l                  # 总连接数
ss -tan state time-wait | wc -l  # TIME_WAIT连接数
ip -s link                       # 网卡流量+错误统计
ping -c 2 114.114.114.114        # 外网连通性
```

### 进程
```
ps aux --sort=-%mem | head -15   # 内存Top15进程
ps aux --sort=-%cpu | head -15   # CPU Top15进程
systemctl list-units --type=service --state=running  # 运行中服务
systemctl list-units --type=service --state=failed   # 失败服务
```

### 安全
```
last -10                         # 最近登录记录
lastb | head -10                 # 登录失败记录
cat /var/log/secure | grep "Failed password" | tail -10  # SSH失败登录
journalctl -p err --since "7 days ago" | tail -20        # 最近7天错误日志
find / -perm -4000 2>/dev/null   # SUID文件
```

### 硬件
```
cat /proc/uptime                 # 运行时间
cat /proc/loadavg                # 负载
sensors                          # 温度（需要lm-sensors）
smartctl -H /dev/sda             # 磁盘健康（需要smartmontools）
```

---

## 六、Windows服务器

（使用WinRM或PowerShell Remoting，需要额外配置）

```
Get-ComputerInfo
Get-Process | Sort-Object CPU -Descending | Select -First 15
Get-Service | Where Status -eq 'Running'
Get-WmiObject Win32_LogicalDisk | Select DeviceID, Size, FreeSpace
Get-EventLog System -Newest 50 | Where EntryType -Match 'Error|Warning'
Get-NetAdapter | Select Name, Status, LinkSpeed
```

---

## Step 5: 保存原始数据

```
巡检_{设备名}_raw.txt
```

## Step 6: 深度分析报告

报告核心维度：
- **基础信息**: 型号、OS版本、运行时间、序列号
- **健康度**: CPU(负载/每核/历史峰值)、内存(总量/使用率)、温度、磁盘(>80%报警)
- **接口/网络**: 状态、带宽利用率、错误计数、双工协商
- **拓扑**: LLDP/CDP邻居、路由表、ARP表
- **安全**: 登录失败记录、异常端口、未关端口、弱密码
- **进程/服务**: 异常进程、失败服务、端口占用
- **日志**: 错误汇总、MAC漂移、频繁重启、硬件告警
- **风险等级**: 🔴高 / 🟡中 / 🟢低
- **改进建议**: 立即→短期→中期→长期

## 常见坑
1. **华为关分页**: `screen-length 0 temporary` 必须先发
2. **--More-- 分页**: 锐捷/Cisco需处理分页，发送空格键
3. **Linux sudo**: 部分命令需sudo权限，注意密码交互
4. **Linux sensors**: 默认未安装lm-sensors，需apt/yum安装
5. **不同类型的Excel格式**: 表头列名可能不同，自动适配"厂"/"厂家"/"品牌"/"型号"
6. **密码特殊字符**: `$` `!` `@` 等字符在paramiko/ssh中需注意转义
7. **大表单截断**: `display current-configuration` 数据量可能很大，可省略或设置超时
8. **新设备类型**: 遇到未列出的厂家（如烽火/中兴/迈普），先 `show version` 或 `display version` 试探，然后根据输出风格推断命令格式

## 合并记录

本技能 v2.0.0 已吸收并取代旧版 `network-device-inspection` (v1.0.0)。旧版的 paramiko 实现细节（`connect_device`、`send_cmd`、`send_cmd_paged`、`huawei_init`、--More-- 分页处理）已直接并入 Step 3，端口状态解读、各型号命令可用性等参考信息已嵌入对应章节。

## 扩展其他设备
加入新设备类型的步骤：
1. 查官方命令手册，找到相当于 `show version / show interface / show cpu` 的命令
2. 先 SSH 登录手动发几个命令试探
3. 把命令集加入 skill 的对应章节
4. 更新 skill 并通知主人

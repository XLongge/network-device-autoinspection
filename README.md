# Network Device Auto-Inspection (IT设备自动巡检)

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)

> **Hermes Agent Skill** — 通用设备巡检框架，支持多厂商网络设备和服务器自动巡检。

## 支持的设备类型

| 类型 | 厂商/OS | 识别方式 |
|------|---------|---------|
| **锐捷网络设备** | Ruijie / RGOS | 厂家=锐捷/ruijie |
| **华为网络设备** | Huawei / VRP | 厂家=华为/huawei |
| **H3C网络设备** | H3C / Comware | 厂家=H3C/h3c |
| **Cisco网络设备** | Cisco / IOS-XE | 厂家=cisco/Cisco |
| **Linux服务器** | CentOS / Ubuntu / RedHat | 厂家=linux/Linux |
| **Windows服务器** | Windows Server | 厂家=windows/Windows |

## 功能特性

- 📋 **从 Excel 读取设备清单** — 自动识别表头（设备名、IP、厂家、用户、密码等）
- 🔌 **自动连通性测试** — ping 不通则跳过，记录原因
- 🔑 **Paramiko SSH 自动登录** — 支持多厂商设备，自动检测设备类型
- 🧠 **设备类型智能识别** — 根据厂家字段自动匹配对应巡检命令集
- ⚡ **多设备并行巡检** — 支持批量并发执行
- 📊 **深度分析报告** — 自动生成包含健康度、接口、拓扑、安全等多维度的巡检报告
- 🚨 **风险等级标注** — 🔴高 / 🟡中 / 🟢低，附带改进建议

## 巡检内容

### 网络设备
- 系统版本、序列号、运行时间
- CPU 负载、内存使用率、温度
- 接口状态、带宽利用率、错误计数
- VLAN、路由表、ARP、MAC 地址表
- LLDP/CDP 邻居发现
- 配置变更检查
- 日志错误汇总

### Linux 服务器
- 系统信息、内核版本、运行时间
- CPU 每核利用率、负载
- 内存总量、使用率、Swap
- 磁盘分区使用率（>80% 报警）
- 网络连接、监听端口、TIME_WAIT 统计
- Top 进程（CPU/内存排序）
- 登录记录、SSH 暴力破解检查
- 系统服务状态

## 快速开始

### 安装依赖

```bash
pip install paramiko openpyxl
```

### 准备设备清单

创建一个 Excel 文件，包含以下列（表头可自动识别）：
- 设备名 / 名称 / hostname
- IP / 管理IP / 地址
- 厂家 / 品牌 / 厂商
- 用户 / 用户名 / username
- 密码 / password

### 执行巡检

```python
# 读取 Excel → SSH 连接 → 执行命令 → 保存原始数据 → 生成报告
python auto_inspect.py devices.xlsx
```

## 使用场景

- 每月/每周定期网络设备巡检
- 服务器批量健康检查
- 网络变更前的设备状态快照
- 故障排查时的全量信息采集
- 新设备上线验收检查

## 注意事项

- 华为设备必须先执行 `screen-length 0 temporary` 关闭分页
- 锐捷/Cisco 设备需处理 `--More--` 分页提示（发送空格）
- Linux 部分命令需要 sudo 权限
- 密码中的特殊字符（`$` `!` `@`）需注意转义
- `display current-configuration` 数据量大，建议按需执行

## License

MIT

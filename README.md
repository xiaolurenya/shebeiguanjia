<div align="center">

<img src="docs/icon.png" width="120" alt="设备管家">

# 设备管家

**内网设备资产管理系统** · 单文件部署 · 零依赖 · 数据全部保存在本地

[下载最新版](https://github.com/xiaolurenya/shebeiguanjia/releases/latest) · [介绍页](https://xiaolurenya.github.io/shebeiguanjia/) · [部署方式](#部署)

</div>

---

## 这是什么

给中小企业、弱电工程商用的**内网设备台账工具**。装在一台 Windows 电脑上，全公司通过浏览器访问，把路由器、交换机、摄像头、录像机、电脑、打印机这些设备统一管起来。

解决几个实际问题：

- 设备信息散在 Excel 里，谁也说不清哪台机器在哪、谁在用、什么时候过保
- 摄像头 IP 忘了，拿笔记本一个个试
- 交换机要配 VLAN，命令记不住，配错还得重来
- 资产盘点靠人跑，报表要手工做

## 截图

![概览](docs/dashboard.png)

<details>
<summary>更多截图</summary>

**标签打印**

![标签打印](docs/print-labels.png)

**标签成品**

![标签](docs/label-detail.png)

</details>

## 功能

### 资产台账

| 功能 | 说明 |
| --- | --- |
| 设备登记 | 编号、名称、IP、MAC、型号、序列号、部门、位置、负责人、采购信息、维保到期 |
| 唯一性校验 | 设备编号不重复，IP 逐段校验 |
| 批量导入导出 | Excel 导入、带 BOM 的 UTF-8 CSV 导出（Excel 不乱码） |
| 维保预警 | 30 天内到期、已过期分色提示 |
| 折旧统计 | 按采购价和年限算净值 |
| 操作日志 | 谁在什么时候改了什么，全程留痕 |

### 网络工具

- **IP 扫描**：CIDR 网段扫描，支持 `/24` 到 `/30`，识别摄像头端口自动归类
- **IP 管理**：网段内地址占用一览，快速找空闲 IP
- **网络拓扑**：按类型分层展示设备关系
- **扫描登记**：扫到设备后可单条补全或批量入台账

### 交换机配置

支持华为、H3C、思科、锐捷、TP-Link、大华、海康等品牌，两种模式：

- **点选配 VLAN**：选端口、选 VLAN，自动生成可粘贴的命令
- **自助配置向导**：选场景（新装上网 / 加摄像头 / 划分部门 VLAN / 三层组网），逐项填写，输出完整配置
- **防火墙策略**：生成对应品牌的 ACL / 策略语句
- **串口连接**：USB 转 Console 直连交换机，浏览器里直接敲命令

生成的命令都带注释和检查步骤，新手照着做不会配错。

### 标签与报告

- 四种标签样式：简洁、信息版、带二维码、大二维码
- 七种尺寸：A4 多列、40×20、50×30、60×40、70×50、90×50
- 实时预览，改完再打印
- 二维码可扫出设备详情页、巡检打卡页
- 一键生成资产盘点报告（可打印）

## 下载

| 文件 | 说明 |
| --- | --- |
| `shebeiguanjia-setup-1.2.4.exe` | 安装版，双击安装，桌面出图标（推荐） |
| `shebeiguanjia-portable-1.2.4.exe` | 免安装版，放任意目录双击即用 |
| `SHA256SUMS.txt` | 校验值 |

从 [Releases](https://github.com/xiaolurenya/shebeiguanjia/releases/latest) 下载。

## 部署

### 方式一：安装版（推荐）

1. 下载 `shebeiguanjia-setup-1.2.4.exe`
2. 双击安装（会请求管理员权限，因为要写 Program Files）
3. 装完桌面出现快捷方式，双击打开
4. 默认访问密码 `admin123`，**登录后请立即修改**

### 方式二：免安装版

下载 `shebeiguanjia-portable-1.2.4.exe`，放到任意目录双击。控制台会显示访问地址：

```
设备管家已启动
本机访问:  http://127.0.0.1:19880
局域网访问: http://192.168.1.100:19880
```

### 局域网访问

同一网段的电脑、手机用浏览器打开 `http://服务器IP:19880` 即可。

防火墙需要放行 19880 端口：

```powershell
netsh advfirewall firewall add rule name="设备管家" dir=in action=allow protocol=TCP localport=19880
```

## 数据安全

- 数据存在本机，不上传任何服务器，不连外网
- 密码用 scrypt 加盐哈希存储
- 会话 Cookie 为 HttpOnly
- 所有前端渲染内容做 HTML 转义，防 XSS
- 支持自动备份，可下载完整备份包

## 系统要求

| 项目 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11 / Server 2016+，64 位 |
| 内存 | 2 GB 以上 |
| 硬盘 | 200 MB |
| 浏览器 | Chrome / Edge（推荐最新版） |

## 常见问题

<details>
<summary>打开提示端口被占用</summary>

程序会自动换端口（19880 → 19881 → …），看控制台输出的实际地址。
</details>

<details>
<summary>桌面图标是旧的</summary>

Windows 图标缓存问题。任务管理器重启「Windows 资源管理器」，或运行 `ie4uinit.exe -show`。
</details>

<details>
<summary>手机连不上</summary>

1. 手机和电脑是否同一网段  
2. 电脑防火墙是否放行 19880  
3. 用电脑自带的「网络工具 → IP 管理」确认网段
</details>

<details>
<summary>数据存在哪？怎么迁移</summary>

安装版存在 `%APPDATA%\设备管家\data`，免安装版存在程序目录下的 `data`。整个目录拷走即可迁移。
</details>

## 更新记录

见 [Releases](https://github.com/xiaolurenya/shebeiguanjia/releases)。

## 说明

本仓库为**发布仓库**，仅包含安装包与文档。源码不开源。

遇到问题请提 [Issue](https://github.com/xiaolurenya/shebeiguanjia/issues)，附上系统版本和截图。

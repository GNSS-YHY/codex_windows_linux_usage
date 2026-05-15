# Windows 和 Linux 远程服务器使用 Codex 记录

本文记录如何在 Windows 本机、VS Code、以及通过 VS Code Remote-SSH 连接的 Linux 服务器上使用 OpenAI Codex CLI。

## 1. Windows 本机使用 Codex

### 1.1 安装 Node.js

1. 打开 Node.js 官网：

   https://nodejs.org/zh-cn/download

2. 选择：

   - 系统：Windows
   - 安装方式：Windows Installer / `.msi`
   - 版本：LTS
   - 架构：x64

3. 安装时保持默认选项，确保 Node.js 被加入系统 PATH。

4. 安装完成后，重启 VS Code 或 Windows Terminal。

### 1.2 检查 Node.js 和 npm

在 PowerShell 中运行：

```powershell
node -v
npm.cmd -v
```

如果 `npm -v` 报 PowerShell 执行策略错误，可以先使用：

```powershell
npm.cmd -v
```

### 1.3 安装 Codex CLI

```powershell
npm.cmd install -g @openai/codex
```

### 1.4 启动 Codex

如果直接运行 `codex` 被 PowerShell 阻止，使用：

```powershell
codex.cmd
```

建议先进入项目目录，再启动 Codex：

```powershell
cd C:\Users\lenovo\Documents\你的项目
codex.cmd
```

不要在 `C:\Windows\System32` 里启动 Codex。

### 1.5 解决 PowerShell 脚本执行策略问题

如果想以后直接使用 `npm` 和 `codex`，可以执行：

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

然后输入：

```text
Y
```

重新打开 PowerShell 后即可使用：

```powershell
npm -v
codex
```

## 2. Windows 上配置 Clash 代理给 Codex 使用

如果 Codex 出现重连、连接失败、地区不支持等问题，可以在 PowerShell 中显式设置代理。

假设 Clash 端口是 `7890`：

```powershell
$env:HTTP_PROXY="http://127.0.0.1:7890"
$env:HTTPS_PROXY="http://127.0.0.1:7890"
$env:ALL_PROXY="http://127.0.0.1:7890"
codex.cmd
```

Clash 推荐设置：

```text
System Proxy: 开
TUN Mode: 关
Allow LAN: 按需要开启
Port: 7890
```

如果 VS Code Remote-SSH 连接不稳定，优先关闭 `TUN Mode`。

## 3. VS Code 中使用 Codex

### 3.1 终端方式，推荐

1. 用 VS Code 打开项目目录。
2. 打开终端。
3. 确认当前路径是项目目录。
4. 启动 Codex：

```powershell
codex.cmd
```

这种方式比 VS Code Codex 侧边栏更稳定。

### 3.2 VS Code Codex 扩展

VS Code Codex 面板一般有两种登录方式：

- `Sign in with ChatGPT`
- `Use API Key`

如果 `Sign in with ChatGPT` 出现地区或授权失败，可以尝试代理。

如果使用 `Use API Key`，会走 API 按量计费，成本可能较高。

## 4. Linux 服务器上安装 Codex

通过 VS Code Remote-SSH 连接 Linux 服务器后，在远程终端中执行。

### 4.1 检查 Node.js 和 npm

```bash
node -v
npm -v
```

如果没有安装 Node.js/npm，需要先安装。Ubuntu/Debian 示例：

```bash
sudo apt update
sudo apt install -y nodejs npm
```

### 4.2 安装 Codex CLI

如果有 sudo 权限：

```bash
sudo npm install -g @openai/codex
```

如果没有 sudo 权限，使用用户目录安装：

```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
npm install -g @openai/codex
```

### 4.3 启动 Codex

先进入项目目录：

```bash
cd ~/GNSS_SOFT/你的项目
codex
```

## 5. Windows 代理给 Linux 远程服务器使用

如果 Codex 在 Linux 服务器上登录或运行失败，并出现类似：

```text
403 Forbidden: Country, region, or territory not supported
Connection refused (os error 111)
Stream disconnected before completion
```

需要把 Windows 上的 Clash 代理转发给 Linux 服务器。

### 5.1 Clash 设置

Windows 上 Clash 推荐：

```text
Port: 7890
Allow LAN: 开
System Proxy: 开
TUN Mode: 关
IPv6: 关
Mixin: 关
```

### 5.2 VS Code Remote-SSH 添加反向端口转发

编辑 Windows 的 SSH 配置：

```text
C:\Users\lenovo\.ssh\config
```

给服务器配置添加：

```sshconfig
RemoteForward 7890 127.0.0.1:7890
ServerAliveInterval 30
ServerAliveCountMax 6
```

完整示例：

```sshconfig
Host myserver
  HostName 服务器IP
  User shao
  Port 22
  RemoteForward 7890 127.0.0.1:7890
  ServerAliveInterval 30
  ServerAliveCountMax 6
```

保存后，重新连接 VS Code Remote-SSH。

### 5.3 Linux 服务器设置代理环境变量

在 Linux 远程终端执行：

```bash
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890
export ALL_PROXY=http://127.0.0.1:7890
```

测试代理：

```bash
curl -I -x http://127.0.0.1:7890 https://api.openai.com
```

然后启动：

```bash
codex
```

### 5.4 不想每次手动 export

先确认当前 shell：

```bash
echo $SHELL
```

如果输出是 `/bin/bash`，写入 `~/.bashrc`：

```bash
echo 'export HTTP_PROXY=http://127.0.0.1:7890' >> ~/.bashrc
echo 'export HTTPS_PROXY=http://127.0.0.1:7890' >> ~/.bashrc
echo 'export ALL_PROXY=http://127.0.0.1:7890' >> ~/.bashrc
source ~/.bashrc
```

如果输出是 `/bin/zsh`，写入 `~/.zshrc`：

```bash
echo 'export HTTP_PROXY=http://127.0.0.1:7890' >> ~/.zshrc
echo 'export HTTPS_PROXY=http://127.0.0.1:7890' >> ~/.zshrc
echo 'export ALL_PROXY=http://127.0.0.1:7890' >> ~/.zshrc
source ~/.zshrc
```

注意：`RemoteForward 7890 127.0.0.1:7890` 仍然需要保留在 Windows 的 SSH config 中。

## 6. Codex 终端模式常用方法

启动后可以直接输入中文需求，例如：

```text
帮我分析这个项目结构
```

```text
检查这个项目怎么编译和运行
```

```text
在当前目录新建一个 Fortran 程序，用于读取 SP3 文件并按给定历元进行卫星坐标线性插值，代码写到 sp3_interp.f90
```

指定文件时可以使用：

```text
解释 @src/main.cpp 的功能
```

常用命令：

```text
/help      查看帮助
/model     切换模型
/quit      退出 Codex
Ctrl + C   中断当前任务
Esc        中断当前操作或重连
```

## 7. 常见问题

### 7.1 npm 无法识别

说明 Node.js 没装好或 PATH 没刷新。安装 Node.js LTS 后，重启 VS Code 或电脑。

### 7.2 npm.ps1 或 codex.ps1 被禁止运行

PowerShell 执行策略限制。可以使用：

```powershell
npm.cmd
codex.cmd
```

或者执行：

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 7.3 Linux npm install -g 权限不足

报错类似：

```text
EACCES: permission denied, mkdir '/usr/local/lib/node_modules'
```

有 sudo 权限：

```bash
sudo npm install -g @openai/codex
```

没有 sudo 权限则使用用户目录安装，见 4.2。

### 7.4 Codex 显示 Reconnecting

通常是代理或网络不稳定。

Windows 上先设置：

```powershell
$env:HTTP_PROXY="http://127.0.0.1:7890"
$env:HTTPS_PROXY="http://127.0.0.1:7890"
$env:ALL_PROXY="http://127.0.0.1:7890"
codex.cmd
```

Linux 服务器上检查 SSH 反向转发是否生效：

```bash
curl -I -x http://127.0.0.1:7890 https://api.openai.com
```

如果连接被拒绝，重新连接 VS Code Remote-SSH，并确认 SSH config 中有：

```sshconfig
RemoteForward 7890 127.0.0.1:7890
```

### 7.5 MCP startup incomplete

类似提示：

```text
MCP startup incomplete (failed: codex_apps)
```

这通常不影响 Codex 的基本对话、读代码、改代码功能。

如果想增加等待时间，可以编辑：

```bash
nano ~/.codex/config.toml
```

加入：

```toml
[mcp_servers.codex_apps]
startup_timeout_sec = 90
```

然后重新启动：

```bash
codex
```

## 8. 推荐使用方式

最稳定的组合：

```text
Windows:
  Clash 开 System Proxy，关 TUN Mode
  PowerShell 显式设置 HTTP_PROXY / HTTPS_PROXY / ALL_PROXY
  在项目目录运行 codex.cmd

Linux 远程服务器:
  VS Code Remote-SSH 连接服务器
  SSH config 添加 RemoteForward 7890 127.0.0.1:7890
  Linux shell 配置 HTTP_PROXY / HTTPS_PROXY / ALL_PROXY
  在项目目录运行 codex
```


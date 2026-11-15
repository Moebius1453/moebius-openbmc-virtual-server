# 登录 BMC、主机和网页

本页供已经部署实验台的使用者查阅。操作端示例使用 Windows PowerShell，SSH 端口采用热实验部署的 2280、2281 和 2480；按自己的端口映射调整。

## 先辨认当前终端

| 提示符示例 | 所在位置 | 常用操作 |
|---|---|---|
| `PS C:\lab>` | Windows 本机 | SSH 登录、建立浏览器隧道 |
| `labuser@lab-server:~$` | Linux 宿主 | 查看 Docker 容器和日志 |
| `root@witherspoon:~#` | BMC | 查看管理服务、请求主机开关机 |
| `moebius@virtual-host:~$` | Debian 客体 | 运行应用、查看客体系统状态 |

SSH 登录后，同一个终端里的命令会在远端执行。要回本机，输入 exit；要同时保留远端会话，在 Windows Terminal 新开 PowerShell 标签页。

代码框标注的 powershell 和 bash 是语言标签，只复制框内命令。不要在 Debian 中输入 powershell 来尝试返回 Windows。

## 本机准备

在 Windows PowerShell 设置自己的宿主地址、账户和客体账户：

```powershell
$env:LAB_SERVER = Read-Host 'Linux 宿主地址'
$env:LAB_USER = Read-Host 'Linux 宿主 SSH 用户名'
$env:LAB_GUEST_USER = Read-Host 'Debian 客体用户名'
$env:LAB_KEY = "$env:USERPROFILE\.ssh\id_ed25519"
```

这些变量只作用于当前标签页。新标签页需要重新设置，或者将命令中的变量替换为实际值。本机公钥应分别配置到宿主和客体，私钥保留在本机。首次连接核对服务端指纹；密钥变化时先核对实例，不直接删除 known_hosts。

## 登录 BMC

执行位置：Windows PowerShell。

```powershell
ssh -J "$env:LAB_USER@$env:LAB_SERVER" -p 2280 root@127.0.0.1
```

输入 BMC 实验账户密码。成功后提示符为 root@witherspoon，查看 BMC 状态：

```bash
busctl get-property xyz.openbmc_project.State.BMC /xyz/openbmc_project/state/bmc0 xyz.openbmc_project.State.BMC CurrentBMCState
```

查看主机实际电源反馈：

```bash
busctl get-property org.openbmc.control.Power /org/openbmc/control/power0 org.openbmc.control.Power pgood
```

Ready 表示 BMC 就绪；pgood 为 i 1 表示主机有电源反馈。BMC 可以在主机关机时继续运行。开机和控制器准备方法见 [风扇策略](FAN-POLICY.md) 与 [实际负载接入](REAL-LOAD.md)。

## 登录 Debian 客体

执行位置：另一个 Windows PowerShell 标签页。先设置本页的环境变量，确保客体已经开机。

```powershell
ssh -J "$env:LAB_USER@$env:LAB_SERVER" -p 2281 -i $env:LAB_KEY "$env:LAB_GUEST_USER@127.0.0.1"
```

成功后进入客体终端，执行：

```bash
hostname
systemctl is-system-running
uptime
```

欢迎信息中的 Debian 免责声明是正常输出。输入 exit 只退出登录，不会关闭客体。

## 打开 BMC 网页

执行位置：另一个 Windows PowerShell 标签页，不是在 Debian 或 BMC 里面。先设置 LAB_USER 和 LAB_SERVER。

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 8443:127.0.0.1:2480 "$env:LAB_USER@$env:LAB_SERVER"
```

命令运行后停在那里是正常现象，保留窗口。在 Windows 浏览器打开 https://127.0.0.1:8443，使用 BMC 账户登录。确认实验地址后处理自签证书提示。

-L 左侧的 8443 在执行 ssh 的机器上监听。因此这条命令必须在运行浏览器的本机执行；如果在 Debian 内执行，端口也会建在 Debian 上。

结束时在隧道标签页按 Ctrl+C。若本机 8443 已占用，可改为 8444，并相应访问 https://127.0.0.1:8444。

遇到 no login UI 时，按 [Web UI](WEBUI.md) 检查和装载前端。网页前端与风扇控制器采用独立装载入口。

## 看懂密码提示

| 提示或现象 | 含义与处理 |
|---|---|
| 输入密码没有字符或星号 | SSH 隐藏输入，输完按回车 |
| `Enter passphrase for key ...` | 本机私钥口令 |
| `root@127.0.0.1's password:` | BMC 登录密码，核对当前端口是否为 2280 |
| 客体登录时出现密码提示 | 检查账户、公钥配置和本机私钥路径，不填 BMC 密码 |
| Debian 里执行隧道后出现宿主密码提示 | Ctrl+C，回到 Windows PowerShell 建立隧道 |

排查连接时，记录执行的命令、当前提示符和报错文字。不要把密码或私钥贴进日志。

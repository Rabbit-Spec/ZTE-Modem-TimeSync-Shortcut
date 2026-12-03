<a href="https://ifdian.net/a/Rabbit-Spec"><img src="https://img.shields.io/badge/Support-爱发电-orange.svg?style=flat-square&logo=afdian" alt="Support on Afdian"></a> <a href="https://t.me/RabbitSpec"><img src="https://img.shields.io/badge/Telegram-我的频道-26A5E4.svg?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Channel"></a> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299.svg?style=flat-square&logo=bilibili&logoColor=white" alt="Bilibili 汤圆_Lyric"></a>
<h1 align="center">ZTE-Modem-TimeSync-Shortcut</h1>

<p align="center">
  <strong>用 macOS 快捷指令一键搞定中兴光猫桥接后的时间同步</strong>
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/Rabbit-Spec/ZTE-Modem-TimeSync-Shortcut/main/IMG/1.PNG" width="800"></img>
</p>

## 📖 为什么要折腾这个？

用过中兴光猫改**桥接模式**的朋友大概都遇到过一个槽点：只要停电或重启，光猫因为不再自己拨号，连不上运营商的 NTP 服务器，系统时间就会直接退回到 `1970-01-01`。

别看只是个时间不对，留着不管还真挺烦人。最直观的是光猫后台的 System Log 全成了 1970 年的乱账，真遇上断流根本没法对时间线查原因；更坑的是，部分固件里的 `IGMP/MLD` 组播查询等内部服务会因为时间跨度异常反复重试，积攒久了甚至会拉高 CPU 负载、触发莫名其妙的 `reboot for media` 自动重启。哪怕没重启，强迫症每次登进后台看到 1970 年，总觉得网速都跟着“心理断流”了。

为了对个时间专门挂一台 24 小时开机的服务器太小题大做，所以我直接基于 macOS 自带的**快捷指令（Shortcuts）**写了个小脚本：点一下，几秒钟把本机时间精准推给光猫。

## 🌟 脚本是怎么跑的？
<p align="center">
<img src="https://raw.githubusercontent.com/Rabbit-Spec/ZTE-Modem-TimeSync-Shortcut/main/IMG/1330.PNG" width="800"></img>
</p>

市面上不少手动对时教程只精确到“分钟”，或者没算上 Telnet 握手耗时，写进去总是慢一两秒。

这个脚本用 `expect` 自动走完 Telnet 登录（默认连 `192.168.1.1`），等看到光猫弹出 `/ # ` 提示符的那一刻，立刻读取 Mac 当前时间并通过 `date -v+1S` **预先加上 1 秒传输补偿**，按 `YYYY-MM-DD HH:MM:SS` 格式下发 `date -s` 命令。写完自动退出会话，顺带调用 `osascript` 在 Mac 右上角弹一条系统通知告诉你同步到了哪一秒，干脆利落。

## 🚀 macOS 快捷指令导入

直接点下面的链接就能把做好的快捷指令加进你的 Mac：

👉 **[点击获取 macOS 快捷指令](https://www.icloud.com/shortcuts/d5d56846eb264bd8a862ef7b33766bb1)**

> **小提示**：光猫必须先开启 **Telnet 权限**。脚本里默认填的是中兴常见的 `192.168.1.1`、账号 `root`、密码 `Zte521`；如果你家光猫改过管理地址或 Telnet 密码，导入后右键编辑快捷指令，把头部的 `IP`、`USER`、`PASS` 改成自己的就行。

## 📦 跑之前装一下 `expect`

因为 macOS 默认没自带处理 Telnet 自动交互的 `expect` 工具，第一次用之前需要借 **Homebrew** 装一下（已经装过的直接跳过）：

1. **还没装 Homebrew 的话**，打开「终端」（Terminal）跑这一行：
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
2. **安装 `expect`**：
   ```bash
   brew install expect
   ```
3. 装完输入 `expect -v` 能看到版本号就齐活了（Apple Silicon 机型默认装在 `/opt/homebrew/bin/expect`，Intel 机型如果在 `/usr/local/bin/expect`，把脚本里的路径对应改一下即可）。现在直接点一下刚导入的快捷指令试试吧 ✅

---

## 💻 Windows 用户怎么办？

如果你手头用的是 Windows 电脑，我也单独准备了一份封装好的 PowerShell 脚本（仓库 `Spec/光猫时间同步.ps1` 同款），不用折腾 Homebrew：

👉 **[点击下载 Windows PowerShell 对时脚本](https://pan.baidu.com/s/1d0ZGMlaTD3GpHlY3rztzCg?pwd=ddqq)**（提取码：`ddqq`）

下载回来核对一下里面的光猫 IP 和密码，直接**右键文件 -> 选择「使用 PowerShell 运行」**就能完成对时。

---

### 📢 Telegram 频道

想第一时间获取 ZTE-Modem-TimeSync-Shortcut 的更新通知，欢迎订阅频道。  
👉 [点击加入 Telegram 频道](https://t.me/RabbitSpec)

### ☕ 赞助与支持

如果你觉得 **Rabbit-Spec** 的「ZTE-Modem-TimeSync-Shortcut」项目对你有帮助，欢迎请我喝杯咖啡。  
👉 [点击前往爱发电支持我](https://ifdian.net/a/Rabbit-Spec)

---

## 我用的机场
**我用着好用不代表你用着也好用，如果想要入手的话，建议先买一个月体验一下。任何机场都有跑路的可能。**<br>
> **「Nexitally」:** [佩奇家主站，一家全线中转线路的高端机场，延迟低速度快。](https://nxonearth.com/signupbyemail.aspx?MemberCode=0b532ff85dda43e595fb1ae17843ae6d20211110231626) <br>

> **「肯の机」:** [三网优化高端直连机场，直连机场天花板，支持协议丰富。](https://kendeji.io/#/auth?invite=uuYIpWNi) <br>

> **「TAG」:** [目前共有90+个国家地区节点，覆盖范围目前是机场里最广的。](482469.l49.net) <br>

---

## 📜 免责声明
本仓库内容仅作家庭网络折腾与技术交流参考。修改或操作光猫底层环境有一定风险，请确认自己了解所执行的命令，因操作不当造成的设备异常本人概不负责。项目基于 MIT License 开源。

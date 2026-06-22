---
{"dg-publish":true,"permalink":"//clash-verge-rev/","title":"Clash Verge Rev 配置链式代理流程","tags":["公开站点","网络代理","Clash","链式代理"]}
---


# Clash Verge Rev 配置链式代理流程

- 入口节点：机场订阅里的 VMess / SS / Trojan 等节点，负责先连出去。
- 出口代理：商家提供的 SOCKS5 / HTTP 代理，通常由 IP、端口、账号、密码组成。
- 链式代理：让流量按“本机 → 入口节点 → 出口代理 → 目标网站”的顺序转发。
## 目录
根据需求自行跳过
- [[网络代理/Clash Verge Rev 配置链式代理流程#0. 准备工作\|#0. 准备工作]]
  - [[网络代理/Clash Verge Rev 配置链式代理流程#0.1 下载与安装 Clash Verge Rev\|#0.1 下载与安装 Clash Verge Rev]]
  - [[网络代理/Clash Verge Rev 配置链式代理流程#0.2 版本检查\|#0.2 版本检查]]
  - [[网络代理/Clash Verge Rev 配置链式代理流程#0.3 机场服务商和订阅链接在哪里找\|#0.3 机场服务商和订阅链接在哪里找]]
  - [[网络代理/Clash Verge Rev 配置链式代理流程#0.4 需要的材料\|#0.4 需要的材料]]
- [[网络代理/Clash Verge Rev 配置链式代理流程#1. 配置前置代理节点\|#1. 配置前置代理节点]]
- [[网络代理/Clash Verge Rev 配置链式代理流程#2. 配置内层代理组\|#2. 配置内层代理组]]
- [[网络代理/Clash Verge Rev 配置链式代理流程#3. 配置链式代理\|#3. 配置链式代理]]
- [[网络代理/Clash Verge Rev 配置链式代理流程#4. 启动代理并验证\|#4. 启动代理并验证]]
  - [[网络代理/Clash Verge Rev 配置链式代理流程#4.1 规则、全局、TUN 模式分别应该选什么\|#4.1 规则、全局、TUN 模式分别应该选什么]]
- [[网络代理/Clash Verge Rev 配置链式代理流程#5. 常见问题\|#5. 常见问题]]

## 0. 准备工作

### 0.1 下载与安装 Clash Verge Rev
推荐使用 Clash Verge Rev。下载地址：
- 官网：[https://www.clashverge.dev/](https://www.clashverge.dev/)
- GitHub Releases：[https://github.com/clash-verge-rev/clash-verge-rev/releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)

建议优先从 GitHub Releases 下载最新版本。文件名会随着版本号变化，下面只说明应该选择哪一类安装包。
#### Windows 安装
1. 打开 [GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)。
2. 根据电脑架构选择安装包：
   - 大多数 Windows 电脑：下载 `Clash.Verge_x64-setup.exe`
   - ARM Windows 电脑：下载 `Clash.Verge_arm64-setup.exe`
   - 如果打开后白屏、WebView2 异常：下载带 `fixed_webview2` 的安装包
3. 双击安装包安装。
4. 第一次启动时，如果 Windows 安全提示拦截，确认来源是上面的官方地址后再选择允许。
5. 如果后续需要使用 TUN 模式或服务模式，可能需要管理员权限。
#### macOS 安装
1. 打开 [GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)。
2. 根据芯片选择安装包：
   - Intel 芯片 Mac：下载 `Clash.Verge_x64.dmg`
   - Apple Silicon 芯片（M1/M2/M3/M4）：下载 `Clash.Verge_aarch64.dmg`
3. 打开 `.dmg`，把 Clash Verge 拖入“应用程序”。
4. 如果提示“无法打开，因为无法验证开发者”：
   - 在“应用程序”中右键 Clash Verge，选择“打开”。
   - 或到“系统设置 → 隐私与安全性”里手动允许。
#### Linux 安装
1. 打开 [GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)。
2. 根据发行版和架构选择安装包：
   - Ubuntu / Debian / Linux Mint：下载 `Clash.Verge_版本号_amd64.deb` 或 `arm64.deb`
   - Fedora / openSUSE / RHEL 系：下载 `Clash.Verge-版本号-1.x86_64.rpm` 或 `aarch64.rpm`
   - 其他发行版：可尝试下载 `.app.tar.gz` 解压运行
Ubuntu / Debian 示例：
```bash
sudo apt install ./Clash.Verge_版本号_amd64.deb
```
Fedora 示例：
```bash
sudo dnf install ./Clash.Verge-版本号-1.x86_64.rpm
```
openSUSE 示例：
```bash
sudo zypper install ./Clash.Verge-版本号-1.x86_64.rpm
```
如果 Linux 上无法启动，通常是缺少桌面运行依赖，可以先根据报错安装 WebKitGTK、ayatana-appindicator、libssl 等相关依赖。
### 0.2 版本检查

链式节点的 UI 在 Clash Verge Rev 2.4.3 中首次加入。配置前请先到“设置”里确认版本，建议使用 2.4.3 或更高版本。

![Pasted image 20260604162107.png](/img/user/99%20Assets/image/Pasted%20image%2020260604162107.png)

如果不想升级，也可以直接修改对应的 YAML 配置文件，但那就不属于这篇图形界面教程的范围了。

### 0.3 机场服务商和订阅链接在哪里找

如果你是第一次使用 Clash不知道入口节点从哪里来。

入口节点，一般就是机场服务商提供的 Clash 订阅。你购买套餐后，在服务商后台复制订阅链接，再导入 Clash Verge Rev，软件里才会出现 VMess / SS / Trojan 等节点。

可以按这个流程找：

1. 先找一个机场服务商并注册账号。
2. 购买套餐或试用套餐。
3. 进入服务商后台，寻找类似下面的入口：
   - “仪表盘”
   - “我的订阅”
   - “一键订阅”
   - “复制订阅地址”
   - “Clash 订阅”
   - “导入 Clash / Clash Verge”
4. 复制 Clash 订阅链接。
5. 回到 Clash Verge Rev 的“订阅”页面，新增订阅并粘贴链接。

常见服务商示例（注意因为很多服务商会换域名所以下面的推荐链接不保证可靠，并且有些服务商提供的服务并不是很稳定，这里并不是宣传某个服务商，也不是强制要求你使用哪家订阅，最合理的方式还是你自己上网查找对应服务商）：
~~一般猫猫狗狗动物都有自己的服务商，浏览器里输入动物+云会跳出来一大堆服务商~~
- 猫猫云：
  - [https://maomao.cloud/index.php](https://maomao.cloud/index.php)
  - [https://www.maomaovpn.com/index.php](https://www.maomaovpn.com/index.php)
- 猫云 Catcloud：[https://catcloud.app/](https://catcloud.app/)
- MaoYun：[https://www.maoyun.org/](https://www.maoyun.org/)
请自行判断这个服务商可不可靠，比如
- 是否来自服务商公告、客服、Telegram / Discord 社群或可信教程。
- 页面域名是否和公告一致。
- 是否支持你需要的客户端，例如 Clash / Clash Verge / Shadowrocket / Stash。
- 是否有试用套餐，避免一上来就买长期套餐。
复制订阅链接时也要注意：订阅链接通常包含你的账号密钥，不要发给别人，也不要贴到公开网页或截图里。

### 0.4 需要的材料

你需要提前准备：

1. 一个可用的机场订阅，提供 VMess / SS / Trojan 等入口节点。

![Pasted image 20260604163202.png](/img/user/99%20Assets/image/Pasted%20image%2020260604163202.png)

![Pasted image 20260604163220.png](/img/user/99%20Assets/image/Pasted%20image%2020260604163220.png)

2. 商家提供的 SOCKS5 或 HTTP 代理，作为出口代理。

常见格式如下：

- SOCKS5 带账号密码：`socks5://用户名:密码@IP:端口`
- SOCKS5 不带账号密码：`socks5://IP:端口`
- HTTP 代理：`http://用户名:密码@IP:端口`
- HTTP 不带账号密码：`http://IP:端口`

示例：

```text
socks5://myuser:mypass@192.168.1.100:1080
```

注意：中间的 `@`、`:`、`/` 都要用英文符号，不要打成中文符号。

## 1. 配置前置代理节点

进入 Clash Verge Rev 后，点击“订阅”。

![79d19eff3d71ef8d73535e1a1ba895f1.jpg](/img/user/99%20Assets/image/79d19eff3d71ef8d73535e1a1ba895f1.jpg)

右键对应的代理服务商，在菜单中找到“编辑节点”。

![63532695a52f0f0ded5b8201b450c2f4.jpg](/img/user/99%20Assets/image/63532695a52f0f0ded5b8201b450c2f4.jpg)

在输入框里填入你拿到的 SOCKS5 或 HTTP 代理。

![1eb828371fc244493a18b037fa352dd8.jpg](/img/user/99%20Assets/image/1eb828371fc244493a18b037fa352dd8.jpg)

例如：

```text
socks5://myuser:mypass@192.168.1.100:1080
```

如果商家给你的不是“用户名 + 密码”格式，而只是 IP 和端口，就按照实际协议填写：

```text
socks5://192.168.1.100:1080
http://192.168.1.100:8080
```

![a3b02fd62df489bb81c880a96d530f40.jpg](/img/user/99%20Assets/image/a3b02fd62df489bb81c880a96d530f40.jpg)

填好后点击“添加前置代理节点”，然后点击“保存”。

如果添加成功，会出现一个以协议和 IP 命名的绿色节点，例如 `socks5-xxx.xxx.xxx.xxx`。

![Pasted image 20260604171610.png](/img/user/99%20Assets/image/Pasted%20image%2020260604171610.png)

## 2. 配置内层代理组
当前 Clash Verge Rev 当前 UI 里虽然写着“编辑节点”，但实际更像是给订阅新增节点；你新添加的 SOCKS5 / HTTP 出口节点，不会自动出现在机场原来的代理组里。

所以我们需要手动新建一个“内层代理组”，把两类节点放到同一个组里：

- 入口节点：机场订阅里的 VMess / SS / Trojan 等节点。
- 出口节点：刚才新增的 SOCKS5 / HTTP 节点。

多数机场都会提供分组，类似下面这样：

![Pasted image 20260604170024.png|525](/img/user/99%20Assets/image/Pasted%20image%2020260604170024.png)

回到添加节点页，点击“编辑代理组”。

![134de1405b1f0da850dc24913dd595fe.jpg](/img/user/99%20Assets/image/134de1405b1f0da850dc24913dd595fe.jpg)

新建一个代理组，名称可以自己取。建议使用容易分辨的名字，例如：

- `chain-inner`
- `链式代理-内层`
- `入口节点组`

把你想作为入口的机场节点添加进去，可以添加多个。

![38de1e731c8375e5e10aaa79c447ed16.jpg](/img/user/99%20Assets/image/38de1e731c8375e5e10aaa79c447ed16.jpg)

然后把刚才配置好的 SOCKS5 / HTTP 出口代理节点也添加进去。

![Pasted image 20260604172602.png](/img/user/99%20Assets/image/Pasted%20image%2020260604172602.png)

点击“添加前置代理组”，得到一个自己创建好的代理组，然后记得点击“保存”。

![Pasted image 20260604172743.png](/img/user/99%20Assets/image/Pasted%20image%2020260604172743.png)

到这里，内层代理组就准备好了。后面配置链式代理时，就进入这个内层代理组来选择入口节点和 SOCKS5 / HTTP 出口节点。

## 3. 配置链式代理

现在正式配置链式代理。

进入“代理”页面，找到刚才新建的内层代理组。这里应该能看到：

- 作为入口的机场节点
- 作为出口的 SOCKS5 / HTTP 节点

因为我这里用的假 IP，节点显示 `error` ，不过不影响理解流程。

![Pasted image 20260604174040.png](/img/user/99%20Assets/image/Pasted%20image%2020260604174040.png)

点击右上角的“链式代理”。

![5375e36c3e4d5e489f5a6fde77f64b2c.jpg](/img/user/99%20Assets/image/5375e36c3e4d5e489f5a6fde77f64b2c.jpg)

![Pasted image 20260604174425.png](/img/user/99%20Assets/image/Pasted%20image%2020260604174425.png)

按照下面顺序添加到右侧：

1. 入口节点：机场节点，例如 VMess / SS / Trojan。
2. 出口节点：SOCKS5 / HTTP 代理。

也就是：

```text
入口节点 → 出口 SOCKS5/HTTP 代理
```

![Pasted image 20260604174521.png](/img/user/99%20Assets/image/Pasted%20image%2020260604174521.png)

点击右上角的“连接”。

![Pasted image 20260604174553.png](/img/user/99%20Assets/image/Pasted%20image%2020260604174553.png)

如果没有报错，链式代理就配置完成了。

## 4. 启动代理并验证

回到首页，选择刚才已经配置过链式关系的 SOCKS5 / HTTP 出口节点。

![c196dde87067051cafe277d77ef10944.jpg](/img/user/99%20Assets/image/c196dde87067051cafe277d77ef10944.jpg)

正常使用时选“链式后的出口节点”。这个节点在界面上可能仍然叫 `socks5-xxx.xxx.xxx.xxx`，看起来像普通 SOCKS5 节点，但只要你刚才已经在链式代理界面里按“入口节点 → SOCKS5/HTTP 出口节点”的顺序点过“连接”，它就已经带上链式关系。

选择方式如下：

1. 在首页或对应代理组里，选择已经配置过链式关系的 SOCKS5 / HTTP 出口节点。
2. 打开系统代理。
3. 像正常使用机场一样访问网络。

![03b761a2d4b2833df83f1dfc50b28e77.jpg](/img/user/99%20Assets/image/03b761a2d4b2833df83f1dfc50b28e77.jpg)

### 4.1 规则、全局、TUN 模式分别应该选什么

- 规则模式：决定“不同网站走哪个代理组”。
- 全局模式：决定“所有流量都走同一个代理节点 / 代理组”。
- TUN 模式：决定“用虚拟网卡接管更多系统流量”，它不是一种节点选择方式。

所以 TUN 可以和规则模式一起用，也可以和全局模式一起用。打开 TUN 后，仍然要看你当前是规则模式还是全局模式。

| 使用方式 | 应该怎么选 |
| --- | --- |
| 规则模式 | 在规则命中的代理组里，选择已经配置过链式关系的 SOCKS5 / HTTP 出口节点。 |
| 全局模式 | 在 Global / 全局选择里，直接选择已经配置过链式关系的 SOCKS5 / HTTP 出口节点。 |
| TUN + 规则模式 | 和规则模式一样选。TUN 只负责接管流量，不改变代理组选择逻辑。 |
| TUN + 全局模式 | 和全局模式一样选。TUN 只负责接管流量，不改变全局节点选择逻辑。 |

不要选择“还没有配置链式关系的原始 SOCKS5 / HTTP 出口节点”，除非你就是想让本机直接连接这个出口代理。
链式代理想要的路径是：
```text
本机 → 机场入口节点 → SOCKS5/HTTP 出口代理 → 目标网站
```
如果直接选原始 SOCKS5 / HTTP 节点，路径会变成：
```text
本机 → SOCKS5/HTTP 出口代理 → 目标网站
```
这样就绕过了机场入口节点，不是这篇教程要配置的链式代理。部分出口代理还会限制入口 IP，这种情况下直接选未配置链式关系的 SOCKS5 / HTTP 节点甚至可能无法连接。
验证方式：
- 可以访问 [https://ping0.cc/](https://ping0.cc/) 检查当前 IP 和纯净度。
- 也可以访问其他 IP 查询网站，确认最终出口 IP 是否变成了 SOCKS5 / HTTP 代理的 IP。
## 5. 常见问题
### 5.1 看不到链式代理按钮
通常是 Clash Verge Rev 版本太低。请升级到 2.4.3 或更高版本。
### 5.2 出口代理一直 error
可能原因：

- SOCKS5 / HTTP 地址、端口、账号或密码填错。
- 使用了中文符号，例如中文冒号或中文 @。
- 出口代理本身不可用。
- 出口代理限制了入口 IP，导致机场节点无法连接它。

建议先单独测试出口代理是否可用，再放进链式代理里。


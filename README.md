<div align="center">

# Auv15-VPNgate

**面向 Linux VPS 的 VPNGate 节点管理与 HTTP / HTTPS / SOCKS5 代理网关**

[![License](https://img.shields.io/badge/License-GPL--3.0-334155?style=flat-square)](LICENSE)

**简体中文** · [English](docs/README.en.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md)

[本地测试](#local-test) · [快速安装](#quick-install) · [完整安装](#installation) · [连接使用](#connection) · [法律声明](#legal) · [致谢与许可](#acknowledgments)

</div>

Auv15-VPNgate 基于 AimiliVPN 二次开发，使用 Python 标准库管理 VPNGate 节点，提供节点获取与检测、连接切换、Web 管理后台，以及共用一个端口的 HTTP、HTTPS 网站代理和 SOCKS5 代理服务。

| 项目 | 默认值或支持范围 |
| --- | --- |
| Web 管理后台 | TCP `8787` + 独立安全路径 + 账号密码 |
| 本机代理 | `127.0.0.1:7928`，支持 HTTP、HTTPS `CONNECT` 和 SOCKS5 |
| 源码部署 | x64、x86、ARM64、ARM32 Linux |
| Docker 镜像 | `linux/amd64`、`linux/386`、`linux/arm64`、`linux/arm/v7` |
| 更新方式 | 系统版在线更新沿用 AimiliVPN 上游正式版；部署本仓库的定制代码请从源码安装 |

> [!IMPORTANT]
> **网络可用性提示：** 不同地区、数据中心和网络服务商可能限制 DNS、VPNGate API、GitHub 镜像或 VPN 协议。镜像与本地缓存只能提高节点列表的可用性，不能保证所有机型都能建立连接。部署前请确认所在地法律和 VPS 服务商条款允许使用 VPN/TUN。

<a id="local-test"></a>
## macOS 本地开发测试

本地预览管理页面需要 Python 3.9 或更新版本，不需要 Docker 或管理员权限。请在源码目录打开终端并运行：

```bash
VPNGATE_DATA_DIR=/tmp/auv15-vpngate-test \
UI_HOST=127.0.0.1 UI_PORT=18787 \
LOCAL_PROXY_HOST=127.0.0.1 LOCAL_PROXY_PORT=17928 \
python3 -B vpngate_manager.py
```

另开一个终端检查登录页并读取本地登录地址：

```bash
python3 -B panel_access.py health --data-dir /tmp/auv15-vpngate-test
python3 -B panel_access.py summary --data-dir /tmp/auv15-vpngate-test
```

用 Safari 打开 `summary` 显示的地址。按 `Ctrl+C` 停止服务。后台会尝试获取节点并探测出口；网络源不可用时可能没有节点数据。此方式可检查管理页面；macOS 不具备项目所需的 Linux TUN、策略路由和 OpenVPN 运行环境，因此不能验证真实 VPN 隧道。完整连接测试需在具备这些条件的 Linux VPS 上进行。

<a id="quick-install"></a>
## 快速安装

在启用了 TUN/TAP 的 Linux VPS 上下载本仓库 `main` 分支源码，并从源码安装当前版本：

```bash
curl -fL https://github.com/kityyJ/Auv15-VPNgate/archive/refs/heads/main.tar.gz -o Auv15-VPNgate-main.tar.gz && \
  tar -xzf Auv15-VPNgate-main.tar.gz && \
  cd Auv15-VPNgate-main && \
  sudo bash install.sh --local-dev
```

安装完成后，终端会显示登录地址和初始账号信息。管理面板默认监听 `0.0.0.0`，请只向可信管理 IP 放行面板端口；HTTP/SOCKS5 代理默认绑定回环地址。

<a id="installation"></a>
## 完整安装

### 运行条件

- 操作系统：Ubuntu、Debian、Alpine、CentOS、RHEL、Rocky Linux、AlmaLinux、Fedora、Oracle Linux 或 Amazon Linux。
- 权限与组件：`root`、OpenVPN、iptables、策略路由和 TUN/TAP。
- Windows 与 macOS 可作为代理客户端，但不能直接运行完整网关；Docker Desktop 也不等同于具备宿主机 TUN 能力的 Linux VPS。

<a id="source-release"></a>
### 方式一：从源码安装

当前仓库暂未发布独立的 Release 安装包。部署本仓库的定制版本时，请下载 `main` 分支源码，并在源码目录中以 `root` 执行 `sudo bash install.sh --local-dev`。该模式从当前源码安装，由管理员手动更新。

安装器部署到 `/opt/aimilivpn` 并注册系统服务，需要 Python 3.9 或更新版本。已有安装会保留管理配置。

```bash
ml                 # 打开管理菜单
ml status          # 查看状态、Web 地址和账号
ml logs            # 查看实时日志
ml restart         # 重启服务
ml password        # 重设 Web 账号密码
ml update          # 安装 AimiliVPN 上游正式版；会替换本仓库的定制代码
ml uninstall       # 卸载
```

本仓库源码更新：下载新源码后，在新源码目录重新执行 `sudo bash install.sh --local-dev`。

### 方式二：Docker Compose

Docker 主机需要 `/dev/net/tun`、host 网络以及 `NET_ADMIN`、`NET_RAW` 权限。

需要借助上游代理时，可以在 Compose 的 `.env` 中设置 `OPENVPN_UPSTREAM_HTTP` 或 `OPENVPN_UPSTREAM_SOCKS`。例如，Docker Desktop 中可设置 `OPENVPN_UPSTREAM_HTTP=http://host.docker.internal:10808`。Linux VPS 使用 host 网络且代理就在同一台机器上时，可设置 `OPENVPN_UPSTREAM_HTTP=http://127.0.0.1:10808`。该设置也会用于 TCP OpenVPN 连接。节点源默认每个地址最多等待 10 秒，代理链路较慢时可通过 `API_SOURCE_DEADLINE_SECONDS=15` 调整。

```bash
docker compose build
docker compose up -d --no-build
docker logs -f aimilivpn
```

更新容器：

```bash
docker compose build
docker compose up -d --no-build
```

不要先运行 `docker compose pull`：Compose 文件还带有上游镜像标签，拉取会使用上游预构建镜像，而不是本地定制源码。

<details>
<summary><strong>查看 docker run 命令</strong></summary>

```bash
docker build -t auv15-vpngate:local .
docker run -d \
  --name aimilivpn \
  --restart unless-stopped \
  --network host \
  --cap-add NET_ADMIN \
  --cap-add NET_RAW \
  --device /dev/net/tun:/dev/net/tun \
  -e UI_HOST=0.0.0.0 \
  -e UI_PORT=8787 \
  -e LOCAL_PROXY_HOST=127.0.0.1 \
  -e LOCAL_PROXY_PORT=7928 \
  -v aimilivpn-data:/data \
  auv15-vpngate:local
```

</details>

<details>
<summary><strong>从当前源码构建</strong></summary>

```bash
docker compose build
docker compose up -d --no-build
```

</details>

<a id="connection"></a>
## 连接与使用

### 1. 登录 Web 后台

源码安装完成后，使用终端输出的地址访问：

```text
http://服务器公网IP:面板端口/随机安全路径/
```

忘记地址时执行 `ml status`；需要重设账号密码时执行 `ml password`。

管理密码哈希保存在 `ui_auth.json`。Docker 首次登录凭据保存在仅容器管理员可读的文件中，成功登录后自动清除。

```bash
docker exec aimilivpn cat /data/ui_bootstrap.json
```

用该文件的 `secret_path`、`username` 和 `password` 登录。忘记后缀时读取 `ui_auth.json` 中的 `secret_path`。升级沿用原绑定地址和账号。面板对公网开放时，可用 HTTPS 反向代理保护登录流量。

### 2. 获取并连接节点

1. 打开安装器给出的地址并登录。面板会自动连接首个检测通过的节点，同时显示其余节点的检测进度。
2. 在节点列表中切换已通过检测的节点。点节点名称可以看入口地址、实测延迟、运营商和 IP 类型，也可以收藏或复测。
3. 用「筛选」按国家、状态、IP 类型或收藏查看当前列表。后台获取哪些国家的节点由「管理 → 订阅范围」单独设置。
4. 在「管理 → 代理与路由」选择自动、仅用收藏、固定地区或固定 IP，保存后生效。
5. 首页显示服务器本机的代理地址和经代理实测的出口 IP。需要重新测试出口时，打开「管理 → 网关自检」。

节点入口和实际出口分别查询。默认通过 [IPQuery](https://ipquery.io/) 的免费 HTTPS 接口获取归属资料，失败时尝试 [ipapi.is 匿名接口](https://ipapi.is/free-tier.html)。类型证据不足时，再按 ASN 查询 GitHub 上 [ipverse/as-ip-blocks](https://github.com/ipverse/as-ip-blocks) 的公开分类。运营商网络标为「疑似住宅 IP」，无法判断时显示「未能确认」。查询在后台分批进行，成功结果缓存 7 天，临时失败会重试。公开接口仅接收待查询的公网 IP，GitHub 查询使用 ASN。

VPNGate 官方接口不可用时，程序会尝试 AimiliVPN 上游维护的[备用订阅](https://openmili.github.io/aimili-vpngate/vpngate.csv)，再回退到本地快照。备用订阅的更新时间和可用性由上游维护；其中的节点仍需在本机检测后才能连接。

首次启动会同时获取订阅并验证一个启动候选。重启时优先复测上次使用的节点。每轮检测覆盖当前订阅范围内的全部候选，默认最多同时检测 5 个（`NODE_PROBE_WORKERS`）。每条结果会自动同步到网页。检测通过后即可切换，当前连接可在后台检测期间继续使用。可用节点在前，按国家代码分组，同国按实测延迟排列。检测中及待检测的节点居中，不可用节点排在最后。每页显示 50 条。

### 3. 在 VPS 本机使用代理

HTTP、HTTPS 网站代理和 SOCKS5 共用 `127.0.0.1:7928`。HTTPS 网站通过 HTTP 代理的 `CONNECT` 方法访问，代理地址仍填写 `http://127.0.0.1:7928`。

```bash
# HTTP / HTTPS
curl -x http://127.0.0.1:7928 https://api.ipify.org

# SOCKS5，并通过代理解析域名
curl --proxy socks5h://127.0.0.1:7928 https://api.ipify.org
```

<details>
<summary><strong>查看 Shell 环境变量与 Python 示例</strong></summary>

```bash
export http_proxy="http://127.0.0.1:7928"
export https_proxy="http://127.0.0.1:7928"
curl https://api.ipify.org
```

```python
import requests

proxies = {
    "http": "http://127.0.0.1:7928",
    "https": "http://127.0.0.1:7928",
}

response = requests.get("https://api.ipify.org", proxies=proxies, timeout=20)
print(response.text)
```

</details>

### 4. 从电脑或其他设备连接

代理默认只监听 VPS 回环地址。推荐使用 SSH 隧道，不要直接暴露代理端口：

```bash
ssh -N \
  -L 8787:127.0.0.1:8787 \
  -L 7928:127.0.0.1:7928 \
  root@VPS_IP
```

隧道建立后：

- Web：`http://127.0.0.1:8787/随机安全路径/`
- HTTP / HTTPS 代理：`127.0.0.1:7928`
- SOCKS5 代理：`127.0.0.1:7928`，支持时选择远程 DNS 或 `socks5h`

> [!WARNING]
> `7928` 默认没有面向公网的用户认证。请勿在没有防火墙、来源 IP 限制或其他可靠访问控制的情况下将其直接开放到公网。

<a id="legal"></a>
## 使用范围与法律声明

> [!CAUTION]
> 下载、部署或使用本项目即表示您应自行确认用途符合所在地法律、VPS 所在地法律、网络服务商条款及 VPNGate 的相关规则。以下内容是项目使用边界，不构成法律意见，也不能保证免除任何个人或组织依法应承担的责任。

1. **限定用途**：本项目仅用于合法的网络研究、教育、开发测试、隐私保护和经授权的网络访问，不得用于绕过依法实施的监管措施、未授权访问、攻击、扫描、垃圾信息、欺诈、侵权或其他违法活动。
2. **网络与地区限制**：不同地区和数据中心可能限制 VPNGate、GitHub 镜像或远端 VPN 节点。本项目不承诺任何地区或机型始终可用；仅应在当地法律和服务商条款允许的环境中合理使用。
3. **第三方节点**：VPNGate 节点由第三方志愿者运营，本项目不拥有、不控制也不审核这些节点，无法保证其稳定性、速度、安全性、隐私政策或日志行为。请勿通过不可信节点传输账号密码、金融信息、商业机密等敏感数据。
4. **用户责任**：节点选择、流量内容、部署位置、端口开放和账号安全均由使用者负责。因违法使用、配置不当、第三方节点、服务中断、数据泄露或账号滥用产生的后果，由使用者依法承担。
5. **无保证提供**：软件按“现状”提供，在适用法律允许的最大范围内，维护者不对可用性、适销性、特定用途适用性或间接损失作出保证。无法依法排除的责任不受本声明影响。
6. **不确定时停止使用**：如无法确认当地法律或服务商是否允许，请停止部署和使用，并咨询当地有执业资格的法律专业人士。

<a id="acknowledgments"></a>
## 致谢与许可

- 本项目基于 [AimiliVPN](https://github.com/OpenMili/aimili-vpngate) v2.1.10 二次开发。
- 节点纯净度评估、批量检测和自动切换等增强功能参考 [筋斗云 JindouYun](https://github.com/cncabc-sketch/jindouyun) 的实现。
- 本项目保留 **GPL-3.0** 许可，详见 [LICENSE](LICENSE)。

<div align="center">

[项目源码](https://github.com/kityyJ/Auv15-VPNgate) · [问题反馈](https://github.com/kityyJ/Auv15-VPNgate/issues) · [GPL-3.0 许可](LICENSE)

</div>

---
name: dsh-mobile-cloud-deploy
description: 从零在云服务器安装 DeepSeek Harness，并做成可手机使用的工作台。必须先向用户要 DeepSeek API Key、中转/HTTP 代理、登录账号，以及是否需要生图/识图；不需要的能力不要装并关掉对应插件。当用户提到「部署 dsh」「新服务器装 DeepSeek Harness」「手机端 dsh」「云端工作台」「dsh-cloud-gateway」「打 DeepSeek APK」时务必使用本 skill。面向小白：把本 skill 交给 AI 应能独立问清配置并完成部署。
triggers:
  - 部署手机端 dsh
  - 从零安装 dsh
  - 新服务器安装 dsh
  - 云端 DeepSeek Harness
  - 手机访问 dsh
  - DeepSeek API Key
  - dsh-cloud-gateway
  - dsh-web-mobile
  - dsh-mobile-files
  - 打 DeepSeek APK
---

# DSH 云端手机工作台（从零到能用）

公开仓：https://github.com/MrLukezy/dsh-mobile-cloud-deploy

对象是小白。AI 要自己问配置、自己装软件、自己验收。不要假设机器上已经有 Node、dsh 或 Nginx。

现网样例 `http://lukezystudio.cn/dsh` 只用来对照架构，**禁止**把现网密码、API Key 抄到新机器或写进仓库。

## 铁律

1. **先问再装。** 打开 [references/intake.md](references/intake.md)，把清单发给用户。没有 DeepSeek Key（或中转）不要宣称「可以聊天了」。
2. **按开关裁剪。** 用户不要识图：不装识图插件，已装就卸。用户不要生图：不装生图插件，Nginx 也不要 `/dsh-image-gen`。
3. **从安装 dsh 本身开始。** 新机器顺序是：系统准备 → Node/pnpm/dsh → 写入 Key → 本机 web 能起 → 网关 → 手机插件 →（可选）识图/生图 → Nginx → APK。
4. **密钥只写本机。** systemd 环境变量或 `~/.dsh/.credentials.yaml`（`chmod 600`）。不要写进 Git、README、插件包。
5. **一次只加一个 GitHub 插件**，确认服务还活着再加下一个。

## 先读哪份

| 何时 | 读 |
|---|---|
| 开场、Key、代理、开关 | [references/intake.md](references/intake.md) **先读完再动手** |
| 装/不装哪些插件 | [references/plugins.md](references/plugins.md) |
| 端口、Nginx、systemd | [references/nginx-and-service.md](references/nginx-and-service.md) |
| 输入栏图标 | [references/composer-and-apk.md](references/composer-and-apk.md) |
| 安卓 APK | [references/apk.md](references/apk.md) |
| 翻车点 | [references/pitfalls.md](references/pitfalls.md) |

## 架构

```
手机浏览器 / DeepSeek.apk
        │  :80 / :443
        ▼
      Nginx（可暂缓，先用 网关端口直连验收）
        ▼
 dsh-cloud-gateway    登录墙
        │  127.0.0.1:13080
        ▼
     dsh web          官方工作台
```

| 进程 | 绑定 | 新装建议 |
|---|---|---|
| `dsh web` | 仅本机 | `127.0.0.1:13080` |
| 网关 | 给 Nginx 或临时公网 | `0.0.0.0:8080`（机器上已有人占 3080 就避开） |
| Nginx | `80`/`443` | 转到网关端口 |

`--trusted-host` 必须包含公网 IP、域名、`域名:网关端口`。

## 标准流程

开场用 intake 填好开关后，按清单做。`VISION=否` 时跳过 8；`IMAGE_GEN=否` 时跳过 9 且 Nginx 不要生图路径。

```
- [ ] 0. 问齐 intake（Key / 代理 / 识图 / 生图 / 域名）
- [ ] 1. SSH 通，装 git curl 防火墙
- [ ] 2. 装 Node 22 + pnpm + dsh CLI
- [ ] 3. 写入 DeepSeek Key（和 HTTP 代理）
- [ ] 4. 第一次启动 dsh web，确认本机进程在
- [ ] 5. systemd 常驻
- [ ] 6. 装网关 + 写登录账号 + trusted-host
- [ ] 7. 装竖屏 + 手机上传 + 汉化
- [ ] 8. 仅当 VISION=是：识图插件 + 收图标 + 识图 Key
- [ ] 9. 仅当 IMAGE_GEN=是：生图插件 + Nginx /dsh-image-gen + 生图 Key
- [ ] 10. Nginx 反代（或先用 :8080/dsh 验收）
- [ ] 11. 不要的插件确认已关闭
- [ ] 12. 可选 APK
- [ ] 13. 强制刷新验收（含发一条「你好」）
```

### 0. 问配置（主动要，不要等用户自己想到）

按 [references/intake.md](references/intake.md) **把整份清单复制进对话**。至少主动要这些，用户没提也要问：

- DeepSeek API Key（或中转的 base URL + Key + 模型名）
- 服务器出网要不要 HTTP 代理
- 网关登录用户名/密码
- 要不要识图、要不要生图（默认都按「不要」）

缺 SSH、缺对话 Key、缺登录密码意向：停在这一步，说明缺什么。用户答完后先回填 intake 里的开关表，再 SSH。

现成腾讯云且用户就是那台机：可配合 `tencent-server-ssh`（`ubuntu@43.143.254.153`），但 Key 仍然要现问。

### 1. 系统准备

Ubuntu 示例：

```bash
sudo apt-get update
sudo apt-get install -y git curl ca-certificates build-essential
# 若用 Nginx：
sudo apt-get install -y nginx
```

防火墙放行 `80`、`443`；验收阶段也可临时放行 `8080`。

### 2. 从零安装 dsh

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
# 重新加载 shell 后再执行
export NVM_DIR="$HOME/.nvm"
. "$NVM_DIR/nvm.sh"
nvm install 22
nvm alias default 22
npm install -g pnpm @deepseek-ai/dsh
node -v
pnpm -v
dsh --version
```

装不上官方 npm 时：`npm install -g pnpm @deepseek-ai/dsh --registry=https://registry.npmjs.org`。

`dsh plugin` 依赖 **pnpm 在 PATH 里**。只装 npm、不装 pnpm，后面加插件会失败。

### 3. 写入对话 Key

见 intake。最少：

```bash
export DSH_HOME="${DSH_HOME:-$HOME/.dsh}"
mkdir -p "$DSH_HOME"
umask 077
# 把用户给的 Key 写进去，不要回显到聊天记录里贴完整 Key
printf 'DEEPSEEK_API_KEY: %s\n' "$DEEPSEEK_API_KEY" > "$DSH_HOME/.credentials.yaml"
chmod 600 "$DSH_HOME/.credentials.yaml"
```

有 HTTP 代理就记下来，下一步写进 systemd。中转对话：这一步先写 Key，登录后再到设置页填 base URL。

### 4. 第一次拉起官方 web

```bash
# 先不要对公网暴露官方 3080；本机探测即可
dsh web --host 127.0.0.1 --port 13080 --trusted-host 127.0.0.1
```

日志能起来再 Ctrl+C，改由 systemd 管。第一次会初始化 `web` profile。

### 5. systemd 常驻

完整 unit 见 [references/nginx-and-service.md](references/nginx-and-service.md)。把 `ExecStart` 的 `--trusted-host` 换成这台机器的 IP/域名。`Environment=` 里放 `DEEPSEEK_API_KEY` 和可选的 `http_proxy`。

```bash
systemctl --user daemon-reload
systemctl --user enable --now dsh
loginctl enable-linger "$USER"
systemctl --user is-active dsh
journalctl --user -u dsh -n 30 --no-pager
```

### 6. 登录网关

```bash
git clone https://github.com/MrLukezy/dsh-cloud-gateway.git "$HOME/dsh-cloud-gateway"
dsh plugin --profile web add "$HOME/dsh-cloud-gateway"
```

本机覆盖 `~/.dsh/profiles/web/cordis.patch.yml`（整段替换 `cloud-gateway`）：

```yaml
- id: cloud-gateway
  config:
    listenHost: 0.0.0.0
    listenPort: 8080
    basePath: /dsh
    username: 用户给的登录名
    password: 用户给的登录密码
    trustProxy: false    # 上了 Nginx 再改 true
```

重启 dsh。本机 `curl -I http://127.0.0.1:8080/dsh` 应是登录页。临时公网验收：`http://公网IP:8080/dsh`。

### 7. 手机必装（不含识图）

一次一个：

```bash
dsh plugin --profile web add github:mexiaosqwq/dsh-web-mobile
systemctl --user is-active dsh

git clone https://github.com/MrLukezy/dsh-mobile-files.git "$HOME/dsh-mobile-files"
dsh plugin --profile web add "$HOME/dsh-mobile-files"
systemctl --user is-active dsh

# ZH=是（默认）
dsh plugin --profile web add dsh-harness-zh-cn
```

网关和上传用家目录 clone + add，现网同款，方便以后 scp 热修。

`dsh-mobile-files` 必须是 **≥ 0.1.4**（输入栏图标贴紧、识图可点，且不能裁掉模型选择弹板）。装完按 [references/composer-and-apk.md](references/composer-and-apk.md) 核对：工具行 `gap: 0`，回形针/识图 22×22、`z-index: 5`，右侧 trailing **不要** `overflow: hidden`。GitHub 上若还是旧版，把参考文档里的 CSS/脚本补进 `client.js`。

### 8. 仅当 VISION=是

```bash
dsh plugin --profile web add github:moon09300731/dsh-vision-tools
# 用户要免费视觉后端且给了对应 Key 再装 dsh-free-vision
```

写入识图 Key（环境变量或插件设置）。按 [references/composer-and-apk.md](references/composer-and-apk.md) 把「📷 识图」收成 22×22 纯图标，并确认和回形针 **贴紧且都能点**（竖屏插件的 8px gap / 右侧模型名会盖住识图，必须用 mobile-files ≥ 0.1.4 压回去）。

VISION=否：跳过本节；若机器上已有这些包，按 intake 卸载。

### 9. 仅当 IMAGE_GEN=是

```bash
dsh plugin --profile web add github:LeemanCheung/dsh-image-gen
```

profile 里写 `image-gen` 的 baseUrl/model，Key 走环境变量。Nginx 增加 `/dsh-image-gen`。

IMAGE_GEN=否：不装、不反代这条；已装则卸载。

### 10. Nginx

模板见 [references/nginx-and-service.md](references/nginx-and-service.md)。最少：`/dsh`、`/assets/`、`/plugins/`、`/api`、favicon。  
**只有 IMAGE_GEN=是** 才加 `/dsh-image-gen`。  
装了 `dsh-balance` 必须加 `/query-balance`，否则界面会显示「余额不可用」。  
上 Nginx 后把网关 `trustProxy` 改为 `true`。

没有 Nginx 时：告诉用户先用 `http://IP:8080/dsh`，并提醒安全组放行 8080。

### 11. 关掉用户不要的能力

不要只是「没装」。检查 `~/.dsh/profiles/web/package.json` 的 `dependencies` 和 `dsh.profile.bundles`，以及 `cordis.patch.yml`。

VISION=否 时卸：

```bash
dsh plugin --profile web remove dsh-vision-tools
dsh plugin --profile web remove dsh-free-vision
```

IMAGE_GEN=否 时卸，并删 Nginx 的 `/dsh-image-gen`、patch 里的 `image-gen` 段：

```bash
dsh plugin --profile web remove dsh-image-gen
dsh plugin --profile web remove dsh-inline-images
```

桌宠（`whale-girl`、`dsh-whale-galgame`）默认永不安装；目录还在也不要 `link:` 回去。详见 [references/plugins.md](references/plugins.md)。

### 12. APK（仅当用户要）

按 [references/apk.md](references/apk.md)。公开发布包不带站点，现网和新机器用同一个链接：

https://github.com/MrLukezy/dsh-cloud-gateway/releases/download/v1.1.0/dsh.apk

提醒允许未知来源。打开后让用户填**自己的** `http://域名或IP/dsh`，不要代填、不要默认作者站点。不要发 `v1.0.0`。`APK=否` 只给浏览器。

### 13. 验收（对小白用大白话）

强制刷新后：

1. 打开登录页，用网关账号进去
2. 手机竖屏是抽屉，不是挤成一条的桌面侧栏
3. **设置 → 模型** 能看到 Key；新开对话能回复「你好」
4. 回形针能上传 PDF，气泡是蓝色文件名
5. VISION=是：回形针和识图是两个贴紧的小图标，识图能点中、不被右侧模型名盖住；VISION=否：底栏没有「识图」
6. IMAGE_GEN=是：能出图且不裂；IMAGE_GEN=否：不要测生图
7. APK=是：安装后先出空的「工作台地址」页，填用户自己的 `/dsh` 后能进登录页

任何一步失败：看 `journalctl --user -u dsh -n 80`，对照 [references/pitfalls.md](references/pitfalls.md)。

## 现网热修（已部署的 lukezystudio）

`link:` 目录：`/home/ubuntu/dsh-cloud-gateway`、`/home/ubuntu/dsh-mobile-files`。改完 scp + `systemctl --user restart dsh` + 强制刷新。不要全量重解析 GitHub 依赖。

## 安全

- 聊天里尽量少重复完整 Key；写入文件后提醒用户妥善保存
- HTTP 登录是明文，有域名就上 TLS
- 提交代码走 `git-commit-standard`，且不要提交 `.credentials.yaml`

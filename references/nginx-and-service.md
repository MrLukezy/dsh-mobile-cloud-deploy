# Nginx、端口、systemd

## 端口约定

| 角色 | 现网 | 新装默认 |
|---|---|---|
| 官方 `dsh web` | `127.0.0.1:13080` | 同左 |
| 网关 `dsh-cloud-gateway` | `0.0.0.0:3080` | `0.0.0.0:8080`（发布包默认就是 8080） |
| Nginx | `80` → `127.0.0.1:3080` | `80`/`443` → 网关端口 |

现网 Nginx 早就指向 3080，所以 profile 把网关改成了 3080，而不是改 Nginx 去 8080。新机器没有历史包袱时用 8080，少和别人文档打架。

网关端口必须和 `dsh web` 不同，否则插件拒绝启动。

## systemd --user（现网 `dsh.service`）

路径：`~/.config/systemd/user/dsh.service`

```ini
[Unit]
Description=DeepSeek Harness Web UI
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/ubuntu
Environment=HOME=/home/ubuntu
Environment=DSH_HOME=/home/ubuntu/.dsh
Environment=PATH=/home/ubuntu/.nvm/versions/node/v22.23.0/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/home/ubuntu/.nvm/versions/node/v22.23.0/bin/dsh web --host 127.0.0.1 --port 13080 --trusted-host 43.143.254.153 --trusted-host 43.143.254.153:3080 --trusted-host lukezystudio.cn --trusted-host lukezystudio.cn:3080 --trusted-host www.lukezystudio.cn --trusted-host www.lukezystudio.cn:3080 --trusted-host dsh.lukezystudio.cn
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```

新服务器**不要照抄上面现网 IP**。先 `which dsh` 和 `node -v`，再写一份通用 unit：

```ini
[Unit]
Description=DeepSeek Harness Web UI
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=%h
Environment=HOME=%h
Environment=DSH_HOME=%h/.dsh
Environment=PATH=/path/to/nvm/node/v22.x.x/bin:/usr/local/bin:/usr/bin:/bin
# 对话 Key（用户给的；不要写进 Git）
Environment=DEEPSEEK_API_KEY=sk-用户给的
# 仅当 HTTP_PROXY=是：
# Environment=http_proxy=http://127.0.0.1:7890
# Environment=https_proxy=http://127.0.0.1:7890
# Environment=no_proxy=127.0.0.1,localhost
# 仅当 VISION=是 / IMAGE_GEN=是 且用户给了对应 Key：
# Environment=DASHSCOPE_API_KEY=
# Environment=HFSY_API_KEY=
ExecStart=/path/to/nvm/node/v22.x.x/bin/dsh web --host 127.0.0.1 --port 13080 --trusted-host 公网IP --trusted-host 公网IP:8080 --trusted-host 域名 --trusted-host 域名:8080
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```

`PATH` / `ExecStart` 必须指向这台机 nvm 装出来的 Node 22，不要写死 `v22.23.0`。

```bash
systemctl --user daemon-reload
systemctl --user enable --now dsh
loginctl enable-linger "$USER"
```

Key 用 `Environment=` 或 `EnvironmentFile=/home/用户/.dsh/dsh.env`（`chmod 600`），不要写进 Git。

## Nginx 必须反代的路径

漏 `/dsh` `/assets/` `/plugins/` `/api` 或 favicon，登录后会白屏或插件脚本 404。  
`/dsh-image-gen` **只在 IMAGE_GEN=是** 时加；用户不要生图就不要写这条。  
`/query-balance` **装了 `dsh-balance` 就必须加**；漏了会 404，插件显示「余额不可用」，但官方账户其实可能有钱。

现网主站（和 baby-food 等同机）里的 DSH 段：

```nginx
location = /dsh { return 302 /dsh/; }
location /dsh/     { include snippets/dsh-proxy.conf; }
location /plugins/ { include snippets/dsh-proxy.conf; }
location /api      { include snippets/dsh-proxy.conf; }
# 下一行仅 IMAGE_GEN=是 时保留；新装不要生图就删掉
location /dsh-image-gen { include snippets/dsh-proxy.conf; }
# 下一行仅装了 dsh-balance 时保留
location /query-balance { include snippets/dsh-proxy.conf; }
location /assets/  { include snippets/dsh-proxy.conf; }
location = /favicon.svg { include snippets/dsh-proxy.conf; }
location = /favicon.ico { include snippets/dsh-proxy.conf; }
location = /manifest.webmanifest { include snippets/dsh-proxy.conf; }
```

`/etc/nginx/snippets/dsh-proxy.conf`（现网指向 3080；新装改成网关端口）：

```nginx
proxy_pass http://127.0.0.1:3080;
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_read_timeout 86400;
proxy_send_timeout 86400;
client_max_body_size 50m;
```

`Upgrade` 必须保留。网关曾漏 `Connection: Upgrade`，历史会话 WebSocket 同步会失败。

独立子域 `dsh.lukezystudio.cn` 的站点把整站 `location /` 转到 3080，根路径 302 到 `/dsh`。

```nginx
client_max_body_size 50m;   # 手机上传 / 识图，上限按 20MB 文件留余量
```

网关前面有 Nginx 时：`trustProxy: true`。

## 上传与识图路由

这些都走 `/api`，Nginx 反代 `/api` 即可：

| 路径 | 插件 | 用途 |
|---|---|---|
| `/api/dsh-gw-upload` | 网关 | 电脑拖入非图片 |
| `/api/dsh-mobile-files` | 手机上传 | POST 上传，GET 清单/打开文件 |
| `/api/vision-paste` | 识图 | 图片落盘 |

文件目录：

- 文档：`$DSH_HOME/uploads/` + `manifest.json`（token → 原文件名）
- 识图：`$DSH_HOME/pasted-images/`

## 改完怎么重启

```bash
sudo nginx -t && sudo systemctl reload nginx
systemctl --user restart dsh
```

SSH 到现网腾讯云时走 `tencent-server-ssh`。PowerShell 里不要写 `$(id -u)`，会被本机吃掉。

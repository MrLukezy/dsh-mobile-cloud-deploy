# 插件清单

现网 profile：`~/.dsh/profiles/web/package.json` 的 `dependencies` + `dsh.profile.bundles`。

新机器按 [intake.md](intake.md) 的开关装，不要把现网可选包一次性全倒上去。

## 核心必装（和识图/生图无关）

| 显示名 | 安装源 | 现网接入 | 做什么 |
|---|---|---|---|
| 云端网关 | `github:MrLukezy/dsh-cloud-gateway` | `link:/home/ubuntu/dsh-cloud-gateway` | 登录墙、反代、文档拖放到 `~/.dsh/uploads/`，对话框插入 `@token` |
| 竖屏导航 | `github:mexiaosqwq/dsh-web-mobile` | npm 名 `@dsh-external/dsh-mobile-nav` | 窄屏抽屉、会话全宽 |
| 手机上传 | `github:MrLukezy/dsh-mobile-files`（**≥ 0.1.4**） | `link:/home/ubuntu/dsh-mobile-files` | 回形针上传；并收紧输入栏图标间距、避免识图被盖住 |
| 汉化 | `dsh-harness-zh-cn` | `^0.1.2` | 界面中文（`ZH=否` 时跳过） |

对话能力来自官方 base + DeepSeek Key，不靠下面这些可选包。

## 按开关才装

| 开关 | 插件 | 不装 / 要关时 |
|---|---|---|
| `VISION=是` | `dsh-vision-tools`（`github:moon09300731/dsh-vision-tools`）；用户要免费后端再加 `dsh-free-vision` | `dsh plugin --profile web remove` 这两个，并收掉「识图」按钮相关补丁 |
| `IMAGE_GEN=是` | `dsh-image-gen`；可选 `dsh-inline-images` | remove 这两个，Nginx 不要 `/dsh-image-gen`，profile 去掉 `image-gen` config |

用户没说要、或没给对应 Key：按「不要」处理。空挂插件会在手机底栏多出坏按钮。

## 现网还装了（核心跑通后再问）

### 官方小工具

全部 `github:omdsh-dev/...`，bundle 名带 `@deepseek-ai/`：

- `dsh-tool-calculator`
- `dsh-tool-csv`
- `dsh-tool-diff`
- `dsh-tool-encoding`
- `dsh-tool-json`
- `dsh-tool-markdown`
- `dsh-tool-regex`
- `dsh-tool-schema`
- `dsh-tool-stat`
- `dsh-tool-time`

### 市场 / 主题 / 能力

| 包 | 源 | 备注 |
|---|---|---|
| `dshmarket` | npm | 插件市场 |
| `dsh-profile-plugin-switch` | `github:cynch18/plugin-switch` | 插件开关 |
| `dsh-liquid-glass` | `github:xingyingyuzhui/dsh-liquid-glass` | 玻璃主题 |
| `dsh-theme-cyberpunk2077` | `github:Tommy00748/dsh-theme-cyberpunk2077` | 主题 |
| `dsh-image-gen` | `github:LeemanCheung/dsh-image-gen` | **仅 IMAGE_GEN=是**。Nginx 才反代 `/dsh-image-gen`。Key 用环境变量 |
| `dsh-inline-images` | `github:3403473060/dsh-inline-images` | **仅 IMAGE_GEN=是** 可选 |
| `dsh-free-vision` | npm | **仅 VISION=是** 且用户要免费后端；没 Key 不要装 |
| `dsh-context` | npm | 上下文 |
| `@dsh-external/dsh-context-compactor` | `github:kusesad-1122/dsh-context-compactor` | 上下文压缩 |
| `dsh-balance` | npm `TwotwoPiggy/dsh-balance` | 余额。浏览器打站点根路径 `/query-balance`，Nginx 必须单独反代，否则显示「余额不可用」 |
| `@tt-a1i/archify-dsh` | npm | Archify |
| `dsh-anchored-standard` | `github:Jungod1121/dsh-anchored-standard` | 规范 |
| `@omdsh-dev/dsh-genui` | npm `0.8.6` | 生成 UI。云上 GitHub 不稳时曾从本机拷到 `/home/ubuntu/dsh-plugins/dsh-genui` 再装进 node_modules |

生图现网 profile 片段（**不要**把真实 Key 写进文档或仓库）：

```yaml
- id: image-gen
  config:
    authMode: api-key
    apiKeyEnv: HFSY_API_KEY
    baseUrl: https://www.hfsyapi.cn/v1
    model: gpt-image-2
```

## 已删除 / 不要再装

用户后来从现网 profile **拿掉了桌宠类**，新服务器默认也不要装：

| 包 | 源 | 为什么删 |
|---|---|---|
| `whale-girl` | `github:vlln/whale-girl#main` | 右下角桌宠，挡手机操作 |
| `@dsh-external/dsh-whale-galgame` | 本机 `dsh-whale-galgame` | 另一个桌宠 + Galgame，和 whale-girl **叠在一起** |

源码拷贝可能还留在 `/home/ubuntu/dsh-plugins/whale-girl`、`/home/ubuntu/dsh-plugins/dsh-whale-galgame`，但 **profile 的 dependencies / bundles 里已经没有**。不要因为目录还在就重新 `link:` 回去，除非用户明确要桌宠，且只留其中一个。

装桌宠前先问：「只要一个宠物，还是两个都不要？」默认两个都不要。

## 现网 profile 里的接入方式

```json
"dsh-cloud-gateway": "link:/home/ubuntu/dsh-cloud-gateway",
"dsh-mobile-files": "link:/home/ubuntu/dsh-mobile-files"
```

其余走 npm 或 `github:owner/repo`。`link:` 的两个是我们自己改得最勤的，改完 scp + 重启即可，不必重装。

## 安装顺序建议

1. Node + pnpm + dsh CLI，写入 DeepSeek Key
2. systemd 拉起本机 `dsh web`
3. 网关 + trusted-host，外网能登录
4. 竖屏 + 手机上传 + 汉化
5. 仅当开关打开：识图 / 生图
6. 市场、主题、官方小工具——用户点名再加

云上访问 GitHub 不稳定时：本机先 `dsh plugin add`，再把包 scp 到 `/home/ubuntu/dsh-plugins/`，拷进 `~/.dsh/profiles/web/node_modules/<包名>`，改 `package.json` 依赖指向本地或已落下的版本。不要把 `link:` 指到缺 `node_modules` 的空壳，服务会重启循环。

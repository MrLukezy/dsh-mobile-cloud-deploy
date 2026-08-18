# dsh-mobile-cloud-deploy

这是一份给 AI 用的 **Skill**：让小白把本仓库丢给 Cursor / Claude / OpenCode 等编码助手后，AI 能从零在云服务器上装好 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)，并做成手机浏览器或安卓壳能用的云端工作台。

人不用自己记 Node、Nginx、插件和踩坑。AI 必须先问清配置，再动手；没有 DeepSeek API Key（或中转）不能宣称「可以聊天了」。

## 📱 效果预览

部署完成后，在手机浏览器或安卓壳里打开 `/dsh`，就是这样一套竖屏工作台（以下为真机截图）：

| 首页 · 开始对话 | 模式选择 | 对话 · 轨迹 · 上下文 |
|---|---|---|
| <img src="screenshots/home.jpg" width="240" alt="首页：探索未至之境，描述你想要构建的内容"> | <img src="screenshots/mode-select.jpg" width="240" alt="模式选择：标准 / PTC / 极简 / 创造 / 锚定标准"> | <img src="screenshots/chat.jpg" width="240" alt="对话页：对话轨迹上下文，上下文压缩总结"> |

- **首页**：一屏直达输入框，「描述你想要构建的内容」，选好工作区和模式即可开聊；模型、质量档位、附件（回形针 / 图片）都在输入栏上。
- **模式选择**：标准、PTC、极简、创造、锚定标准五种模式随时切换，满足从日常编码到插件实验的不同需要。
- **对话页**：对话 / 轨迹 / 上下文三栏切换，支持上下文压缩总结与提示增强；底部实时显示轮数、步数、LLM 耗时与 token 速率。

## 这个 Skill 干什么

在一台新的 Ubuntu 云服务器上，按开关裁剪，完成：

1. 安装 Node 22、pnpm、`dsh` 本身
2. 写入对话 Key / HTTP 代理，用 systemd 常驻
3. 装登录网关 [dsh-cloud-gateway](https://github.com/MrLukezy/dsh-cloud-gateway)
4. 装竖屏、手机上传、汉化
5. 用户要才装识图 / 生图；不要就关掉对应插件
6. 配 Nginx（含 `/query-balance`、可选 `/dsh-image-gen`）
7. 需要时发通用安卓包，第一次打开由用户自己填 `/dsh` 地址

详细步骤在 [`SKILL.md`](SKILL.md)，开场问卷在 [`references/intake.md`](references/intake.md)。

## 怎么用

### 1. 把 Skill 交给你的 AI

克隆后，把整个目录拷到该助手会读的 skills 目录，名字保持 `dsh-mobile-cloud-deploy`：

```text
Cursor     %USERPROFILE%\.cursor\skills\dsh-mobile-cloud-deploy
OpenCode   %USERPROFILE%\.agents\skills\dsh-mobile-cloud-deploy
Claude     %USERPROFILE%\.claude\skills\dsh-mobile-cloud-deploy
```

macOS / Linux 一般是 `~/.cursor/skills/`、`~/.agents/skills/` 或项目里的 `.cursor/skills/`。

也可以不安装，直接在对话里 @ 本仓库的 `SKILL.md`，或把仓库路径发给 AI。

### 2. 对 AI 说一句

```text
帮我在云服务器上从零部署 dsh，要能用手机打开。
```

### 3. 等 AI 先问配置

按规范，AI 会先要这些，**答完再 SSH**：

- SSH 账号和公网 IP / 域名
- 工作台登录用户名、密码（浏览器打开 `/dsh` 用的，不是 DeepSeek 官网账号）
- DeepSeek API Key，或中转的 base URL / Key / 模型名
- 服务器出网要不要 HTTP 代理
- 要不要识图、生图、安卓 APK、中文界面（没提就按不要）

不要把别人的站点地址、密码或 Key 填进新机器。

### 4. 装完怎么打开

- 浏览器：`http://你的域名或IP/dsh`（没上 Nginx 时可能是 `:8080/dsh`）
- 安卓：https://github.com/MrLukezy/dsh-cloud-gateway/releases/download/v1.1.0/dsh.apk  
  包里不带站点。第一次打开填你自己的工作台地址。

## 相关仓库

| 仓库 | 作用 |
|---|---|
| [dsh-cloud-gateway](https://github.com/MrLukezy/dsh-cloud-gateway) | 登录墙和反代 |
| [dsh-mobile-files](https://github.com/MrLukezy/dsh-mobile-files) | 手机回形针上传 |
| [dsh-web-mobile](https://github.com/mexiaosqwq/dsh-web-mobile) | 竖屏抽屉 |

## 许可

MIT

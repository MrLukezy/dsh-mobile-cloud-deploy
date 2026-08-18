# 开场必问（没齐之前不准开装）

对象是小白时，用中文一次问清，**等用户答完再 SSH**。不要用现网 lukezystudio 的密码或 Key 去填新机器。用户说「先装着」而没给 DeepSeek Key：可以先装软件，但验收聊天前必须再要 Key，并明确告诉他「现在还不能对话」。

把答案记成一张表，后面步骤只看这张表。

## 必问清单（复制到对话里发给用户）

```
1. 服务器
   - SSH：用户名@IP，能不能免密登录？
   - 系统是不是 Ubuntu？
   - 公网 IP？有没有域名？
   - 已经有 Nginx 吗？要用 HTTPS 吗？

2. 工作台登录（浏览器打开 /dsh 时的账号，不是 DeepSeek 官网账号）
   - 想设的登录用户名？
   - 想设的登录密码？（至少 8 位；用户不给就启动后看 generated login）

3. 对话模型（没有这个，装完也不能聊天）
   - DeepSeek API Key？在 https://platform.deepseek.com 创建。
   - 走官方接口，还是中转/代理？
     · 官方：一般不用填 base URL
     · 中转：请给 base URL、Key、模型名
   - 这台服务器访问外网要不要 HTTP 代理？
     · 要：请给 http_proxy / https_proxy（例如 http://127.0.0.1:7890）

4. 额外能力（不要默认全开）
   - 要识图吗？要的话请给识图 Key 和提供方（官方视觉 / 智谱 / 通义 DashScope / 其它兼容接口）
   - 要生图吗？要的话请给生图 Key、base URL、模型名
   - 要安卓 APK 吗？要的话发 GitHub `v1.1.0` 通用包，打开后用户自己填 `/dsh`
   - 要中文界面吗？（默认要）
```

用户没提桌宠：不要装。用户没提主题/市场/一堆官方小工具：先不装，核心跑通再问。

## 功能开关（后面所有步骤看这里）

| 开关 | 用户说「要」 | 用户说「不要」或没提 |
|---|---|---|
| `CHAT` | 必须有 DeepSeek Key 或中转 | 不能宣布部署完成 |
| `VISION` | 装识图插件，要 Key，收紧识图图标 | **不装**；已装则卸载 |
| `IMAGE_GEN` | 装生图插件，要 Key，Nginx 加 `/dsh-image-gen` | **不装**；已装则卸载；Nginx 不要这条 |
| `APK` | 发 GitHub `v1.1.0` 通用包，用户自填地址 | 只给浏览器地址 |
| `ZH` | 装汉化（默认开） | 跳过汉化 |
| `HTTP_PROXY` | 写入 systemd 环境变量 | 不写代理 |

没给识图/生图 Key 却说「先开着」：当作不要，先关插件，避免底栏多出坏掉的按钮。

用户答完后，AI **必须先回填这张表再动手**，缺项继续问，不要默默用现网值填：

```
SSH=
系统=
公网IP=
域名=
NGINX=
HTTPS=
登录用户名=
登录密码=已收到/未给
CHAT=是/否
DEEPSEEK_KEY=已收到/未给
中转=否 / 是（baseURL=  模型=）
HTTP_PROXY=否 / 是（地址=）
VISION=否 / 是（提供方= Key=已收到/未给）
IMAGE_GEN=否 / 是（baseURL= 模型= Key=已收到/未给）
APK=否/是
ZH=是/否
```

## 对话模型怎么落到机器上

优先顺序（高到低）：

1. systemd 环境变量 `DEEPSEEK_API_KEY=`（官方 Key）
2. `$DSH_HOME/.credentials.yaml`，权限必须 `600`，否则 dsh 可能拒读：

```yaml
DEEPSEEK_API_KEY: sk-用户给的key
```

```bash
umask 077
printf 'DEEPSEEK_API_KEY: %s\n' "$KEY" > "$DSH_HOME/.credentials.yaml"
chmod 600 "$DSH_HOME/.credentials.yaml"
```

3. 登录后 **设置 → 模型** 里粘贴（适合小白事后补）

中转/代理对话（不是 HTTP 代理）：

- 要齐：`base URL`、`API Key`、`模型名`
- 装完后带用户在 **设置 → 模型 / 提供方** 填进去，或按该中转文档写环境变量
- 不要把中转 Key 写进 Git 或插件发布包

HTTP 代理（机器出不去网）：

```ini
# dsh.service 的 [Service] 里
Environment=http_proxy=http://127.0.0.1:7890
Environment=https_proxy=http://127.0.0.1:7890
Environment=no_proxy=127.0.0.1,localhost
```

代理本身怎么装（clash / tinyproxy）问用户，不要擅自装一个来路不明的客户端。

## 识图 / 生图 Key

| 开关 | 典型变量或配置 | 插件 |
|---|---|---|
| `VISION` | 随提供方：`DASHSCOPE_API_KEY` 等；或插件设置页 | `dsh-vision-tools`，可选 `dsh-free-vision` |
| `IMAGE_GEN` | 例如 `HFSY_API_KEY` + profile 里 `image-gen` 的 baseUrl/model | `dsh-image-gen`，可选 `dsh-inline-images` |

用户没给对应 Key：关开关，不要装插件「空转」。

## 卸载（用户明确不要时）

```bash
dsh plugin --profile web remove dsh-vision-tools
dsh plugin --profile web remove dsh-free-vision
dsh plugin --profile web remove dsh-image-gen
dsh plugin --profile web remove dsh-inline-images
```

然后打开 `~/.dsh/profiles/web/package.json`，确认 `dependencies` 和 `dsh.profile.bundles` 里没有这些名字。再打开 `cordis.patch.yml`，删掉 `image-gen` / 识图相关 config 段。

重启：`systemctl --user restart dsh`。

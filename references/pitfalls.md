# 踩过的坑

## 没问 Key 就装完

小白最常见的结果是「页面能开，但发不了言」。开场必须要 DeepSeek API Key 或中转；没有 Key 可以装壳，但不能说部署完成。中转还要 base URL 和模型名。服务器出不去网要问 HTTP 代理。

## 不要默认全开识图 / 生图

用户没提、或没给对应 Key：不装 `dsh-vision-tools` / `dsh-free-vision` / `dsh-image-gen` / `dsh-inline-images`。已经装了就 `dsh plugin --profile web remove`，并删 Nginx `/dsh-image-gen`。空挂插件会在手机底栏多出坏按钮，比少一个功能更糟。

## 不要对现网 profile 全量重装 GitHub 依赖

`dsh plugin --profile web add github:...` 在已有一堆 `github:` 依赖的 profile 上，会触发 pnpm 重新解析**全部** GitHub 包。云上访问 GitHub 不稳时会卡住，服务起不来。

现网改自己的两个插件：只 `scp` 到 `link:` 目录，然后 `systemctl --user restart dsh`。

批量装新插件时：一次只加一个，确认 `systemctl --user is-active dsh` 再加下一个。失败就停，不要连环 `add`。

## 官方输入框只收图片

png/jpeg/webp/gif 走官方附件。PDF、Markdown、Office 拖进去官方不收，还会弹出「拖到此处」遮罩。

网关拦截文档 drop 后必须 `dispatchEvent('dragend')`，否则官方遮罩卡死。图片不要拦，交给官方。

手机没有可靠拖放，所以另做回形针插件，不要在手机上指望拖文件。

## `@` 资源不能用完整路径

官方高亮正则是 `(^|\s)([/@])([\w-]+)`。路径、点号、中文都不会变成蓝色引用。

所以上传写入 `@report-pdf` 这种 token，文件落在 `uploads/<token>`，界面再把 chip 收成原文件名。不要退回「请阅读这些文件：/home/ubuntu/.dsh/uploads/....pdf」。

## 生图预览不在 `/dsh` 下

`dsh-image-gen` 读图走站点根路径 `/dsh-image-gen/...`。Nginx 只反代 `/dsh` 和 `/api` 时，图已经生成但页面裂开。

## 余额插件显示「余额不可用」

`dsh-balance`（TwotwoPiggy）在浏览器请求站点根路径 `/query-balance`，不在 `/dsh` 下。主站只反代 `/dsh` 时这条是 404，界面就写「余额不可用」。

先别怀疑 Key。本机 `curl http://127.0.0.1:13080/query-balance` 和官方 `GET https://api.deepseek.com/user/balance` 能通，就只差 Nginx：

```nginx
location /query-balance { include snippets/dsh-proxy.conf; }
```

未登录会 302 到登录页，属正常；登录后再强制刷新。没装这个插件就不要加这条。

## WebSocket 要 Upgrade

反代和网关转发升级请求时，`Connection: Upgrade` 必须在。否则历史会话同步失败。

## `--trusted-host`

公网 Host 不在名单里，登录后模型和 WS 被官方围栏拦住。IP、域名、`域名:网关端口` 都要写。

设置页部分特权接口只认回环。网关会在登录后改 Host 并去掉会 403 的 Fetch Metadata。这是网关已经做的，新装用当前 `dsh-cloud-gateway` 即可，不要再手改官方包。

## 桌宠不要两个一起装

`whale-girl` 和 `dsh-whale-galgame` 都会在右下角放宠物，手机上叠在抽屉按钮上。用户已从现网 profile 删除。新装默认不要。目录还在 `/home/ubuntu/dsh-plugins/` 也不要自动 link 回去。

## link 空壳会重启循环

把缺依赖的目录 `link:` 进 profile，dsh 起不来。要么拷完整包到 `node_modules`，要么用 npm/github 装完整版本。

## 网关发布包不能带现网密码

`cordis.patch.yml` 只插插件行。账号写本机 profile 或「设置 → 网关」。曾经审查过：补丁写死密码就不能上架。

## PowerShell 转义

从 Windows SSH 到 Linux 时，`$(id -u)`、复杂引号会被本机吃掉。远程命令写死路径，或先把脚本 scp 再 `bash /tmp/xxx.sh`。

## 客户端缓存

改 `client.js` / `client.bundle.js` 后要重启 dsh，并让用户**强制刷新**。只重启不够，只刷新也不够。

## 回形针和识图间距疏、识图点不到

竖屏插件 `dsh-web-mobile` 用更高优先级把工具行打成 `gap: 8px`，并把右侧模型名设成 `flex: 1`，在手机上会盖住最右边的识图图标。官方默认还是 `gap: 16px`。

不要只写 `gap: 2px`，会被竖屏插件盖回去。必须用 `dsh-mobile-files` ≥ **0.1.4**：工具行 `gap: 0`、左侧簇 `flex: 0 0 auto`、两个图标 22×22 且 `z-index: 5`。选择器用 `[class*="_tools"]`，再用 `setProperty(..., "important")`。改完强制刷新。

**不要**给右侧 trailing 加 `overflow: hidden`，模型选择弹板会被裁掉。0.1.3 踩过这个坑。

## 识图插件升级会丢图标补丁

`dsh-vision-tools` 是第三方。`dsh plugin` 一升级，`lib/client.bundle.js` 会回到「📷 识图」。升级后按 `composer-and-apk.md` 再补，或依赖 `dsh-mobile-files` 的运行时收折。

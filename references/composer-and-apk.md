# 输入栏图标

安卓安装包不在这里。下载和分流见 [apk.md](apk.md)。

识图相关步骤只在 intake 的 `VISION=是` 时做。用户不要识图：不要装 `dsh-vision-tools`，也不要改它的 `client.bundle.js`。回形针收紧（`dsh-mobile-files` ≥ 0.1.4）始终要做。

## 问题是怎么来的

官方输入栏左侧 `conversation.input.left` 是列表槽，渲染在 InputBar 的 `.tools` 里，**默认 `gap: 16px`**。

两个插件各塞一个控件：

1. `dsh-vision-tools` 原样是白底边框按钮，文案「📷 识图」，又宽又高。
2. `dsh-mobile-files` 第一版回形针 32px，手机媒体查询还放到 36px。

竖屏底栏会被拉开、换行、挡住输入。用户要的是：纯图标、左右贴紧。

## 已落地的方案（不要改回文字按钮）

### 识图

- 内容：16×16 线框图片图标（矩形 + 太阳 + 山），`aria-label` / `title` 仍是「识图」。
- 尺寸：按钮 **22×22**，图标 14。
- 标记：`data-dsh-vision-btn="1"`。
- 补丁文件：`dsh-vision-tools/lib/client.bundle.js`（第三方包，升级会被盖掉）。
- 现网还覆盖了：`~/.dsh/profiles/web/node_modules/dsh-vision-tools/lib/client.bundle.js`。
- 兜底：`dsh-mobile-files` 会扫描仍含「识图」二字的按钮，改成同一套图标。

### 上传附件

- 内容：细回形针，不再写「上传」文字。
- 尺寸：同样 22×22 / 图标 14。**不要**再写「手机上 36px」。
- 标记：`data-dsh-mobile-files="attach"`。
- 源码：`dsh-mobile-files/client.js`。

### 间距

官方 `.tools { gap: 16px }`，竖屏插件用更高优先级打成 **8px**，还会把右侧模型名设成 `flex: 1`，在手机上盖住最右边的识图图标。

`dsh-mobile-files`（≥ **0.1.4**）必须用**同等或更高**选择器把工具行 gap 打到 **0**，左侧工具簇 `flex: 0 0 auto`，两个图标 22×22 且 `z-index: 5`。单靠 `gap: 2px` 会被竖屏插件盖回去。选择器不要用 `[class$="_tools"]` 当唯一条件（多 class 时匹配失败），用 `[class*="_tools"]`，并用脚本 `setProperty(..., "important")`。

**不要**给右侧 `[class$="_trailing"]` 加 `overflow: hidden`。0.1.3 为了防模型名盖住识图加过，结果模型选择小弹板被裁掉弹不出来。右侧用 `overflow: visible`；图标靠自身 22px + `z-index: 5` 保证能点。

现网已验收：两个图标贴紧，识图能点中。新装若 clone 到旧版，把下面这段补进 `client.js` 注入的 style，并给两个图标的包裹节点 `setProperty("gap","0px","important")`。

```css
[data-phase] [class*="_card"]:has(textarea) [class$="_row"]:has([class$="_trailing"]) > :first-child,
[data-phase] [class*="_card"]:has(textarea) [class*="_tools"] {
  gap: 0 !important;
  flex: 0 0 auto !important;
  min-width: 0 !important;
}
[data-phase] [class*="_card"]:has(textarea) [class$="_trailing"] {
  overflow: visible !important;
}
[data-dsh-mobile-files="attach"],
[data-dsh-vision-btn] {
  display: inline-flex;
  flex: 0 0 22px !important;
  width: 22px !important;
  height: 22px !important;
  margin: 0 !important;
  padding: 0 !important;
  z-index: 5;
  pointer-events: auto;
}
```

## 上传展示规则

不要往对话框里塞绝对路径。

1. 服务端把文件存成 `$DSH_HOME/uploads/<token>`，`token` 只能是 `[\w-]+`（`report.pdf` → `report-pdf`）。
2. 写 `manifest.json`：`{ token, name, path }`。
3. 输入框插入 `请阅读 @token`。
4. 发出去后，用户气泡里的 `@token` 收成蓝色下划线**原文件名**，点击走 `GET /api/dsh-mobile-files?token=`。
5. 电脑拖文档走网关 `/api/dsh-gw-upload`，同一套 manifest / token，避免两套展示。

官方 `@` 高亮要求名字在 lexicon 里，且只能是 `[\w-]+`。所以必须用 token，不能用带点的文件名或中文路径。`dsh-mobile-files` 注册了 `@` source `upload`。

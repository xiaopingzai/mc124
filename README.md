# Minecraft 1.2.4 网页版

打开网页就能玩的 Minecraft Java 1.2.4（浏览器移植版，单机完整可玩）。

- 在线游玩：https://xiaopingzai.github.io/mc124/
- WASM 加速版：https://xiaopingzai.github.io/mc124/wasm/
- 移植作者：**xiaopingzai**
- 基于开源项目 [EaglerPorts/1.2.5](https://github.com/EaglerPorts/1.2.5)（Eaglercraft，TeaVM 网页移植，AGPL-3.0，作者 Colbster937）

## 两种运行方式

| 版本 | 入口 | 说明 |
| --- | --- | --- |
| JS 兼容版 | 根目录 `index.html` | 所有现代浏览器都能用，兼容性最好 |
| WASM 加速版 | `wasm/index.html` | WebAssembly GC 编译的原版代码，帧率更稳、加载更快；需要 Chrome / Edge 137+ 等支持 JSPI + WASM GC 的浏览器 |

- 支持 WASM 的浏览器打开根地址时会**自动跳到 WASM 加速版**；
- 想强制用 JS 版：在网址后加 `?js=1`，例如 `https://xiaopingzai.github.io/mc124/?js=1`；
- 不带 JSPI 的浏览器（如 Firefox、Safari 的部分版本）会留在 JS 版，存档与设置两种版本共用同一份浏览器本地存储。

## 说明

在 Eaglercraft 1.2.5 网页移植工程基础上，把版本身份、原版文本资源与玩法逻辑完整回退到 Minecraft 1.2.4：

- 窗口标题、主菜单版本号（Minecraft 1.2.4）、调试 HUD、版本常量回退为 1.2.4；
- 用 1.2.4 原版客户端内的 `pack.txt`、`title/splashes.txt`、`title/credits.txt` 等 6 个文本资源覆盖；
- 玩法按 1.2.4 原版反编译代码逐项回退：TNT 用打火石左键点燃（右键不再点火）、聊天 119 字符上限、创造模式中键选取方块规则、熔炉 Shift 快速移动、豹猫坐下的 AI 概率与范围、村庄半径、聊天网址识别正则、服务器列表输入框、联机生物移除、移动输入接口等；
- 保留 Eaglercraft 的浏览器适配层（TeaVM/WebGL/输入/声音/存储/离线包）与影响运行稳定性的 1.2.5 崩溃修复（聊天消息、区域文件读取、声音管理、地图生成越界检查等）。

主菜单右下角标注 `1.2.4 web port by xiaopingzai`。

## 手机 / 平板（触屏模式）

- 触屏设备自动启用手机触屏模式：进入时点“启动游戏”，自动尝试全屏并锁定横屏；
- 左下摇杆移动（快速前推两次 = 疾跑）、空白处滑动转视角、右下 **挖 / 放 / 跳 / 蹲 / 包 / 菜单 / 聊** 按钮（创造模式双击【跳】起飞/降落，长按【挖】【放】连续操作）；
- 右上角 **⌨** 输入文字（弹窗内用系统键盘打字，可选“仅输入 / 输入并回车”，玩家名、世界名、聊天都这样输入：先在游戏里点一下输入框）、**↩** 返回（等同 Esc）；
- 手机优化：高 DPR 屏幕按约 1280×720 像素预算限制渲染分辨率（约减少 70% 渲染像素）、新存档默认视距“短”与流畅画质、页面锁定不滚动/不缩放/无长按菜单、自动全屏横屏；
- 桌面浏览器不受影响，不显示任何触屏控件。

## 中文与多语言

- 选项 → 语言… 已开放（原版 1.2.4 在网页移植里默认禁用了语言按钮），支持原版全部 58 种语言，含简体中文、繁體中文；
- 浏览器语言为中文时首次启动自动使用中文（简繁按地区判断），其它语言自动用英文；
- 原版 1.2.4 的中文语言文件缺少网页移植新增菜单与提示的翻译，已补全 64 条；
- 已有 `options.txt` 的老玩家可在 选项 → 语言… 里手动切换，返回上一页后点“完成”保存。

## 部署

本仓库根目录即为静态网站：`index.html` + `classes.js` + `assets.epk` + `lang/`，`wasm/` 子目录为 WASM 加速版（`bootstrap.js` + `assets.epw`），通过 GitHub Pages 发布（https://xiaopingzai.github.io/mc124/）。也可整体拷贝到任意静态托管（Netlify / Vercel / Cloudflare Pages / Nginx）。

注意：必须通过 `http(s)://` 访问，不能直接双击 `index.html`。

## 源码改动

见 [patches/mc124-local-changes.diff](patches/mc124-local-changes.diff)（相对上游 EaglerPorts/1.2.5 的本地修改，含 1.2.4 回退、中文补全与 WASM 子工程启用）。

## 版权

Minecraft 及相关素材版权归 Mojang AB / Microsoft 所有。本项目基于反编译代码与 AGPL-3.0 的 Eaglercraft 制作，仅供个人学习、研究及持有正版 Minecraft 的用户使用，请勿公开传播或商用。

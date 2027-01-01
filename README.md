# Minecraft 1.2.4 网页版

打开网页就能玩的 Minecraft Java 1.2.4（浏览器移植版，单机完整可玩）。

- 在线游玩：https://xiaopingzai.github.io/mc124/
- 移植作者：**xiaopingzai**
- 基于开源项目 [EaglerPorts/1.2.5](https://github.com/EaglerPorts/1.2.5)（Eaglercraft，TeaVM 网页移植，AGPL-3.0，作者 Colbster937）

## 说明

在 Eaglercraft 1.2.5 网页移植工程基础上，把版本身份、原版文本资源与可安全定位的玩法逻辑回退到 Minecraft 1.2.4：

- 窗口标题、主菜单版本号（Minecraft 1.2.4）、调试 HUD、版本常量回退为 1.2.4；
- 用 1.2.4 原版客户端内的 `pack.txt`、`title/splashes.txt`、`title/credits.txt` 等 6 个文本资源覆盖；
- 回退豹猫 AI 优先级、哞菇整叠碗换汤、喂狼消耗食物到 1.2.4 行为；
- 保留 Eaglercraft 的浏览器适配层与少量 1.2.5 崩溃/稳定性修复（1.2.4→1.2.5 为纯缺陷修复，协议与内容均无变化）。

主菜单右下角标注 `1.2.4 web port by xiaopingzai`。

## 中文与多语言

- 选项 → 语言… 已开放（原版 1.2.4 在网页移植里默认禁用了语言按钮），支持原版全部 58 种语言，含简体中文、繁體中文；
- 浏览器语言为中文时首次启动自动使用中文（简繁按地区判断），其它语言自动用英文；
- 原版 1.2.4 的中文语言文件缺少网页移植新增菜单与提示的翻译，已补全 64 条；
- 已有 `options.txt` 的老玩家可在 选项 → 语言… 里手动切换，返回上一页后点“完成”保存。

## 部署

本仓库根目录即为静态网站：`index.html` + `classes.js` + `assets.epk` 等，通过 GitHub Pages 发布（https://xiaopingzai.github.io/mc124/）。也可整体拷贝到任意静态托管（Netlify / Vercel / Cloudflare Pages / Nginx）。

注意：必须通过 `http(s)://` 访问，不能直接双击 `index.html`。

## 源码改动

见 [patches/mc124-local-changes.diff](patches/mc124-local-changes.diff)（相对上游 EaglerPorts/1.2.5 的本地修改）。

## 版权

Minecraft 及相关素材版权归 Mojang AB / Microsoft 所有。本项目基于反编译代码与 AGPL-3.0 的 Eaglercraft 制作，仅供个人学习、研究及持有正版 Minecraft 的用户使用，请勿公开传播或商用。

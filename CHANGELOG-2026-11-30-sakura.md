# 筑梦服官网樱花背景与飘落效果 — 2026-11-30

## 修改内容
- 在页面背景加入透明水彩樱花枝、薄云、散落花瓣与微光，中心留白，采用低对比度以保持文字清晰。
- 将已有椭圆粒子改为花瓣轮廓，缓慢下落并轻柔摆动。桌面最多 36 片、窄屏 18 片，沿用“动态减少”开关和页面隐藏暂停机制。
- 新增 WebP 背景资源，约 330 KB。备份目录被 `.gitignore` 排除，不会作为网站资源公开。

## 文件
- 页面：`index.html`
- 背景：`assets/decorations/dream-sakura-background.webp`
- 本地源图及页面回滚备份：`backups/`（不纳入发布）

## 验证与发布
- HTMLParser、重复 ID、CSS 大括号、内联 JavaScript `node --check` 和 `git diff --check` 均通过。
- 已推送 `main`，提交：`4556561`（`Add gentle sakura background and falling petals`）。
- GitHub Pages 构建与部署运行 #10 成功，耗时约 37 秒。
- Pages 站点：[gongzhushe.cn](https://gongzhushe.cn/)。本地 `file:` 页未通过浏览器接口进行视觉验收；已检查透明合成预览。


## 2026-11-30 — 筑梦喵网站图标与形象使用声明
- 将用户提供的透明筑梦喵图像制作成 512×512 PNG favicon（保留 Alpha 透明通道），网页通过 `assets/brand/zhumeng-miao-favicon.png` 引用。原图保存在本地忽略目录 `backups/01-乖宝宝_transparent-original.png`。
- 页脚新增“筑梦喵形象不可复用”提示，说明转载、改编及跨项目使用需事先书面授权，并链接形象档案仓库。
- 来源与授权说明：[mengmiao-sticker-archive](https://github.com/beizilaoshi/mengmiao-sticker-archive)。
- 验证：HTMLParser 结构解析、页面 ID 唯一性、CSS 花括号、全部内联脚本 `node --check`、图标透明通道与文件存在性、`git diff --check` 通过。
- 发布：提交 `0b80119` 已推送至 `main`；实测 https://gongzhushe.cn/ 已包含页脚声明及 favicon 路径，favicon URL 返回 HTTP 200（427,579 字节）。

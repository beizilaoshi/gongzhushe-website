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

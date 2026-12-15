<h1 align="center"><strong>NG Music</strong></h1>

<p align="center">支持本地音乐、酷狗音乐、网易云音乐与 QQ 音乐的 Android 音乐播放器。</p>

<p align="center">
  包名：<code>com.nangua.music</code> · 版本：<code>1.0.3 (1020040)</code> · Android 13+ · arm64-v8a
</p>

## 下载

- [GitHub Releases](https://github.com/wzhdgithub/NG-Music/releases)
- [Gitee Releases](https://gitee.com/wzhsbwssg/NG-Music/releases)
- 最新正式版 APK：[NG-Music.apk](https://github.com/wzhdgithub/NG-Music/releases/download/v1.0.3/NG-Music.apk)

**NG Music 1.0.3 正式版 APK SHA-256**

```
b48a79bd818b2034d650120e9b1a400b39a699262c19861ca998e2448ce65a07
```

> 本次为正式包名 `com.nangua.music`。由于 applicationId 已迁移，旧版 `btm.m.auraplayer` 不会被覆盖安装，原有账号、设置与本地缓存也不会自动迁移；新旧版本可同时存在。

## 1.0.3 更新摘要

- 正式包名迁移为 `com.nangua.music`，使用正式 Release 签名发布。
- **应用内更新新增 Gitee 源**：默认自动 Gitee 优先、失败回退 GitHub；可在「设置 → 软件更新 → 更新源」切换自动 / Gitee / GitHub。
- 全新 ColorOS 17 风格首次启动引导（OOBE）：内置无衬线字体、GLES2 兼容 matte 渲染、原版唱片与粒子动画。
- 启动链路优化：Splash 与首帧衔接、统一首页入场动画、首页缓存/骨架屏，兼容深色模式与系统动画缩放。
- 酷狗音乐：首页与云端歌单界面统一、VIP 福利领取、双会员徽标、收藏/取消收藏修复、歌单添加与跨平台数据隔离。
- 歌单排序修复：完整保留 11 个排序选项，按真实字段适配并清晰提示不支持的排序，云端歌单排序自动加载完整分页。
- 保留网易云音乐、QQ 音乐、本地音乐、播放队列、歌词、桌面小部件等原有功能。

## 主要功能

- **本地音乐**：MediaStore 扫描、本地歌单、专辑/艺术家分类、标签编辑、文件夹规则、导入与扫描、持久化排序。
- **多平台在线音乐**：酷狗音乐、网易云音乐、QQ 音乐搜索、推荐、歌单、专辑、歌手、排行榜与多账号管理。
- **播放与歌词**：Media3 播放引擎、后台播放与媒体通知、队列、倍速、定时停止、多源歌词、AI 翻译、悬浮歌词与超级岛歌词。
- **外观与体验**：Miuix 界面、Hyper Glass / Liquid Glass 27 / SoftGlass、动态取色、多种播放页与歌词主题、桌面小部件、预测性返回。

## 兼容与权限

- 支持架构：`arm64-v8a`
- 最低系统：Android 13（API 33）
- 音频读取、通知、前台媒体播放、媒体控制与可选悬浮窗权限仅用于对应功能。

## 致谢与许可

- 基于开源项目 [AuraPlayer](https://github.com/ColdP/AuraPlayer) 修改，遵循 AGPL-3.0-or-later。
- 第三方组件与字体许可说明随应用一并提供。

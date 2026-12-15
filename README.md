<h1 align="center"><strong>NG Music</strong></h1>

<p align="center">支持本地音乐、酷狗音乐、网易云音乐与 QQ 音乐的 Android 音乐播放器。</p>

<p align="center">
  包名：<code>com.nangua.music</code> · 版本：<code>1.0.4 (1020041)</code> · Android 13+ · arm64-v8a
</p>

## 下载

- [GitHub Releases](https://github.com/wzhdgithub/NG-Music/releases)
- [Gitee Releases](https://gitee.com/wzhsbwssg/NG-Music/releases)
- 最新正式版 APK：[NG-Music.apk](https://github.com/wzhdgithub/NG-Music/releases/download/v1.0.4/NG-Music.apk)

**NG Music 1.0.4 正式版 APK SHA-256**

```
0d5b96d8de12fa1d55a6c85e8338a69f1868fb0bd227e6eb5eeb765ac384ded9
```

> 本次为正式包名 `com.nangua.music`。由于 applicationId 已迁移，旧版 `btm.m.auraplayer` 不会被覆盖安装，原有账号、设置与本地缓存也不会自动迁移；新旧版本可同时存在。

## 1.0.4 更新摘要

- **播放服务生命周期恢复**：`MediaController` 断开后自动重建连接（有限重试 + 退避，避免无限循环/保活）；连接期间播放、暂停、切歌、进度与队列命令会排队并在连接恢复后执行。
- **真实状态回写 UI**：连接断开时清除虚假播放/缓冲/码率状态；重连后从 `PlaybackService` 重新同步当前歌曲、队列、进度与播放状态，修复“封面正常但进度 0:00、按钮显示暂停却无法控制、码率 0 kb/s”。
- **持久化状态修复**：保存队列时保留酷狗稳定身份参数 `albumId` / `audioId` 与 `quality` / `manual`，不持久化已解析的过期 CDN 地址；兼容修复旧版本丢失参数的已保存队列。
- **播放地址过期重解析**：酷狗、网易云、QQ 音乐在播放源失效/网络错误时清除对应 URL 缓存并按稳定身份重新解析一次，保留队列与进度，不支持的场景明确提示。
- **恢复语义**：暂停状态恢复后保持暂停；服务重建后恢复歌曲、队列、模式与进度并同步真实状态，不自动播放，需用户手动继续。
- **结构化生命周期日志**：记录服务创建/销毁/绑定、播放器初始化/释放/错误、MediaSession 连接与状态、URL 解析/刷新、Activity 恢复同步、命令执行与恢复失败；敏感字段与私有播放地址自动脱敏。
- **应用内更新**：默认自动 Gitee 优先、失败回退 GitHub；可在「设置 → 软件更新 → 更新源」切换自动 / Gitee / GitHub。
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

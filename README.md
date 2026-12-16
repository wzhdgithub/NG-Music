<h1 align="center"><strong>NG Music</strong></h1>

<p align="center">支持本地音乐、酷狗音乐、网易云音乐与 QQ 音乐的 Android 音乐播放器。</p>

<p align="center">
  包名：<code>com.nangua.music</code> · 版本：<code>1.0.6 (1020043)</code> · Android 13+ · arm64-v8a
</p>

## 下载

- [GitHub Releases](https://github.com/wzhdgithub/NG-Music/releases)
- [Gitee Releases](https://gitee.com/wzhsbwssg/NG-Music/releases)
- 最新正式版 APK：[NG-Music.apk](https://github.com/wzhdgithub/NG-Music/releases/download/v1.0.6/NG-Music.apk)

**NG Music 1.0.6 正式版 APK SHA-256**

```
376084487549c50087d2015e55da1387b1b44225f5945932f02248fa950e02a7
```

> 本次为正式包名 `com.nangua.music`。由于 applicationId 已迁移，旧版 `btm.m.auraplayer` 不会被覆盖安装，原有账号、设置与本地缓存也不会自动迁移；新旧版本可同时存在。

## 1.0.6 更新摘要

- **ColorOS 17 锁屏歌词完善**：修复 Media3 对仅 extras 变化的 `lyricInfo` 元数据去重导致异步歌词无法到达平台 `android.media.MediaMetadata` 的问题；基础锁屏媒体卡可实时显示歌词。设置项更名为「ColorOS 锁屏歌词」，说明实际展示样式由系统决定，受系统策略限制的部分设备仅支持媒体卡片歌词，暂不支持完整沉浸式歌词页面。
- **锁屏歌词状态清理**：无歌词、加载失败、关闭功能与切歌时正确替换/清理旧歌词，保留逐行、逐字、翻译与无歌词状态的完整 `lyricInfo` 协议适配能力。
- **修复启动崩溃**：修复 ColorOS 17 冷启动 SplashScreen 退出动画在系统未提供图标 View 时触发的空指针，并处理 Activity 销毁/重建、动画取消与结束回调；保留原有启动过渡动画效果。
- **保留播放稳定性修复**：保留 K1 全量 `Player.Listener` 转发修复以及后台/前台服务、媒体通知、进度与媒体控制稳定性；不新增 MediaSession，不修改系统 RUS 配置、不要求 Root/LSPosed。
- 保留 1.0.5 的启动过渡动画、酷狗账号页与 VIP 福利页 UI 重构等功能。

## 1.0.5 更新摘要

- **启动过渡动画优化**：统一 SplashScreen 与应用表面色，冷启动等待首页就绪后退出，图标轻微缩放淡出；首页内容、底部导航与迷你播放器分阶段淡入位移，避免 Splash 退出后的黑白屏断层与布局跳动。
- **酷狗账号页 UI 重构**：固定顶部导航只保留单一「酷狗账号」标题与返回图标；重做账号主卡片，区分概念版 VIP 与畅听 VIP 标识和有效期；会员、音质权益分栏展示；新增会员福利入口卡片；账号管理按添加、保存账号、切换、删除、退出登录分层，删除与退出均提供确认。
- **酷狗 VIP 福利页 UI 重构**：固定顶部导航与独立滚动内容，修复滚动时标题与卡片重叠；重做会员身份卡片、每日畅听 VIP、升级概念版奖励、听歌奖励、自动领取每日 VIP 与最近领取记录；所有领取状态与按钮均由真实业务状态驱动，不伪造领取结果、进度或记录。
- **布局与适配**：统一 Miuix + 液态玻璃视觉语言，兼容浅色/深色主题、大字体、手势与三键导航及小屏设备；页面底部为迷你播放器、搜索入口和系统导航栏预留安全空间。
- 保留 1.0.4 的播放服务生命周期恢复、播放地址过期重解析、Gitee 更新源、ColorOS 风格 OOBE、酷狗与歌单排序修复等功能。

## 1.0.4 更新摘要

- 修复播放服务生命周期恢复：`MediaController` 断线自动重建，连接期间控制命令排队，重连后同步真实状态。
- 修复酷狗恢复地址丢失 `albumId` / `audioId` 的问题；酷狗/网易云/QQ 播放地址过期后按稳定身份重新解析。
- 新增结构化生命周期日志（敏感信息与私有播放地址脱敏）。
- 应用内更新默认自动 Gitee 优先、失败回退 GitHub；支持自动 / Gitee / GitHub 切换。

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

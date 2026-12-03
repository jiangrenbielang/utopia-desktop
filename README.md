# Utopia Desktop

考研网课学习平台桌面客户端（Electron）：内置课程学习、计时、统计，以及 **百度网盘 / 夸克网盘** 视频直接浏览与播放。

## 下载

前往 [Releases](https://github.com/jiangrenbielang/utopia-desktop/releases) 下载 `Utopia-Setup-x.x.x.exe`（Windows x64 NSIS 安装包）。

## 功能

- 课程学习台：按科目组织网课、自动记录学习时长、倒计时与统计
- 网盘播放：
  - **百度网盘**：OAuth 授权码绑定，access_token 自动续期
  - **夸克网盘**：粘贴 Cookie 绑定，`__puus` 自动续期（含 CDN 412 自动恢复）
  - 目录浏览 → 直接播放 / 生成课程章节（服务端自然序排序）
  - 流式播放支持 Range 分段（可拖动进度条，不用先下载整个文件）
- 直播 / IPTV、TVBox 点播源、豆瓣推荐等

## 使用网盘绑定

打开「网盘」页 → 选择百度或夸克：

- 百度：点「打开授权页」→ 登录并同意 → 复制授权码粘贴（**10 分钟内有效**）
- 夸克：登录 [pan.quark.cn](https://pan.quark.cn) → F12 → Network → 复制含 `__puus` 的完整 Cookie 粘贴

凭证只保存在本机 `%APPDATA%\utopia-desktop\netdisk\`，不上传任何服务器。

## 版本

见 `version` 文件与 Release 说明。

## License

仅供学习交流使用。

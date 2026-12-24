# SkyClock 天气时钟（iPad）

这是一个可安装到 iPad 主屏幕的网页 App（PWA），不是签名后的原生 IPA。

## 功能
- 大号 24 小时数字时钟和日期
- 使用设备定位获取当前天气；拒绝定位时默认显示槟城
- Open-Meteo 当前天气及未来几小时预报
- 晴天、云天、雨天、雷雨和夜间动态背景
- 支持 iPad 横屏/竖屏；可添加到主屏幕

## 在 iPad 上启用
PWA 需要通过 HTTPS 网站打开（不能直接从“文件”App 打开 HTML 文件来获得完整安装体验）。

1. 在 iPad Safari 打开 GitHub 并登录/注册账号。
2. 创建一个公开仓库，例如 `skyclock`。
3. 上传本文件夹中的所有文件（`index.html`、`manifest.webmanifest`、`sw.js`、`icon.svg`）。
4. 在仓库 Settings → Pages → Build and deployment，选择 Deploy from a branch、`main` 和 `/ (root)`，保存。
5. 等待 GitHub Pages 发布，打开显示的 `https://...github.io/skyclock/` 地址。
6. Safari 点“分享”→“添加到主屏幕”→“添加”。
7. 首次打开时允许位置权限。

## 天气数据
天气数据来自 Open-Meteo 公共 API。需要互联网连接；天气数据每 30 分钟自动更新，也可点右上角手动更新。

## 注意
- iPadOS 的主屏幕网页 App 对后台刷新、定位权限和推送有系统限制。
- 第一次安装/更新建议保持联网。
- 若天气无法定位，请检查 Safari 网站的位置权限；也可以在设置中允许定位后重新打开。

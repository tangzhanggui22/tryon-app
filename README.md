# 试衣软件 TryOn（备注）

## 这是什么

虚拟试衣软件原型，2026-12-29 做好。两个版本：

- **空间版**（Muse 里直接试）：5 款衣服上台试穿，可生成 AI 试穿效果图。
- **独立版**（本仓库）：纯 HTML/CSS/JS 单文件，零依赖、离线可用，可打包 PC 安装包和安卓 APK。

仓库：https://github.com/tangzhanggui22/tryon-app （公开）

## 功能清单

- 5 款衣服：红丝绒晚装、青瓷旗袍、白月光连衣裙、炭灰西装、奶油街头套装
- 填身高 / 体重 / 胸围 / 腰围 / 臀围 / 肩宽，自动推荐尺码
- 显示胸 / 腰 / 臀各部位松量（衣服围度 − 身体围度，含基础放量与滑杆调整）
- 松紧、长度、肩宽、下摆四根滑杆，拖动实时贴合预览
- 一键自动贴合
- 上传自己的照片，把衣服拖动对齐试穿（独立版照片只在本机，不上传服务器）
- 试穿记录保存到本机（localStorage），点记录可恢复当时的款式、尺码和微调参数

## PC 版用法

- **免安装**：双击 `index.html` 即可打开使用，不需要联网。
- **安装包**：`npm install && npm run dist:win` 出 Windows .exe（macOS .dmg / Linux AppImage 同理，Electron 打包，配置在 `electron/main.js` + `package.json`）。本机未直接打 .exe（打包环境太重），配置已备好。

## 安卓 / PWA 用法

- **PWA（现在就能用）**：手机浏览器打开部署页面 → 「添加到主屏幕」，之后像 App 一样打开，可离线用（`manifest.webmanifest` + `sw.js` + `icon.svg`）。
- **APK**：`npm install && npx cap add android && npx cap sync android`，再用 Android Studio 或 `cd android && ./gradlew assembleDebug` 打 debug APK；安装时需允许「未知来源」。本机无 Java/Android SDK，未直接打 APK，Capacitor 配置已备好（`capacitor.config.json` + `www/`）。

## 尺码表（cm）

| 尺码 | 胸围 | 腰围 | 臀围 | 肩宽 |
|---|---|---|---|---|
| XS | 78 | 62 | 84 | 36 |
| S | 82 | 66 | 88 | 37 |
| M | 88 | 70 | 92 | 38 |
| L | 94 | 76 | 98 | 40 |
| XL | 100 | 82 | 104 | 42 |
| XXL | 108 | 90 | 112 | 44 |

推荐逻辑：按胸/腰/臀/肩与尺码表的加权距离取最近码。

## 待办两步（需仓库主人点一下，token 权限不够）

1. **开 GitHub Pages**：仓库 Settings → Pages → 选 `main` 分支开启。开启后手机打开 https://tangzhanggui22.github.io/tryon-app/ 就能装 PWA。
2. **挪工作流文件**：把仓库根目录的 `BUILD-workflow.yml` 挪到 `.github/workflows/build.yml`。之后每次推送，GitHub Actions 自动构建 Windows 安装包 + 安卓 APK，产物在仓库 Actions 页下载。

## 已知限制

- AI 试穿效果图只在空间版有；独立版是衣服轮廓叠加预览，不生成 AI 图。空间版 AI 图参考照片发型体型生成，脸不会完全一样。
- 独立版上传的照片只在本机处理，不上传服务器；试穿记录存本机 localStorage，换设备不互通。
- 尺码推荐按上表估算，真实成衣版型因款式面料不同会有出入，仅供参考。

## 文件

- `index.html` 单文件版（全部功能，零依赖）
- `manifest.webmanifest` / `sw.js` / `icon.svg` PWA
- `electron/main.js` + `package.json` PC 桌面版
- `capacitor.config.json` + `www/` 安卓版（Capacitor）
- `BUILD-workflow.yml` 自动构建工作流（待挪到 `.github/workflows/build.yml`，见上）

MIT License.

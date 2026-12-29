# 试衣软件 TryOn

虚拟试衣原型：5 款衣服试穿，填身高/体重/胸围/腰围/臀围/肩宽自动推荐尺码并显示各部位松量，松紧/长度/肩宽/下摆四根滑杆实时贴合预览，一键自动贴合，可上传自己的照片把衣服拖动对齐，试穿记录保存在本机（localStorage），照片不上传服务器。

## 怎么用

- **电脑（免安装）**：双击 `index.html` 即可打开使用，不需要联网。
- **手机（PWA）**：用手机浏览器打开部署好的页面，选「添加到主屏幕」，之后像 App 一样打开，可离线用。
- **PC 安装包**：`npm install && npm run dist:win`（Windows .exe / macOS .dmg / Linux AppImage，Electron 打包）。
- **安卓 APK**：`npm install && npx cap add android && npx cap sync android`，再用 Android Studio 或 `cd android && ./gradlew assembleDebug` 打 debug APK；安装时需允许「未知来源」。

GitHub Actions 工作流 `.github/workflows/build.yml` 会在每次推送时自动构建 Windows 安装包和安卓 APK，产物在仓库的 Actions 页下载。

## 尺码表（cm）

| 尺码 | 胸围 | 腰围 | 臀围 | 肩宽 |
|---|---|---|---|---|
| XS | 78 | 62 | 84 | 36 |
| S | 82 | 66 | 88 | 37 |
| M | 88 | 70 | 92 | 38 |
| L | 94 | 76 | 98 | 40 |
| XL | 100 | 82 | 104 | 42 |
| XXL | 108 | 90 | 112 | 44 |

推荐逻辑：按胸/腰/臀/肩与尺码表的加权距离取最近码；松量 = 衣服围度（含基础放量与滑杆调整）− 身体围度。

## 文件

- `index.html` 单文件版（全部功能，零依赖）
- `manifest.webmanifest` / `sw.js` / `icon.svg` PWA
- `electron/main.js` PC 桌面版入口
- `capacitor.config.json` + `www/` 安卓版（Capacitor）

MIT License.

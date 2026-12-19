# 贡献指南

感谢你愿意为 TuneKuo 出一份力。提 Issue、修 Bug、加功能、改文档都欢迎。

## 报告问题

- 先搜一下 [已有 Issue](https://github.com/nianmenyikuo/TuneKuo/issues)，避免重复。
- 用仓库自带的模板提交：[Bug 报告](https://github.com/nianmenyikuo/TuneKuo/issues/new?template=bug_report.md) / [功能建议](https://github.com/nianmenyikuo/TuneKuo/issues/new?template=feature_request.md)。
- 写清楚：手机型号或电脑系统、TuneKuo 版本（设置页里能看到）、复现步骤、期望结果和实际结果。
- 播放相关的问题请附上音频格式；崩溃请附 `adb logcat` 输出。电脑端日志位置：Windows 在 `%APPDATA%\TuneKuo\logs\tunekuo.log`，Linux 在 `~/.config/TuneKuo/logs/tunekuo.log`。
- 安全漏洞不要公开提 Issue，按 [SECURITY.md](SECURITY.md) 私下报告。

## 开发环境

项目分三端，代码都在这个仓库里：

| 端 | 目录 | 技术栈 |
| --- | --- | --- |
| Android | `app/` | Kotlin、libVLC、Gradle 8.9、JDK 17、SDK 34、minSdk 24 |
| Windows / Linux | `desktop/` | Python 3.10+、python-vlc、Pillow、tkinter |
| CI | `.github/workflows/` | GitHub Actions，打 `v*` tag 时构建三端并上传 Release |

### Android

```bash
# JDK 17 + Android SDK（platforms;android-34、build-tools;34.0.0）
./gradlew assembleDebug
```

也可以用 Android Studio 直接打开项目 Run。APK 输出在 `app/build/outputs/apk/debug/app-debug.apk`。

版本号只有一个来源：仓库根的 `VERSION`，格式 `major.minor.patch`，Gradle 自动换算 versionCode（`major*10000 + minor*100 + patch`），改版本只改这一个文件。

### 电脑端（Windows / Linux 共用 `desktop/`）

```bash
pip install -r desktop/requirements.txt
desktop/linux/run.sh        # Linux 开发态直接运行
```

Windows 上用 `desktop/run.ps1`；打包见 [desktop/README.md](desktop/README.md)（`desktop/build.ps1`、`desktop/scripts/make_installer.py`）。Linux 打包用 `desktop/linux/build.sh` 或 `desktop/linux/make_appimage.sh`，deb 用 `desktop/scripts/make_deb.py`。

### 自检

```bash
# 电脑端：不开窗口，检查解码链路与播放模式
python3 desktop/scripts/smoke_test.py

# 电脑端：真开窗口跑一遍界面（Linux 无桌面时用 xvfb-run -a）
python3 desktop/scripts/ui_test.py
```

## 提交 Pull Request

- 从 `main` 切分支，一个 PR 只做一件事，改动尽量聚焦。
- 提交信息一句话说清楚改了什么就行，加 `feat: …` / `fix: …` / `ci: …` / `docs: …` 前缀，不用写括号解释和长段落。
- 改了界面文字时，记得同步三份翻译：`app/src/main/res/values/strings.xml`、`values-en/strings.xml`、`values-ja/strings.xml`，以及电脑端的 `desktop/app/i18n.py`。
- 提交前自己跑一遍构建或自检（见上），在 PR 里说明验证方式。
- **不要提交**：`local.properties`、`keystore.properties`、`*.jks` / `*.keystore`、`app/build/`、`dist-linux/`、`desktop/vendor/`、`desktop/dist/` 等本地产物和密钥，它们已在 `.gitignore` 里。
- 涉及文件删除、重命名、移动等破坏性操作的功能，先给用户确认，并尽量保留撤销能力。
- 不要为小改动引入大型依赖；新增依赖请在 PR 里说明理由。

## 发布流程（维护者）

1. 更新根目录 `VERSION`。
2. 打 tag 并推送：`git tag vX.Y.Z && git push origin vX.Y.Z`。
3. 三个 workflow 会分别构建 Android APK、Linux deb / AppImage、Windows zip / 安装程序，并把产物上传到对应的 GitHub Release。
4. 安卓正式包需要仓库 Secrets：`TK_KEYSTORE_B64`、`TK_STORE_PASSWORD`、`TK_KEY_PASSWORD`。
5. 版本说明见 `.github/release-notes.md`。

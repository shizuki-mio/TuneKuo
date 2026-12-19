# 安全策略

## 支持的版本

只有最新的发布版本会收到安全修复。

| 版本 | 是否支持 |
| --- | --- |
| 1.1.x | ✅ |
| < 1.1 | ❌ |

## 报告漏洞

发现安全问题时**请不要公开提 Issue**，改用 GitHub 的私密报告渠道：

- 打开仓库的 [Security Advisories](https://github.com/nianmenyikuo/TuneKuo/security/advisories/new) 提交私密报告。

报告里尽量写清楚：

- 受影响的版本和平台（Android / Windows / Linux）；
- 复现步骤或概念验证；
- 可能的影响范围；
- 如果有修复建议，也一并写上。

收到报告后会尽快确认，修复发布后在 Advisory 或 Release 里说明。

## 范围说明

TuneKuo 是纯本地音乐播放器，不需要账号，也不会上传你的音乐文件。以下问题在范围内：

- 本地文件读取 / 删除 / 重命名等操作被越权触发；
- 联网获取歌曲信息（iTunes / LRCLIB / 网易云）过程中，恶意响应导致代码执行或信息泄露；
- 安装包或更新渠道被伪造；
- 签名密钥、CI Secrets 泄露。

以下通常不在范围内：

- 依赖库（libVLC、Pillow、python-vlc 等）自身已公开的漏洞，除非 TuneKuo 的用法放大了影响；
- 需要已取得设备 root / 管理员权限才能触发的本地问题；
- 社会工程学、钓鱼网站。

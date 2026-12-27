# 鸿速穿梭官方下载页

纯静态页面，无后端依赖。部署到 Cloudflare Pages 根目录即可。

## 发布前先准备

GitHub Releases 仓库：`lubanzhang/hongsu-download`

资产文件名必须固定：

- `HongSu-Mac-arm64.dmg`
- `HongSu-Mac-x64.dmg`
- `HongSu-Windows-x64.exe`
- `HongSu-Android.apk`
- `HongSu-Mac-universal.dmg`（可选）

页面通过以下固定地址自动指向最新正式版本：

```text
https://github.com/lubanzhang/hongsu-download/releases/latest/download/<asset>
```

没有上传对应平台资产之前，该平台下载按钮会指向尚未存在的文件；发布时只启用已经验收的平台。

## 部署

```bash
npx wrangler pages deploy download-site --project-name hongsu-download
```

首次使用需要 Cloudflare 登录。也可以把 `download-site` 目录上传到 Cloudflare Pages 控制台，构建设置留空。

## 自定义域名

Cloudflare Pages 绑定自定义域名后，对外只保留一个下载网址和二维码；升级安装包只需替换 GitHub Release 资源，下载网址不变。

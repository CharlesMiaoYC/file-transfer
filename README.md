# 轻聊：GitHub Pages 点对点聊天

这是一个静态网站。GitHub Pages 托管网页，Firebase Realtime Database 负责房间信令；建立连接后，文字、照片、视频和文件通过 WebRTC 数据通道在两台设备间点对点传输，不会存入 Firebase。双方需要同时在线，单文件限制为 10 GB。

接收大于 100 MB 的文件需要支持 File System Access API 的浏览器（例如 Chrome 或 Edge），并由接收方选择保存位置；不支持该 API 的浏览器最多可接收 100 MB。传输按块流式读写并限制在途数据，避免把整个大文件载入内存。10 GB 传输可能需要较长时间，期间双方都需保持页面打开。

## 配置 Firebase

1. 在 [Firebase Console](https://console.firebase.google.com/) 新建项目并添加 Web 应用。
2. 本版本的房间信令不要求用户登录；无需启用 Anonymous 登录。
3. 在 **Realtime Database** 创建数据库。复制其数据库 URL 和 Web 应用配置。
4. 将 Firebase Web 配置填入根目录的 `firebase-config.js`。此配置是浏览器端公开标识，不要填入服务账号密钥。
5. 在 Realtime Database 的 **Rules** 页发布 `database.rules.json` 中的规则。
6. Firebase Authentication 的 **Settings → Authorized domains** 中添加 GitHub Pages 域名（例如 `username.github.io`）。

数据库仅允许已登录用户访问具体房间路径，不开放根目录读取。房间码为 6 位数字，只适合短期配对；不要把它当作身份验证或长期秘密。WebRTC 会加密传输内容，但信令服务和网络仍可看到房间及连接元数据。

## 部署到 GitHub Pages

1. 将本目录内容推送到 GitHub 仓库的 `main` 分支。
2. 仓库 **Settings → Pages → Build and deployment** 选择 **GitHub Actions**。
3. 推送到 `main` 后，工作流会自动部署；完成后可在 Pages 设置中打开网站地址。

GitHub Pages 仅托管网页，不提供信令或 TURN 中继服务。当前使用公共 STUN 服务，并配置 Open Relay 公共 TURN 作为严格 NAT 环境的兜底中继。公共 TURN 不保证长期可用；长期使用或企业网络环境建议部署自有 coturn 服务并替换前端配置。

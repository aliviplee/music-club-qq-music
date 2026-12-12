# music-club-qq-music

MusicClub **QQ音乐**（QQ Music）平台插件的预构建签名包分发仓库。

## 在线导入

在 MusicClub 管理后台打开 **平台插件 → 导入插件 → 在线地址**，任选以下方式之一即可导入：

1. **推荐（一次导入全部平台）**：
   ```text
   https://raw.githubusercontent.com/aliviplee/music-club-plugins/main/index.json
   ```
2. **仅导入本平台（自动识别最新版本）**：
   ```text
   https://raw.githubusercontent.com/aliviplee/music-club-qq-music/main/index.json
   ```
3. **手动指定版本**：前往 [Releases](https://github.com/aliviplee/music-club-qq-music/releases) 复制对应版本的 `.zip` 下载链接粘贴导入。

## 安全说明

- 发布产物均为已签名的 `.zip` 插件包，MusicClub 宿主导入时会自动校验 Ed25519 签名与 SHA-256 摘要。

## 免责声明

- 本仓库仅提供已签名插件包的索引与分发，不包含任何音频内容或用户数据。
- 仅供个人学习、研究与配合 MusicClub 客户端使用，禁止用于任何商业或违规用途。
- 本仓库内容按“原样（AS IS）”提供，不作任何明示或暗示的担保；与任何第三方音乐平台无任何隶属、合作或授权关系。

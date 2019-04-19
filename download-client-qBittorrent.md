# qBittorrent
## 如何禁用『启用跨站请求伪造(CSRF)保护』功能
- 如果是 Windows 版 或 已安装 webui ，直接在配置界面直接修改即可；
- 如果是 Linux 版且未安装 webui，则需要手工修改配置文件：
  - 以 `root` 用户登录到服务器；
  - 找到 `qbittorrent.conf` 文件（如 `~/.config/qBittorrent/qBittorrent.conf` ）并打开；
  - 在 `[Preferences]` 选项中找到 `WebUI\CSRFProtection` 并设置为 `true` ；
  - 如果没有 `WebUI\CSRFProtection` 选项，可自行添加；
  - 修改完成后保存并退出；
  - 重新启动 `qbittorrent` 服务
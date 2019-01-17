# 下载服务器设置

如需要实现一键推送，需要先设置下载服务器，目前支持：

- Transmission
- Synology Download Station
- µTorrent
- Deluge
- qBittorrent `v4.1+`

## 新增下载服务器

- 服务器地址
  - 填写完整的地址，如：`http://192.168.1.1:9091/`
- 登录名
  - 用于身份验证，根据实际情况填写；
  - Deluge 不需要设置；
- 登录密码
  - 对应的密码

## 设置默认下载目录

当一个站点存在多个保存目录时，可以设置一个默认的保存目录，如果站点下不添加任何目录，则以服务器设置的默认目录为准；目前支持：

- Transmission
- Synology Download Station
- µTorrent
- Deluge
- qBittorrent `v4.1+`
## 关于

PT 助手 Plus，是一款浏览器插件（Browser Extensions），一个可以提升 PT 站点使用效率的工具。

适用于各 PT 站，可使下载种子等各项操作变化更简单、快捷。配合下载服务器（如 Transmission、µTorrent 等），可一键下载指定的种子。

该版本是对原来的 [PT 助手](https://github.com/ronggang/PT-Plugin) 进行了重构，去掉了繁琐的配置，以获得更好的使用体验；

> 注意：`1.0.0` 以下的配置不能直接用于该版本，请勿将 `1.0.0` 以下的版本配置进行导入操作。

## 已支持的浏览器
- <a href="https://chrome.google.com/webstore/detail/abkdiiddckphbigmakaojlnmakpllenb" title="已在 Chrome Web Store 市场上发布的版本">![Google Chrome](https://img.shields.io/chrome-web-store/v/abkdiiddckphbigmakaojlnmakpllenb.svg?label=Google%20Chrome) ![](https://img.shields.io/chrome-web-store/users/abkdiiddckphbigmakaojlnmakpllenb?label=Users) ![](https://img.shields.io/chrome-web-store/stars/abkdiiddckphbigmakaojlnmakpllenb?label=)</a>
- <a href="https://addons.mozilla.org/zh-CN/firefox/addon/pt-plugin-plus/" title="已在 Mozilla Add-on 上发布的版本">![Mozilla Firefox](https://img.shields.io/amo/v/pt-plugin-plus.svg?label=Mozilla%20Firefox) ![](https://img.shields.io/amo/users/pt-plugin-plus?label=Users) ![](https://img.shields.io/amo/stars/pt-plugin-plus?label=)</a>
- [Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/ekhingnlcjebipkdcgkkheigmljefepn)
- 及其他基于 `Chromium` 内核的浏览器

## 功能

- 一键发送指定的种子到下载服务器，目前已支持：
  - Transmission
  - Synology Download Station
  - µTorrent
  - Deluge
  - qBittorrent `v4.1+`
  - ruTorrent
  - Flood
- 比 RSS 更灵活的下载方式：
  - 针对不同的站点发送到不同的下载服务器；
  - 针对不同的站点、下载服务器设置不同的保存路径；
- 批量下载当前页所有种子；
- 批量复制当前页面所有种子的下载链接（`部分站点需要设置 passkey`）；
- 显示默认下载服务器当前可用空间，目前已支持：
  - Transmission
- 多站聚合搜索相同关键字的种子；
  - 查看 [已支持的站点列表](supported-sites)
- 根据当前站点显示专属功能，如：
  - 封面模式浏览种子页面；
- 保存下载历史记录（默认关闭）；
- `豆瓣` 电影页面、[Top250](https://movie.douban.com/top250)、[选电影](https://movie.douban.com/explore) 一键搜索 PT 种子支持；
- `IMDb` 电影页面、[Top250](https://www.imdb.com/chart/top?ref_=nv_mv_250) 一键搜索 PT 种子支持；
- 多语言支持；（[如何参与翻译？](https://github.com/ronggang/PT-Plugin-Plus/blob/master/resource/i18n/README.md)）
- 多站辅种支持；
- 跨站收藏支持；

## 安装与更新

- [从 Chrome 应用商店安装与更新](install-from-chrome-webstore)
- [从 Firefox Add-ons 安装与更新](install-from-amo)
- [从 Microsoft Edge Addons 安装与更新](install-from-microsoft-edge-addons)
- [从 crx 安装与更新](install-from-crx)
- [从 zip 安装与更新](install-from-zip)
- [在手机上安装](install-on-mobile-phone)

## 使用之前

- [常规设置](config-base)
- [站点设置](config-site)
- [下载服务器设置](config-download-client)
- [站点页面功能说明](how-to-use-on-site-pages)
  - 如助手工具栏、右键搜索等

## 开始使用

- [如何一键推送](how-to-send-torrent)
- [如何搜索](how-to-search)

## 进阶功能

- [配置下载目录](config-download-path)
- [搜索入口定义](search-entry-definition)
- [搜索方案定义](search-solution-definition)
- [自定义插件](config-custom-plugin)
- [备份服务器](config-backup-server) (`v1.2.0+`)
- [我的收藏](my-collection) (`v1.3.0+`)
- [辅种任务](keep-upload-task) (`v1.4.0+`)
- [搜索结果快照](search-result-snapshot) (`v1.4.0+`)
- [配合 Reseed 使用](used-with-reseed) (`v1.4.0+`)

## 常见问题
- [常见问题](frequently-asked-questions)
- [如何查看插件的操作过程](how-to-open-background-page)

## 对于开发人员
- [开发指引](developer)

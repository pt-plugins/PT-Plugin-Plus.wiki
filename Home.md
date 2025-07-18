## 关于

PT 助手 Plus，是一款浏览器插件（Browser Extensions），一个可以提升 PT 站点使用效率的工具。

适用于各 PT 站，可使下载种子等各项操作变化更简单、快捷。配合下载服务器（如 Transmission、µTorrent 等），可一键下载指定的种子。

该版本是对原来的 [PT 助手](https://github.com/ronggang/PT-Plugin) 进行了重构，去掉了繁琐的配置，以获得更好的使用体验；

## 工作原理图

![PT助手工作原理图](images/schematic.png)
> 如无法显示图片，可前往 https://www.processon.com/view/link/5ea0360b5653bb6efc642b46 进行查看。

## 已支持的浏览器
本扩展基于 `Manifest V2` 规范编写。由于谷歌政策，从**2025年6月**起，`Chromium 127` 起的版本将不能再使用 `Manifest V2` 规范的插件。  
部分国产浏览器（例如QQ浏览器、360极速浏览器等）因内核版本较低可能不受影响。
### 如何查看我使用的浏览器内核版本？
  - 方法一：查看[这个网页](https://www.index0.cn/core/)
  - 方法二：通过浏览器地址栏直接查看  
    在浏览器地址栏输入：
    ```shell
     chrome://version/
    ```
    其中 `137.0.7151.120 (正式版本) （64 位）` → Chromium 内核版本  
    部分浏览器因魔改程度不同可能无法使用此方法
  - 方法三：通过 `navigator.userAgent` 查看（开发者工具）  
    1. 按 `F12`（或 `Ctrl+Shift+I`）打开 开发者工具。
    2. 切换到 Console（控制台） 选项卡。
    3. 输入以下命令并回车：
        ```javascript
        navigator.userAgent
        ```
    4. 输出结果会包含浏览器内核信息，例如：
       ```
       Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36 Edg/126.0.0.0
       ```
       其中 `Chrome/126.0.0.0` → Chromium 内核版本  

### 我已经无法使用了，应该怎么办？
  - 更换为基于 `Manifest V3` 规范编写的 [PT-Depiler](https://github.com/pt-plugins/PT-depiler)(**推荐**)
  - 开启浏览器内置选项  
       先开启
       ```
       chrome://flags/#temporary-unexpire-flags-m137                     [Enabled]
       ```
       再设置
       ```
       chrome://flags/#extension-manifest-v2-deprecation-warning         [Disabled]
       chrome://flags/#extension-manifest-v2-deprecation-disabled        [Disabled]
       chrome://flags/#extension-manifest-v2-deprecation-unsupported     [Disabled]
       chrome://flags/#allow-legacy-mv2-extensions                       [Enabled]
       ```
       最后重启chrome
  - 通过 [从 zip 安装与更新](install-from-zip) 继续使用(**不推荐**，本插件后续无更新)
  - 降低浏览器版本 **(极不推荐)**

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

- [从 crx 安装与更新](install-from-crx)
- [从 zip 安装与更新](install-from-zip)
- [在手机上安装](install-on-mobile-phone)(不做支持)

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

## 一些教程

- [站点](tutorial#Site)
- [功能](tutorial#Features)

## 对于开发人员

- [开发指引](developer)

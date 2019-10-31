# 备份服务器
> 备份服务器是指用于备份助手配置文件及用户数据的服务器，从 `v1.2.0` 开始支持；

## 何时使用？
- 当在多台电脑使用助手，需要同步配置时；
- 当站点很多，无法备份至 `Google` 时；

## 添加备份服务器
- 在 `参数备份与恢复` 点击 `添加备份服务器`，选择服务器类型，当前支持：
  - [OWSS](https://github.com/ronggang/OWSS) ；
  - [WebDAV](https://en.wikipedia.org/wiki/WebDAV) ；

- 按界面提示填写；
- 填写完成后点击 `测试` 验证是否可正常连接到服务器；

## `OWSS` 服务器填写说明
- `服务名称`：好记的名称；
- `服务器地址`：有效的服务器地址，如：
  - `http://192.168.1.1:8088/storage`

- `授权码`：
  - 授权码是用于上传和访问资源用；
  - 根据说明部署 [OWSS](https://github.com/ronggang/OWSS) 服务器；
  - 部署完成后，第一次运行服务将会生成一个授权码，可直接复制使用；
  - 如服务器部署为 `Public` 或已设置 `白名单` ，也可访问 `http(s)://ip_or_host:port/storage/create` 申请一个授权码；如：
    ```
    http://192.168.1.1:8088/storage/create
    ```
  - 正常情况会返回类似如下信息：
    ```
    {"data":"4c86c8075eb25858a4b7467xxxxxxxxx"}
    ```
  - 后面那一串长长的字符就是授权码，将这个授权码配置到助手里即可使用。

- 服务器更多配置内容（如限制文件数量、自动清理等）请参考 [OWSS](https://github.com/ronggang/OWSS) 部署说明。

## `WebDAV` 服务器填写说明
- `服务名称`：好记的名称；
- `服务器地址`：有效的服务器地址，如：
  - `http://192.168.1.1:8088/home`

- `登录名`：
  - 由 `WebDAV` 服务器分配的用户名；
  - 为安全起见，请为 `WebDAV` 单独新建用户，尽量不要和管理员使用同一个用户；

- `登录密码`：对应的密码
- `启用 Digest 认证`：
  - 如果你的服务器支持 `Digest 认证` 请启用它；[这是什么？](https://en.wikipedia.org/wiki/Digest_access_authentication)

### 已测试过的 `WebDAV` 服务器
- 群晖
- QNAP
- 坚果云
- [Yandex.ru](https://disk.yandex.ru/)
- [jsDAV](https://github.com/mikedeboer/jsDAV)
- [webdav-server](https://github.com/OpenMarshal/npm-WebDAV-Server)

### 其他说明
- 群晖：
  - 在套件中心中安装并启用 `WebDAV Server`；
    - `5.x` 版本请在 `控制面板 -> 文件服务 -> WebDAV` 中启用；
  - 添加一个用户，并赋于 `WebDAV Server` 的使用权限；
  - 如果使用 `https` 地址，请确保证书有效，否则无法正常链接服务器；
  - 如果没有为当前用户指定特别的目录，请在服务器地址后面加入 `/home` 路径（如：`http://192.168.1.1:5005/home`），即用户家目录，这个目录默认是有写入权限；当备份时将会把文件上传到该目录下；
  - 如果 `home` 目录中有其他文件，为了不和其他文件混淆，可新建子目录，专门用于备份，如：`PT-Plugin-Plus` ，再将服务器地址改为： `http://192.168.1.1:5005/home/PT-Plugin-Plus` 即可；

- `ownCloud` 和 `Nextcloud`
  - 因本身系统限制，浏览器端不能很好的支持这两种服务器；
  - 如需使用，请开启和 `CORS` 相关的参数，方法请自行搜索；
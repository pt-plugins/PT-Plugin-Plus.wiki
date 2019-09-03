# 备份服务器
> 备份服务器是指用于备份助手配置文件及用户数据的服务器，从 `v1.2.0` 开始支持；

## 添加备份服务器
- 在 `参数备份与恢复` 点击 `添加备份服务器`，选择服务器类型，当前支持：
  - [OWSS](https://github.com/ronggang/OWSS) ；
- 按提示添加即可；

## 关于 OWSS 授权码
- 授权码是用于上传和访问资源用；
- 根据说明部署完 [OWSS](https://github.com/ronggang/OWSS) 服务器后，访问 `http(s)://ip_or_host:port/storage/create` 申请一个授权码；如：
  ```
  http://192.168.1.1:8088/storage/create
  ```
- 正常情况会返回类似如下信息：
  ```
  {"data":"4c86c8075eb25858a4b7467xxxxxxxxx"}
  ```
- 后面那一串长长的字符就是授权码，将这个授权码配置到助手里即可使用。
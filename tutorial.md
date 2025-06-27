# Site
## M-Team
[图片教程](https://github.com/pt-plugins/PT-Plugin-Plus/blob/json/docs/images/%E9%A6%92%E5%A4%B4%E6%96%B0%E6%9E%B6%E6%9E%84%E6%B7%BB%E5%8A%A0%E8%87%B3PTPP.png?raw=true)

## 无法刷新个人数据
由于站点开启了CF 5s盾（也就是访问站点时看到的 `check your browser before accessing abcdef.com` ）导致PTPP刷新/访问时受阻。该问题由站点设置导致，无关PTPP任何设置。
- 解决方法：
手动访问一次站点，待5s盾通过后返回PTPP进行刷新/搜索。但因站点5s盾再次出现的间隔时间不同，可能需要每次使用前手动访问一次。

## 站点网址发生变动或访问站点时PTPP工具栏消失
因网址变动 或 您使用的站点地址与PT助手收录地址不符时会导致PT助手无法读取到站点数据且访问站点时工具栏消失 详见[站点定义字段说明](https://github.com/ronggang/PT-Plugin-Plus/wiki/config-site)
- 解决方法：
将你正在使用的域名添加至 `站点设置 - 站点CDN列表`
![image](https://github.com/user-attachments/assets/6b06d40b-4c4f-4ab8-a11c-96246f3e46fe)  
假设浏览器显示地址为 `https://ptpp.chrome-extension.com/index.php`，那么只需要填入 `https://ptpp.chrome-extension.com`


# Features
## 添加媒体库
近期更新PTPP与Emby联动功能，可在搜索IMDB编号（如tt0111161）时显示该资源在媒体库内的状况  
- 设置方法：  
版本更新至≥2791的版本，可以在左侧边栏看到 媒体服务器 设置项，添加Emby服务器名称、地址及API密钥并保存  
- PS：Emby API密钥生成方法  
使用管理员账户登录Emby控制台 - 左侧边栏高级 - API密钥 - 新API密钥   
复制密钥困难可以使用F12抓取  

## 发送任务至qBittorrent时增加分类
基于qBittorrent的autoTMM及标签分类功能，可在发送任务时附带分类及标签信息
 - 设置方法：
   下载服务器 - 新增qB下载器或编辑已有qB下载器 - 发送种子时自动添加QB分类
 - 示例： no_exist,/tyq
即：   分类名,分类名在qB下载器中对应的目录
多目录请换行，每行一个
设置完毕保存后即可在发送任务时看到
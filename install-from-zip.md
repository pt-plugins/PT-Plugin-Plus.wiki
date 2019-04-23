# 从压缩包加载

## 写在安装之前
1. 使用该方式时，浏览器每次启动时会提示“请停用以开发者模式运行的扩展程序”（如下图），需要关闭提示方可正常使用；
   
    ![](images/chrome_2019-04-23_13-20-51.png)

2. 如果可以你自由上网并且没有特别的新功能需求，可考虑使用市场版的方式安装；

## 如何安装
1. 下载压缩包

   - 打开 https://github.com/ronggang/PT-Plugin-Plus/releases 
   - 下载对应的版本的压缩包文件，如 `PT-Plugin-Plus.v1.0.5.zip`（一般为Assert栏中第一个文件，**除非你知道你在做什么，不然请不要下载 `Source Code(zip)` 或 `Source Code(tar.gz)` 栏内容**） ；
   - 解压至指定目录，如 `D:\PT-Plugin-Plus` ；

2. 使用源码加载扩展
   - 在 `Chrome` 地址栏中输入：`chrome://extensions/` 回车，进入扩展程序；
   - 勾选 `开发者模式`；
   - 点击 `加载已解压的扩展程序...`；
   - 选择之前的源码目录（如 `D:\PT-Plugin-Plus` ）；
   - 开始使用；

## 如何更新
1. 下载最新的压缩包，解压至原来的目录，如 `D:\PT-Plugin-Plus` ；
2. 在 `Chrome` 地址栏中输入：`chrome://extensions/` 回车，进入扩展程序；
3. 找到 `PT 助手 Plus` 插件，点击刷新图标即可更新到最新版本；
   ![](images/chrome_2019-01-11_10-40-48.png)
# 从 `crx` 安装与更新

## 写在安装之前
- 仅部分浏览器支持该格式安装；
- `Google Chrome 73` 版本之后不再支持该格式安装；

## 如何安装
1. 下载 `crx` 包

   - 打开 https://github.com/ronggang/PT-Plugin-Plus/releases 
   - 下载对应的版本的 `crx` 包文件，如 `PT-Plugin-Plus.v1.4.4.crx` ；

2. 安装 `crx` 包
   - 在浏览器里打开 `扩展程序` 或在地址栏中输入：`chrome://extensions/` 回车，进入扩展程序；
   - 将 `crx` 包拖放到浏览器；
   - 如果浏览器支持 `crx` 包，则会自动安装；如果不支持则会报错；
   - 安装完成后，即可使用。

## 如何更新
- 该方式一般情况为自动更新，只要网络环境可以正常访问 `https://raw.githubusercontent.com/ronggang/PT-Plugin-Plus/master/update/index.xml` 页面，即可在新版本发布后自动更新；
- 如果网络不通畅，也可下载最新的 `crx` 包，重新 `安装` 一遍即可；
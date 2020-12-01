# 从 Actions 自动构建下载使用最新构造

从 v1.5.0 版本起，我们使用 GitHub Action 服务提供基于dev分支的自动构造，方便以下情况的需要：

- 无本地构建环境的用户，但又想紧跟最新版本，来体现尚未正式发布的功能更新/修复
- 提供Pull requests的开发者，提供自动化构造方便验证

以上情况分别对应以下两种 Action 运行记录

![image.png](https://i.loli.net/2020/12/01/PKqHbo17VpCYcW9.png)

其中标签为 `dev` 的构造中同时含有名为 `dev_build_zip` 和 `dev_build_crx` 的构造文件 ( Artifacts )， 而其他标签下的Pull requests构造则仅含 `dev_build_zip` 的构造文件。

![image.png](https://i.loli.net/2020/12/01/EiNefm4LPb6XZqd.png)

构造文件（Artifacts） 均以zip打包的形式提供， 下载后（需要使用Github账号登陆后才可以下载）可分别按照已有教程进行安装或更新，此处不再累述。

 - [从 crx 安装与更新](https://github.com/ronggang/PT-Plugin-Plus/wiki/install-from-crx)
 - [从 zip 安装与更新](https://github.com/ronggang/PT-Plugin-Plus/wiki/install-from-zip)
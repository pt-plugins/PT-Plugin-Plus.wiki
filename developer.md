# 对于开发人员

本项目由主要由 `TypeScript` 语言编写，可在本地进行编译测试；

## 相关依赖

- 在测试之前，请确认已安装：
  - nodejs
  - yarn
- 推荐使用 [VSCode](https://code.visualstudio.com/Download) 进行开发

## 相关命令说明：

- `yarn install`
  - 项目初始化，在本地调试之前，需要进行包的安装；

* `yarn build`
  - 生成可发布的项目到 dist 目录，该目录可用于 Chrome 扩展；

- `yarn serve`
  - 运行页面调试，仅用于调试用户界面，其他功能无法使用；

* `yarn dev`
  - 生成测试文件到 dist 目录，该目录可用于 Chrome 扩展

- `yarn dev-s`
  - 运行后台测试，测试时需要运行后台支持

- `yarn res`
  - 编译并生成资源配置文件，首次运行 `yarn build` 或 `yarn dev` 之前需要执行该命令

## 分支说明：

项目当前存在两个分支：
- `master`: 主分支，用于发布正式代码
- `dev`: 开发分支，开发请在该分支下进行
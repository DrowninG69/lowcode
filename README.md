# lowcode

## 项目介绍
本项目为一款低代码平台（lowcode），旨在帮助开发者和业务人员快速搭建业务系统，提升开发效率，降低开发成本。

## 技术栈
- 前端：React（或 Vue）
- 后端：Node.js（或 Spring Boot）
- 数据库：MySQL（或 MongoDB）

## 部署环境
- 支持 Docker 一键部署
- 推荐部署在 Linux 云服务器（如阿里云、腾讯云）
- 前端支持 Vercel、GitHub Pages 等静态托管

## 安装与部署（示例）
### 1. 克隆项目
```bash
git clone https://github.com/DrowninG69/lowcode.git
cd lowcode
```

### 2. 启动前端
```bash
cd frontend
npm install
npm run build
npm run start
```
（或使用 `yarn`）

### 3. 启动后端
```bash
cd backend
npm install
npm run start
```
（或使用 Java/Spring Boot 的 Maven/Gradle）

### 4. Docker 部署
```bash
docker-compose up -d
```

## 配置说明
请参考 `config` 目录下的配置文件，按需修改数据库、端口等环境变量。

## 功能规划
- 拖拽式页面编辑
- 组件库扩展
- 数据绑定
- 用户权限管理
- 在线预览与发布

## 贡献
欢迎提交 Issue 或 PR，完善项目功能和文档。

## License
MIT

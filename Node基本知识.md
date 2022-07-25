####  nodejs 换源
##### get命令查看registry
*npm config get registry*

##### nodejs原版registry为
*http://registry.npmjs.org*

##### 用set换为阿里镜像：
*npm config set registry http://registry.npm.taobao.org*

#####  自动重启node服务工具
nodemon -i nodemon
f
// 只安装在开发环境
nodemon -i nodemon -D
```package.json配置
scripts": {
    "dev": "nodemon ./src/main.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```
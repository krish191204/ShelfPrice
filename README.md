# Shelf Price 服装店系统（MongoDB 版）使用说明

## 第 1 步：安装 Node.js
到 https://nodejs.org 下载并安装（选 LTS 版本）。

## 第 2 步：拿到 MongoDB 连接字符串
1. 登录 https://www.mongodb.com/atlas ，创建一个免费集群。
2. 点 Database → Connect → Drivers，复制那一串以 `mongodb+srv://` 开头的字符串。
3. 把字符串里的 `<password>` 换成你自己的数据库密码。
4. 在 Atlas 的 Network Access 里添加你的 IP（测试时可选“允许所有 IP”）。

## 第 3 步：把字符串放进 config.js（唯一要改的地方）
用记事本打开本文件夹里的 `config.js`，找到这一行：

    MONGODB_URI: "",

把连接字符串粘贴在两个引号中间，例如：

    MONGODB_URI: "mongodb+srv://shop:abc12345@cluster0.xxxxx.mongodb.net/",

保存文件。

## 第 4 步：运行
在本文件夹打开终端（命令行），依次输入：

    npm install
    npm start

然后在浏览器打开 http://localhost:3000

## 数据保存在哪里
数据库 shelfprice 里会自动建立：shops（账号和设置）、products（商品）、sales（销售记录）、sessions（登录状态）。
重新上传 CSV 会替换这个店铺原来的商品和销售数据。

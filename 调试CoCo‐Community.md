>[!caution]
>此Wiki自从CoCo-Community转为Vue技术栈后已过时。后续将出新Wiki。

# 使用HTTPS调试CoCo-Community
## 1.准备步骤
在调试之前，请确保您已经克隆仓库，使用官方连接或您的复刻连接
### 1.方法1使用官方地址克隆
#### 克隆方法1-HTTPS 克隆
```bash
git clone https://github.com/zitzhen/CoCo-Community.git
```
#### 克隆方法1-HTTPS 克隆
```bash
git clone git@github.com:zitzhen/CoCo-Community.git
```
### 2.使用您自己的复刻仓库后克隆
#### 1.方法1-使用HTTPS克隆
```bash
https://github.com/[username]/CoCo-Community.git
```
#### 2.方法2-使用SSH克隆
```bash
git@github.com:[username]/CoCo-Community.git
```
* 请将[username]替换为您复刻到用户的用户名
* 如果您有对本仓库做贡献的需求，建议您直接使用自己的复刻仓库克隆
## 2.调试
1. 打开您克隆后面的本地目录，类似下图这样
```
CoCo-Community
├── .gitignore
├── .gitlab-ci.yml
├── 404.html
├── ads.txt
├── baldu_verify_codeva-Nc3ckBEoEO.html
├── BingSiteAuth.xml
├── favicon.png
├── google46eebdeb664d17df.html
├── index.html
├── LICENSE
├── README.md
├── robots.txt
├── SECURITY.md
└── sitemap.xml
```
### 调试方法
#### 调试方法1-使用Vscode调试与运行
在此之前，请您在vscode的扩展仓库中安装`Live Server`插件
1. 打开`index.html`文件
2. 鼠标在代码区右键点击`Open with Live Server`
3. vscode应该会自动打开浏览器，并呈现出`index.html`渲染后的页面
#### 调试方法2. 使用Python
在此之前，请确保您已安装Python
1. 在项目主目录运行以下命令
```Python
python -m http.server
```
屏幕上应该会出现一个地址，如`localhost:8080`
在浏览器打开这个地址，您可以看到`index.html`渲染后的效果

---

## 附加内容
如果您需要在调试页面使用HTTPS，请按照以下步骤操作  
在此之前，请确保您已使用`OpenSSL`生成一个有关于`localhost` `127.0.0.1` `::1`的自签证书，并安装到操作系统当中。
### 方法 1：使用 live-server-https 替代（推荐）
由于官方 `Live Server` 不支持 HTTPS，可以使用社区修改版 `live-server-https`

#### 步骤 1：安装 `live-server-https`
在终端运行：
```bash
npm install -g live-server-https
```
* 在此之前，请确保您已安装`Node.js`
#### 步骤2. 启动 HTTPS 服务器
在项目目录下运行：
```bash
live-server-https --cert=localhost.crt --key=localhost.key --port=5500
```
--cert：指定证书路径（如 localhost.crt）。

--key：指定私钥路径（如 localhost.key）。

--port：端口（默认 5500，和原生 Live Server 一致）。

示范命令：
```bash
live-server-https --cert="F:\TLS-SSL\本地\localhost.crt" --key="F:\TLS-SSL\本地\localhost.key" --port=5500
```
* 如果路径中包含中文，请使用英文双引号`""`进行包裹。
* 如果失败，请尝试将以下路径添加到环境变量
```
C:\Users\你的用户名\AppData\Roaming\npm
```
如果环境变量后，还是提示找不到路径，请使用以下命令
```bash
npx http-server -S -C localhost.crt -K localhost.key -p 5500
```
示范命令：
```bash
npx http-server -S -C "F:\TLS-SSL\本地\localhost.crt" -K "F:\TLS-SSL\本地\localhost.key" -p 5500
```
---
* 本文中大多数命令采用为Windows的终端命令，且使用windows powershell 在其他平台或Windows cmd中可能出现不生效及错误  
感谢您阅读此Wiki  
作者：刘小圳
在Vscode中，你可以选择以下方式调试CoCo-Community
## 1. 运行开发服务器
最简单的是使用：
```bash
npm run dev
```
通常他是这么返回的
```bash
> coco-community@1.0.0 dev
> vite

The CJS build of Vite's Node API is deprecated. See https://vite.dev/guide/troubleshooting.html#vite-cjs-node-api-deprecated for more details.

  VITE v5.4.20  ready in 608 ms

  ➜  Local:   https://localhost:5173/
  ➜  press h + enter to show help
```
我们打开浏览器访问`https://localhost:5173/`
你就可以看到他渲染的页面开始调试。
## 2.先难后方便的方法
在vscode中，你可以配置`.vscode/launch.json`配置调试文件，这里推荐几个配置文件。
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch npm run dev",
            "type": "node",
            "request": "launch",
            "program": "your_npm_url",
            "args": ["run", "dev"],
            "console": "integratedTerminal",
            "internalConsoleOptions": "neverOpen",
            "serverReadyAction": {
                "pattern": "Local:(https?://[\\w\\d\\.]+:(\\d+))",
                "uriFormat": "https://localhost:%s",
                "action": "openExternally"
            },
            "env": {
                "NVM_DIR": "your_NVM_DIR_url",
                "PATH": "your_nodejs_url"
            }
        }
    ]
}
```
完整的文件应该长这样（示例）
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch npm run dev",
            "type": "node",
            "request": "launch",
            "program": "/home/oliver/.nvm/versions/node/v22.19.0/bin/npm",
            "args": ["run", "dev"],
            "console": "integratedTerminal",
            "internalConsoleOptions": "neverOpen",
            "serverReadyAction": {
                "pattern": "Local:(https?://[\\w\\d\\.]+:(\\d+))",
                "uriFormat": "https://localhost:%s",
                "action": "openExternally"
            },
            "env": {
                "NVM_DIR": "/home/oliver/.nvm",
                "PATH": "/home/oliver/.nvm/versions/node/v22.19.0/bin:${env:PATH}"
            }
        }
    ]
}
```
之后，当您在vscode中按下F5/启动调试时，vscode将帮您启动开放服务器。
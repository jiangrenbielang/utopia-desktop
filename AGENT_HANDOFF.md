# Utopia 客户端：给 AI Agent 的完整交接提示词

> 把下面整段内容（从「你在接手」到文末）复制粘贴给另一台电脑上的 Agent。

---

## 你在接手什么

你在协助维护 / 部署一个叫 **Utopia** 的 Windows 桌面应用（考研网课学习平台）。

- 技术栈：**Electron 45.0.0**（打包后的成品，非源码工程）
- 应用层版本号：`2.21.0`（见 `resources/api/app-version.json`）
- 安装包版本号：`2.21.1`（见 GitHub Releases）
- 架构：`Utopia.exe`（Electron 主进程）+ `resources/web/`（Next.js 静态导出的前端）+ `resources/api/`（纯 Node 服务核）
- 运行时：主进程内建一个 HTTP 服务，监听 **`127.0.0.1:3210`**，`/api/*` 走服务核，其余走静态文件
- 数据层没有独立的 Next.js 进程，全部由 Electron 主进程承载

**关键路径结构**：

```
<安装目录>/
├─ Utopia.exe                    238 MB，Electron 主程序
├─ Uninstall Utopia.exe          NSIS 卸载器
├─ resources/
│  ├─ app.asar                   主进程代码（main.js / preload.js / settings.html / web-server.js / icon.ico）
│  ├─ web/                       前端静态产物（HTML + _next/static/...）
│  └─ api/                       服务核
│     ├─ server/index.js         纯 Node HTTP 宿主
│     ├─ server/router.js        路由表（唯一入口）
│     ├─ server/handlers/*.js    各接口处理器
│     └─ lib/*.js                业务库（含 quark-netdisk.js / baidu-netdisk.js）
└─ locales/, *.dll, *.pak, *.bin  Chromium 运行时
```

---

## 安装 / 部署

从 GitHub 下载安装包：

```
https://github.com/jiangrenbielang/utopia-desktop/releases/download/v2.21.1/Utopia-Setup-2.21.1.exe
```

- 大小：`124,379,055` bytes（118.6 MB）
- SHA256：`B91492E5397ABF525322B4E47CE94C8C0AC2B4E7BBF8B6E9A0EFCD0C7EFA946D`
- 类型：NSIS，非静默安装，可自选目录，创建桌面 / 开始菜单快捷方式

**部署后验证**（必须做，别只看安装器返回码）：

```powershell
# 1. 安装
Start-Process "Utopia-Setup-2.21.1.exe" -ArgumentList "/S","/D=C:\Program Files\Utopia" -Wait

# 2. 启动并等服务就绪（约 5-15 秒）
Start-Process "C:\Program Files\Utopia\Utopia.exe"
for ($i=0; $i -lt 50; $i++) {
  Start-Sleep -Milliseconds 800
  try { if ((Invoke-WebRequest "http://127.0.0.1:3210/api/status" -UseBasicParsing -TimeoutSec 2).StatusCode -eq 200) { break } } catch {}
}

# 3. 关键接口
Invoke-WebRequest "http://127.0.0.1:3210/api/status" -UseBasicParsing          # {"version":"2.21.0"}
Invoke-WebRequest "http://127.0.0.1:3210/api/netdisk/status?provider=baidu" -UseBasicParsing
Invoke-WebRequest "http://127.0.0.1:3210/api/netdisk/status?provider=quark" -UseBasicParsing

# 4. 页面（应全部 200）
'/','/netdisk','/settings','/courses','/timer','/stats','/logs','/tasks','/watch','/about','/resources','/browse','/courses/detail'
```

**迁移已有绑定**（可选）：把旧机器的这两个文件拷到新机器的同名位置：

```
%APPDATA%\utopia-desktop\netdisk\baidu.json
%APPDATA%\utopia-desktop\netdisk\quark.json
```

⚠️ 这两个文件里是**明文凭证**（百度 refresh_token / 夸克 Cookie），传输时注意安全。夸克 Cookie 约 14 天过期，过期需重新复制。

---

## 应用现有的网盘能力（这是最近开发的重点）

支持两个网盘，**认证方式完全不同**，都在「网盘」页操作：

### 百度网盘（OAuth）

- 流程：点「打开授权页」→ 登录百度 → 同意授权 → 复制的**授权码**粘贴回来
- 授权码 **10 分钟有效、只能用一次**
- access_token 30 天，客户端自动用 refresh_token 续期（每次续期旧 refresh_token 作废，客户端会回写新值）
- 代码：`resources/api/lib/baidu-netdisk.js`

### 夸克网盘（Cookie）

- 夸克**没有公开 OAuth**，只能粘 Cookie
- 获取方式：登录 pan.quark.cn → F12 → Network → 刷新 → 点含 `list`/`sort` 的请求 → 请求标头里复制 `Cookie:` 冒号后的完整值
- 必须包含 `__puus=`
- Cookie 寿命：登录态字段（`__pus`/`__kps`/`__uid`/`__ktd`）约 **14 天**；`__puus` 约 3 小时但可自动续期
- 代码：`resources/api/lib/quark-netdisk.js`

### 网盘 API 端点（8 个）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/netdisk/status?provider=` | 绑定状态（`provider` 缺省为 baidu） |
| GET | `/api/netdisk/auth-url?provider=` | 百度授权链接（夸克会返回 400） |
| POST | `/api/netdisk/code` | 百度：授权码换 token |
| POST | `/api/netdisk/bind` | 夸克：`{provider:'quark', cookie}` 校验并保存 |
| POST | `/api/netdisk/list` | `{provider, dir}` 列目录 |
| POST | `/api/netdisk/scan` | `{provider, dir}` 递归扫描视频（生成课程用） |
| GET | `/api/netdisk/stream?fid=&provider=&name=` | 媒体流代理，支持 Range |
| POST | `/api/netdisk/logout` | `{provider}` 解绑 |

其他端点（共 23 个路由）见 `resources/api/server/router.js`。

---

## 已知的坑（这些是真实踩过的，务必先读）

### 1. NSIS 二进制**绝对不能做字节级修改**

`Uninstall Utopia.exe` 内部带 CRC 自校验。任何改动（包括用 resedit/rcedit 换图标）都会让它**启动瞬间静默退出**（exit code 2），且不报错。

**后果**：安装器的升级流程会先调旧卸载器，于是整个安装中止——表现为「双击安装包毫无反应」。

**判据**：原始卸载器 `192,300` bytes 可用；被改过的会长成 `266,540` bytes 且不可用。

**结论**：换图标只能改 `Utopia.exe` 和 `resources/app.asar` 里的 `icon.ico`，**永远不要碰 `Uninstall Utopia.exe`**。

### 2. 前端 chunk 是 immutable 长缓存，改内容必须换文件名

`_next/static/**` 返回 `Cache-Control: public, max-age=31536000, immutable`。原地改写同名文件对已加载过的客户端无效。

**做法**：内容哈希做新文件名 → 同步更新所有引用（`.html` 和 RSC `.txt`）→ 保留旧文件（已缓存页面仍能加载）。

当前热更新后的文件名（注意区别于旧名）：

| 用途 | 当前文件名 | 旧（已废弃） |
|------|-----------|-------------|
| 公共 chunk | `66-1a0408c7ab6c43e1.js` | `66-5600df3128664f07.js` |
| 网盘页 | `page-1e8669c2150f94da.js` | `page-eb23853ccc05d22d.js` |
| 设置页 | `page-50fe16ae751eb7d7.js` | `page-663de60fe8e28375.js` |

### 3. 网盘 API 模块在**两个 chunk** 里各有一份

页面 chunk 和公共 chunk `66-*.js` 都定义了 webpack 模块 `6794`（客户端 API）。**webpack 优先用公共 chunk 的那份**，只改页面 chunk 会「看起来改了但运行的是旧的」。

这是「切到夸克仍按百度处理」的真实原因。改 API 方法签名时必须**两处同步**。

### 4. 前端 `var` 同名覆盖

改写页面组件时，函数和 JSX 变量不能重名：

```js
var bindQuark = async function() {...}   // 提交函数
var bindQuark = n.jsxs("div", {...})     // 卡片 JSX —— 会覆盖上面的函数
```

后者覆盖前者，点击时抛 `TypeError: bindQuark is not a function`，表现为「点了没反应、无请求、无提示」。当前已改名为 `bindQuark` / `bindQuarkCard`。

### 5. 夸克 CDN 对失效凭证返回 **412**，不是 401/403

闲置数小时后 `__puus` 过期，直链请求返回 `412 Precondition Failed`（Tengine 的 HTML 页面）。若重试条件只判 401/403 就不会触发恢复。

当前 `resources/api/server/handlers/netdisk.js` 里条件是 `401 || 403 || 412`。

### 6. 夸克大文件必须用**客户端 UA**

用浏览器 UA 请求 `/file/download` 取大文件会返回：

```json
{"status":400,"code":23018,"message":"download file size limit[...]"}
```

这个提示语有误导性——**不是真的文件太大，是 UA 门槛**。本机实测：SUPER_VIP 账号、6TB 空间，浏览器 UA 依然被拒。

换客户端 UA 立即成功：

```
Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko)
quark-cloud-drive/2.5.56 Chrome/100.0.4896.160 Electron/18.3.5.12-b2a91b5 Safari/537.36
```

代码里是 `UA_DOWNLOAD` 常量，**取直链和拉 CDN 都必须用它**。小文件不受限，所以会出现「图片能看、视频播不了」的怪现象。

### 7. `__puus` 只在「请求不带它」时才会被重新下发

夸克只在 Cookie 里没有 `__puus` 时才返回 `Set-Cookie` 给新的。程序如果一直带着它发请求，过期后就再也没机会刷新。

当前实现：`refreshPuus(force)` 会**刻意剥掉 `__puus`** 发一次 `/config` 请求来换新的，并有 100 分钟的主动刷新阈值。

### 8. 不要在**生产目录**里跑卸载器做测试

`Uninstall Utopia.exe /S _?=<dir>` 是真的会删目录的。要测退出码，先复制到临时目录再跑。

（这条是血的教训：本次开发中就因为这个把 `D:\Game\Utopia` 整个删了，后来从 GitHub Release 重新下载安装包、用 7z 提取才恢复。）

---

## 改代码后怎么验证

### 服务端改动

改 `resources/api/**` 后重启客户端（服务核在主进程内，不重启不生效）：

```powershell
Get-Process Utopia -EA SilentlyContinue | Stop-Process -Force
Start-Sleep 3
Start-Process "<安装目录>\Utopia.exe"
# 等 3210 就绪后再测
```

语法检查（这些是编译后的 CJS，可直接 `node --check`）：

```powershell
node --check resources\api\lib\quark-netdisk.js
node --check resources\api\server\handlers\netdisk.js
node --check resources\api\server\router.js
```

### 前端改动

静态文件改完**不需要重启**（除非你用 `app.asar` 内的文件），但浏览器有缓存，必须换文件名（见坑 2）。

验证是否真的加载了新版：用 CDP 看实际请求的 chunk 名，不要只看磁盘文件。

### 播放链路验证（Range 是关键）

```powershell
# 应返回 206 + Content-Range + video/mp4
# 用 Node 发请求，PowerShell 的 Range 是保留头改不了
node -e "
const http=require('node:http');
http.request({host:'127.0.0.1',port:3210,
  path:'/api/netdisk/stream?provider=quark&fid=<FID>&name=v.mp4',
  method:'GET',headers:{Range:'bytes=0-1023'}},(res)=>{
  let n=0;res.on('data',c=>{n+=c.length;if(n>=1024){res.destroy();
    console.log(res.statusCode,res.headers['content-type'],res.headers['content-range']);}});
}).end();
"
```

只有 206 才说明能**流式播放 + 拖动进度**；返回 200 全量或 412/502 都是坏的。

### 前端无头浏览器验证（可选）

本机无 puppeteer，用 Edge + CDP：

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --remote-debugging-port=9333 --user-data-dir=<临时目录> about:blank
```

然后通过 `http://127.0.0.1:9333/json/list` 拿 ws 地址，用 `ws` 包发 CDP 命令（`Runtime.enable` / `Page.navigate` / `Runtime.evaluate`），监听 `Runtime.exceptionThrown` 抓 JS 异常。

⚠️ `/settings` 页有一条 **React #418 hydration 警告，是指功能以外的既有问题**（预渲染默认值与 localStorage 实际值不一致，如考试日期），改动前就存在，不要当成自己引入的 bug。

---

## 重新打包安装包

`electron-builder` 的 `--prepackaged` 模式，直接包装现成客户端，不重新构建：

```powershell
# 目录结构
.build/
├─ package.json          build 配置
├─ build/icon.ico        256×256 PNG 压缩的 ICO（16/32/48/256 四尺寸）
└─ packaged/             客户端全部文件（= 安装目录的内容）

npm install --save-dev electron-builder
npx electron-builder --win nsis --prepackaged packaged/
```

`package.json` 关键字段：

```json
{
  "build": {
    "appId": "com.utopia.desktop",
    "productName": "Utopia",
    "asar": false,
    "electronVersion": "45.0.0",
    "win": {
      "target": ["nsis"],
      "icon": "build/icon.ico",
      "artifactName": "Utopia-Setup-${version}.${ext}"
    },
    "nsis": {
      "oneClick": false,
      "perMachine": false,
      "allowToChangeInstallationDirectory": true,
      "createDesktopShortcut": true,
      "createStartMenuShortcut": true
    }
  }
}
```

注意：
- `asar: false` —— 客户端本身就是打包产物，`resources/app.asar` 已是内部文件，不能再套一层
- `electronVersion` 必须显式写，否则报 `Cannot compute electron version from installed node modules`
- `packaged/` 里的 `Uninstall Utopia.exe` **必须保持原始未修改**（见坑 1）

打包后**必须先验证再发布**：

```powershell
# 1. 全新安装（注册表无残留的前提下）
Start-Process "dist\Utopia-Setup-x.y.z.exe" -ArgumentList "/S","/D=<测试目录>" -Wait
# 退出码必须 0

# 2. 启动验证
Start-Process "<测试目录>\Utopia.exe"
# 等 3210 就绪

# 3. 卸载验证
Start-Process "<测试目录>\Uninstall Utopia.exe" -ArgumentList "/S","_?=<测试目录>" -Wait
# 退出码必须 0，且目录被删除、注册表清空
```

---

## 发布到 GitHub

仓库：`https://github.com/jiangrenbielang/utopia-desktop`（公开）

现有 Releases：

| Tag | 状态 |
|-----|------|
| `v2.21.0` | ⚠️ **安装包已废弃**（卸载器损坏导致无法安装），标题已标注 |
| `v2.21.1` | ✅ 当前可用版本 |

本机有 **git**，无 `gh` CLI。GitHub 凭据存在 Windows 凭据管理器里，用这个方式取：

```powershell
$cred = "protocol=https`nhost=github.com`n" | git credential fill 2>$null | Out-String
$token = (($cred -split "`n" | Where-Object { $_ -like 'password=*' }) -replace 'password=','').Trim()
```

（是个 `gho_` 开头的 OAuth token，有 `repo` 权限，够建仓库 / 发 Release / 传附件。）

**发 Release 和上传附件建议用 Node 而不是 PowerShell**：

- PowerShell 的 `Get-Content -Raw` 返回带 PS 元属性的对象，`ConvertTo-Json` 会序列化成嵌套结构，导致 GitHub 返回 422
- 中文内容在 PowerShell 里容易乱码

用 `https` 模块发请求、`Buffer.from(JSON.stringify(body),'utf8')` 作 body、上传走 `uploads.github.com` 并带 `Content-Type: application/octet-stream`。

---

## 当前状态（交接时的实际情况）

- 客户端装在 `D:\Game\Utopia`，**正在运行**，PID 会变
- ⚠️ 该目录是从 GitHub Release 手工恢复的，**没有注册表项、没有快捷方式**。想让它变成"正规安装"，重装 v2.21.1 即可
- 百度、夸克都已绑定，凭证在 `%APPDATA%\utopia-desktop\netdisk\`
- ⚠️ **版本号不一致**：`resources/api/app-version.json` 写的还是 `2.21.0`，而安装包是 `2.21.1`。功能无误，但 `/api/status` 显示 `2.21.0`。要统一的话改这个文件再重新打包
- 工作目录 `.work/`（脚本、备份）和 `.pkgbuild/`（打包工程）保留在 `D:\Game\Utopia` 下。`.npm-cache` 也在（因为原 npm 缓存在 `D:\Program Files\Node\node_cache`，无写权限）

## 建议

1. **把工作区和运行目录分开**。`D:\Game\Utopia` 同时是运行目录和构建工作区，容易误伤（本次就出过事）。建议打包工程挪到独立目录
2. **任何涉及删除/卸载的操作，先复制到临时目录再试**
3. **改前端 chunk 后，务必确认浏览器实际加载的是新文件名**，不要只看磁盘
4. 夸克是逆向接口，**未公开承诺稳定性**。若夸克改接口或加强风控会失效；建议正常使用，别高频批量请求以免触发账号风控

# 英语四级单词测验 · 手机 App 版

这是把 `word-quiz.html` 改造成的可安装 PWA（渐进式网页应用）。
托管到网上后，手机「添加到主屏幕」即可**全屏打开（无浏览器上下条纹）**，
且首次打开后自动缓存，**没网也能用**。

## 文件说明
- `index.html`          —— 主页面（已加 manifest、图标、离线缓存注册）
- `manifest.webmanifest`—— 应用清单（名称、图标、全屏 standalone）
- `sw.js`               —— Service Worker（离线缓存）
- `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` —— 应用图标

## 怎么部署（选一种）

### 方式一：Netlify Drop（最简单，推荐）
1. 浏览器打开 https://app.netlify.com/drop
2. 把**整个 `word-quiz-app` 文件夹**拖进网页（不是只拖 index.html）
3. 等几秒，得到类似 `https://xxxx.netlify.app` 的网址

### 方式二：GitHub Pages
1. 注册/登录 https://github.com ，新建一个仓库
2. 把这个文件夹里的文件全部上传到仓库
3. 仓库 → Settings → Pages → Source 选 `main` 分支根目录 → Save
4. 得到 `https://你的用户名.github.io/仓库名/` 网址

## 在手机上装成"App"
1. 手机浏览器（安卓 Chrome/Edge，iPhone Safari）打开上面的网址
2. 打开后，安卓：菜单 → **添加到主屏幕** / **安装应用**；
   iPhone：分享按钮 → **添加到主屏幕**
3. 桌面出现图标，点开后就是全屏应用（无地址栏、无底部条）

## 数据说明
- 单词保存在**本机浏览器**里，不同浏览器/设备之间不互通。
- 从电脑搬词库：电脑上「管理词库 → 导出（复制全部）」→ 手机「导入单词 → 粘贴 → 解析 → 确认导入」。
- 「拍照识别」第一次用需要联网下载 OCR 引擎；手动粘贴离线可用。

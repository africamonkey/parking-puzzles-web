# Parking Puzzles — Web 版

Godot 4.7 导出的 HTML5 版本，手机和电脑浏览器都能玩。

## 怎么打开

Godot 网页版必须通过 http(s) 访问，**不能直接双击 index.html**（浏览器会拦截资源加载）。

### 一、自己在电脑上先试玩

```bash
cd parking-puzzles-web
python3 -m http.server 8000
```

然后浏览器打开 <http://localhost:8000>。

### 二、发给朋友

把本目录里的**所有文件原样**上传到任意静态托管就行，不用改任何配置：

- **itch.io** —— 新建项目选 HTML5，把整个目录压成 zip 上传，最省事
- **GitHub Pages** —— 把这些文件推到仓库的 `gh-pages` 分支或 `docs/` 目录
- **Netlify / Vercel** —— 直接把文件夹拖进去

## 操作

- **手机**：左下摇杆转向，右下摇杆油门（往上推前进，往下拉倒车）
- **电脑**：用鼠标拖动屏幕上的这两个摇杆，操作完全一样

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 入口页面 |
| `index.js` | 引擎 JS 胶水层 |
| `index.wasm` | 引擎本体（约 39 MB） |
| `index.pck` | 资源包：56 个关卡、模型、贴图（约 22 MB） |
| `index.png` / `index.icon.png` / `index.apple-touch-icon.png` | 图标 |

以上文件缺一不可，不要单独删。

首次打开要下载约 62 MB，之后浏览器会缓存，玩起来就不卡了。

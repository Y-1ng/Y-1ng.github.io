# Y-1ng · 个人小站

[ztook.cn](https://ztook.cn/) 是 Y-1ng 的静态个人主页，由 GitHub Pages 从 `main` 分支根目录发布。下载 `index.html` 即可在浏览器中打开，所需样式、脚本、插图和字体都已内嵌。

## 逛逛小站

- 移动鼠标，星点会让开、连线并缓慢归位。点击或轻触空白处可以激起波纹。
- 点击首页的小电脑切换表情。在首屏按字母或数字键，屏幕会显示字符。按字母键时，对应的键帽也会亮起。
- 滚过「关于我」时，软盘会随滚动进度转动。项目区支持鼠标拖动、触屏横滑和切换按钮。聚焦项目区后，可以按左右方向键或 Home、End。
- 按 `/` 进入访客终端。输入命令后按回车执行，按 Tab 补全，按上下方向键翻阅历史，按 Esc 清空输入。历史仅保留在本次打开的页面内。
- 顶栏可切换日间、夜间配色，或暂停动效。浏览器用 `y1ng-theme` 和 `y1ng-motion` 记住选择。系统启用「减少动态效果」时，页面默认静止。

## 访客终端

终端在浏览器中模拟运行。`github` 会在新标签页打开 [Y-1ng 的 GitHub 主页](https://github.com/Y-1ng)。

| 命令 | 作用 |
| --- | --- |
| `help` | 查看命令和快捷键 |
| `whoami`、`ls` | 了解站长、查看站内目录 |
| `projects`、`cat note` | 查看项目仓库、阅读开站手记 |
| `theme`、`theme light`、`theme dark` | 切换或指定主题 |
| `date`、`ping` | 显示北京时间、打个招呼 |
| `github`、`open github` | 打开 GitHub 主页 |
| `clear` | 清空屏幕 |

## 更新站点

1. 编辑 `index.html`。项目区在 `#work`，手记在 `#notes`。终端从页面读取项目标题、技术栈、仓库地址和手记正文。增减项目时同步调整 `.jump` 里的切换按钮，`data-slide` 从 0 开始编号。
2. 本地打开页面，检查深浅两种主题、窄屏排版、项目切换和终端输出。编辑中文标题后注意检查字形，内嵌字体仅含页面所需的部分字符。
3. 提交到 `main` 后，可在 [Actions](https://github.com/Y-1ng/Y-1ng.github.io/actions) 查看发布结果。保留根目录的 `CNAME` 和 `.nojekyll`，前者指定 `ztook.cn`，后者让 Pages 直接提供静态文件。

## 素材

头像来自 Y-1ng 的 GitHub 公开资料。小电脑、项目插图、手记本和 48 帧软盘在 Blender 中制作。星点由 Canvas 绘制，表情和按键通过 SVG 响应交互。

DM Sans、JetBrains Mono、Noto Sans SC、Noto Serif SC 使用 SIL Open Font License 1.1，版权信息和许可文本保存在 `index.html` 末尾。

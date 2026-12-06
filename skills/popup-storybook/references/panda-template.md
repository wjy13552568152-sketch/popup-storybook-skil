# 熊猫四季可编辑模板
样板为《熊猫的四季山谷》v0.4.1，书稿 revision 15。以下路径都以解包后的项目根目录为基准。[模板包](../assets/panda-four-seasons-v0.4.1.zip)
## 解包与预览
将模板解压到一处新的项目目录，同时保留 `apps/web` 和 `01 熊猫的四季山谷` 的相对位置。依赖由 `package-lock.json` 固定。样板用 Node.js 24 验证。
```powershell
Expand-Archive -LiteralPath '.\skills\popup-storybook\assets\panda-four-seasons-v0.4.1.zip' -DestinationPath '.\workbench\panda-four-seasons'
Set-Location -LiteralPath '.\workbench\panda-four-seasons\apps\web'
npm ci
npm run build
```
上述命令从仓库根目录开始。在只安装了 Skill 的工作区，先把命令里的压缩包路径改成该 Skill 目录下真实的 `assets` 路径。构建后打开 `dist/book-proof.html` 即可离线阅读完整样板。
## 源码入口
| 要改的东西 | 在 `apps/web` 中的入口 |
| --- | --- |
| 书稿目录、跨页顺序、动作、热点对应纸件 | `src/books/panda-four-seasons/reader-book.ts` |
| 季节注册、动作开始结束、姿态取样 | `src/books/panda-four-seasons/reader-scenes.ts`，并读相应的 `src/reader/model/*-motion.ts` |
| 通用阅读状态、点按和翻页复位 | `src/reader/model/reader-state.ts`、`src/reader/model/turn-clock.ts` |
| 输入和交互时钟 | `src/reader/controller.ts` |
| 界面、3D 场景与图文 | `src/reader/ReaderView.vue`、`src/reader/view/scene-views.ts`、所属季节的构景和图文文件 |
| 冬页石雪 | Model `src/reader/model/winter-snow-motion.ts`。3D `src/reader/view/winter-landscape-parts.ts`。图文 `src/reader/view/winter-illustration.ts` 和点击代理 `src/reader/view/IllustratedWinter.vue`。 |
| 冬页鱼与熊猫 | `src/reader/model/winter-ice-motion.ts`、`winter-gait.ts`、`winter-motion.ts` 以及 View 中的 `winter-ice.ts`、`winter-pandas.ts`。 |
| 试读构建、固定版归档 | `scripts/package-trial.mjs`、`scripts/archive-trial.mjs`。 |
脚本入口、依赖与测试清单在 `apps/web/package.json`。规格、部件尺寸和独件证据位于 `01 熊猫的四季山谷`。新增书稿时以页面和交互标识为接口，按实际复用范围抽取通用阅读动作。
## 固定入口
| edition | 构建文件 | 打开后可读范围 |
| --- | --- | --- |
| `book-proof` | `dist/book-proof.html` | 从封面进入春、夏、秋、冬。 |
| `winter-click` | `dist/winter-click.html` | 冬页直达，秋、冬两页。 |
| `workflow-proof` | `dist/workflow-proof.html` | 从封面进入春、夏、秋。 |
以 `dist/book-manifest.json` 的 `editions` 核对构建入口。若版本目录同时存整本和冬页直达，《熊猫的四季山谷》固定包把整本命名为 `从封面试读.html`，直达命名为 `index.html`。独立下载的样例使用 `docs/index.html`。

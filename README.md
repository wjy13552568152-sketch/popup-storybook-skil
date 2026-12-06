# 交互立体书 Skill
给 Codex 一套可复用的工作流，用来制作、修改和验收可以翻页的 3D 纸艺立体书。跨页规格、独立纸件、点按动作和自动演示沿同一份书稿组织。随仓库提供可直接试读的四季案例和可编辑的 Vue 3、TypeScript、Three.js、Vite MVC 样板。
## 案例 ·《熊猫的四季山谷》
这是一本为 3–6 岁孩子设计的立体书。从封面依次翻进春、夏、秋、冬。试试春天点竹子、夏天看小熊猫在河边玩水、秋天帮熊猫换竹子、冬天敲五下冰面看鱼跃出。
- [在线试读](https://wjy13552568152-sketch.github.io/popup-storybook-skil/) · [下载四季案例 HTML](https://github.com/wjy13552568152-sketch/popup-storybook-skil/raw/refs/heads/main/docs/index.html)。保存文件后，用浏览器打开即可离线试读。
- [下载可编辑源码](skills/popup-storybook/assets/panda-four-seasons-v0.4.1.zip) · [构建与源码入口](skills/popup-storybook/references/panda-template.md)
![《熊猫的四季山谷》冬页试读画面](docs/winter-preview.png)
## 安装与调用
1. [下载仓库 ZIP](https://github.com/wjy13552568152-sketch/popup-storybook-skil/archive/refs/heads/main.zip) 或克隆仓库。
2. 将整个 [`skills/popup-storybook`](skills/popup-storybook) 目录复制到你的项目的 `.agents/skills/` 下。安装后，入口应为 `.agents/skills/popup-storybook/SKILL.md`。
3. 在该项目里打开 Codex，输入下面的示例。首次制作可解压样板，并按构建说明生成 `apps/web/dist/book-proof.html`。
```text
$popup-storybook 用《熊猫的四季山谷》模板制作一本 3D 纸艺立体书。先给我一页的方案，列出独立纸件、5 个互动点、自动演示和翻页复位规则。
```
已有项目可以从具体改版入手。
```text
$popup-storybook 让冬页的石顶雪更醒目。点第一次落下一层雪，再点只扬一小撮雪粉。验收后导出从封面开始的四季版。
```
## 工作流
- [Skill 指令](skills/popup-storybook/SKILL.md) · [跨页规格与素材字段](skills/popup-storybook/references/spread-workflow.md) · [回归和交付](skills/popup-storybook/references/verification.md)
- 先写清动作、时序、完成状态与离页复位，再用定向测试覆盖交互变化，最后用实机阅读视角核对整本入口和翻页顺序。
## 许可
仓库内原创代码、Skill 指令和技术文档使用 [MIT 许可证](LICENSE)。样例素材用于展示和试读。Vue 和 Three.js 的许可声明随样板与试读文件保留。

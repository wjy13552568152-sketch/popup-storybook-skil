# 回归与交付
## 验收范围
- 在改动的热点上实点，记录首个可见反馈、动作中间帧、完成、再次点按和回页。验证落地物留存时，检查仍在原位的实例和状态。测试结果同时覆盖实际画面与 Model 状态。
- 在新改过的跨页和相邻页做点按与拖页。用 20%、49%、51%、80% 观察书页正反、场景挂接和遮挡，分别验证松手回弹和完成翻页。已有未完成动作的保留规则以当前工作单为准。
- 从最终要分享的实际文件打开。整本检查封面、每一跨页的顺序和返回入口，局部样片检查实际包含的相邻页。分别记录桌面、模拟触控、图文降级和真机结果。
## 样板命令
在解包后的 `apps/web` 运行。已安装锁定依赖后，定向 Vitest 先覆盖本次状态变化。冬页通用行为改动可用 `tests/winter-reader.test.ts`、`tests/winter-turn-retention.test.ts`。雪盖、霜叶、触控命中和组装可运行 `node scripts/check-winter-landscape.mjs`。
```powershell
npm run verify
npm run test:winter
node scripts/check-preview.mjs --entry './dist/book-proof.html' --edition book-proof
```
`verify` 包含单测、类型、构建和已有试读回归。`test:winter` 复用刚生成的构建检查冬页四种浏览器模式及整本流程。预览检查以独立 Chromium 会话离线读回实际文件。Playwright Core 使用本机 Chromium、Chrome 或 Edge，若自动发现失败，在 `BOOK_QA_BROWSER` 指定浏览器可执行文件。
## iPad 与固定版
- 需要真实 iPad 测试时，在可访问的同一局域网内临时提供本次完整文件。运行 `npm run preview:book -- ./dist/book-proof.html --host 0.0.0.0 --port 4173`，在 iPad Safari 打开脚本给出的局域网地址。验证横竖屏、实际触控、翻页和返回，记录机型与浏览器版本。没有设备时标记真机待验。
- 归档写清 edition、跨页顺序、入口文件、SHA-256、源码版本与回归记录。样板可由 `node scripts/archive-trial.mjs --help` 查看已有封包选项。整本为 `book-proof`。网页访问地址需要按用户的分享方式另行发布，局域网地址用于同一网络内的试读。
- 再次打开归档中的成品文件并确认无外部资源请求。整本链接的标签写「从封面试读四季」，样片入口标注页范围。交付时说明已核验的设备和待验项目。

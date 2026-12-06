---
name: popup-storybook
description: Use when creating, extending, testing, or packaging an interactive 3D paper pop-up book or an offline flip-through edition. 适用于可翻页立体书、季节跨页、折纸纸偶、互动热点、自动演示和图文降级。
---
# 交互立体书制作与验收
先核对用户要的是方案、局部改版、可玩的新跨页，还是从封面起读的整本。已有项目时，从当前书稿、可编辑源码和最近通过验收的版本入手。新做样板时，按[熊猫四季模板](references/panda-template.md)解包。
## 制作与改版
- 新跨页先确定画面、比例、互动、自动演示和分件。用户要求先看方案时，在对话交付这份方案。已有明确调整目标的改版直接从对应热点、模型与验收开始。[跨页工作单与素材字段](references/spread-workflow.md)
- 按 SDD 写清输入、可见反馈、时序、完成状态、重播、翻页回弹及离页复位。用相同的书稿标识把状态、纸件和图文命中连接起来。
- Vue 3 视图和 Three.js 场景读取 TypeScript Model 的同一状态。Controller 把点按、键盘或拖页转成事件。同类交互复用已有状态和组装方法。
- 行为改动先让定向测试重现问题，再实现并回归。用实际读书视角核对纸件的尺寸、运动和对比度。验收以用户的设备和试读方式为准。[回归与交付](references/verification.md)
## 选择交付入口
按书稿中的 edition 和跨页顺序确定文件，明确首屏与可翻范围。四季样板的整本入口是 `dist/book-proof.html`，从封面打开后依次进入春、夏、秋、冬。固定版验收核对实际交付文件的入口、顺序和 SHA-256。

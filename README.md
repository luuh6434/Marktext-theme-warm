# MarkText Warm Editorial CN

重要说明：本仓库内容全部来源Google Gemini Neon 4，包括README（除了这句话）。 

面向 **MarkText v0.24.0+**（`@muyajs/core`）打造的**暖调编辑风中文主题**，提供 **Ubuntu** 与 **Windows 10/11** 双平台精调版本。

本主题融合了 **Typora 橙心（OrangeHeart）** 的暖色视觉记忆点、**marktext-chinese-theme** 的中文长文舒适排版与低噪声固定列宽表格体系，以及 **Lapis 主题** 的 MarkText 新引擎适配思路，兼顾日常写作流畅度与 A4 PDF 导出美感。

## 核心特点

* **暖调编辑美学**：960px 舒适阅读版心，正文暖炭黑配淡暖引用块；保留经典的 H2 暖色色块标签（兼容原生标题折叠），H1 与 H3–H6 采用克制的暖墨色阶梯，长文阅读不刺眼。

* **一键切换主题色**：仅需修改文件顶部的 `--accent` 变量，即可在 5 组预设暖色间自由切换；选区底色与滚动条悬停色均采用中性暖灰，换色自然不串色。

* **双平台字体与渲染专调**：针对 Ubuntu（FreeType + 思源黑体）与 Windows（DirectWrite / ClearType + 微软雅黑）分别校准字重、行距、字距与高分屏缩放贴合度。

* **固定列宽低噪声表格**：全表锁定 `table-layout: fixed`，打字编辑时列宽不抖动；内置 2 / 3 / 5 / 9 列智能比例排版，8 列以上宽表自动横向滚动，并通过原生 CSS Nesting 精简 `:has()` 选择器以保障长文档流畅度。

* **编辑器原生交互零干扰**：不覆写 `.mu-code-block` 的 `padding` 与 `overflow`，完整保留 MarkText v0.24.0 代码块原生语言选择栏与复制按钮；修复加粗链接色覆盖与滚动条样式冲突。

* **A4 打印与 PDF 导出**：内置 `@page` 与 `@media print` 规则，导出时自动切换紧凑行距并释放版心宽度，支持长表格与长代码块自然跨页，表头跨页自动重复。

## 主题文件

| 文件名                                        | 适用平台        | 说明                                                        |
| --------------------------------------------- | --------------- | ----------------------------------------------------------- |
| `marktext-v024-warm-editorial-cn-ubuntu.css`  | Ubuntu / Linux  | 针对思源黑体（Noto Sans CJK SC）与 FreeType 渲染优化        |
| `marktext-v024-warm-editorial-cn-windows.css` | Windows 10 / 11 | 针对微软雅黑、DirectWrite / ClearType 与 125%/150% 缩放优化 |

## 双平台版本对比

| 调优项          | Ubuntu 版                                                                  | Windows 10/11 版                                                          |
| --------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| 正文字体栈      | `Inter`, `Ubuntu Sans`, `Noto Sans CJK SC`, `Noto Color Emoji`             | `Inter`, `Segoe UI Variable Text`, `Microsoft YaHei UI`, `Segoe UI Emoji` |
| 代码字体栈      | `JetBrains Mono`, `Ubuntu Sans Mono`, `Sarasa Mono SC`, `DejaVu Sans Mono` | `JetBrains Mono`, `Cascadia Code`, `Sarasa Mono SC`, `Consolas`           |
| 正文行距 / 字距 | `1.85` / `0.025em`                                                         | `1.8` / `0.015em`                                                         |
| 加粗与标题字重  | `600`（H1 为 `700`，适配思源黑体多字重）                                   | 统一 `700`（直接命中微软雅黑原生 Bold 字形）                              |
| H2 标签底线贴合 | `margin-bottom: -0.5px`                                                    | `margin-bottom: -1px`（消除 125%/150% 非整数缩放细缝）                    |
| 滚动条样式      | `8px` 中性暖灰细滚动条                                                     | `8px` 中性暖灰细滚动条（替代系统默认 17px 粗条）                          |

## 快速开始

### 1. 应用主题

1. 根据你的操作系统，打开对应的 `.css` 文件并复制全部内容。

2. 打开 MarkText，依次进入：**设置（Preferences）→ 主题（Theme）→ Custom CSS**。

3. 将代码粘贴进去，保存即可实时生效。

> **Ubuntu 用户推荐**：若系统尚未安装思源黑体，建议先执行以下命令以获得最佳中文显示效果：
>
> ```
> sudo apt install fonts-noto-cjk fonts-noto-cjk-extra
> ```

### 2. 一键切换暖色预设

在 CSS 文件顶部找到 `--accent` 变量，将其替换为任意色值即可：

| 预设名称         | 色值      | 风格特点                       |
| ---------------- | --------- | ------------------------------ |
| 暖陶橙心（默认） | `#d96452` | 柔和温润，久看不刺眼           |
| 原版亮橙心       | `#ef7060` | 贴近经典 OrangeHeart 亮珊瑚色  |
| 焦糖琥珀         | `#b86b35` | 沉稳厚重，适合技术与方案文档   |
| 枫叶红棕         | `#a64b3c` | 复古书卷气，适合笔记与随笔     |
| 暖茶橄榄         | `#6e6a43` | 低饱和护眼，适合长时间深度阅读 |

## 致谢与参考

本主题的视觉设计、中文排版规范与 MarkText 新引擎适配参考并吸收了以下优秀开源项目，在此一并致谢：

* [**typora-theme-orange-heart（橙心主题）**](https://github.com/evgo2017/typora-theme-orange-heart) by `evgo2017`：借鉴了橙心主题标志性的 H2 暖色色块标签盒模型、淡暖引用块氛围与暖色调审美体系。

* [**marktext-chinese-theme（中文排版与低噪声表格方案）**](https://github.com/cdryzun/marktext-chinese-theme) by `cdryzun`：沿用并重构了其面向中文文档的舒适排版与多列表格样式体系（960px 版心、低噪声表头/斑马纹、全表固定列宽及 2 / 3 / 5 / 9 列智能比例排版）。

* [**typora-theme-lapis（Lapis 主题）**](https://github.com/xrgzs/typora-theme-lapis) by `xrgzs`：参考了其向 MarkText `@muyajs/core`（`.mu-container` 与桌面端 CSS 变量桥接）迁移的适配思路。

* [**MarkText**](https://github.com/marktext/marktext)：感谢 MarkText 团队打造的优秀开源实时预览 Markdown 编辑器。

## 开源协议

本项目基于 **MIT License** 开源，欢迎自由使用、修改与二次分发。如涉及上游参考主题的样式代码，请同时遵守对应项目的开源协议。

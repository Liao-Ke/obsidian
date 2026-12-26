# 修复 Dependabot 告警 73 和 76

## 目标

消除根目录 `package-lock.json` 中由构建依赖 `domutils 2.8.0` 引发的两条告警。

| 告警 | 严重程度 | 受影响操作 | 公告编号 |
| --- | --- | --- | --- |
| 73 | 中 | `compareDocumentPosition()` 和 `uniqueSort()` 处理深层节点时消耗过多 CPU | GHSA-pvqx-4ghw-x6gp |
| 76 | 高 | `removeSubsets()` 处理大量或深层节点时消耗过多 CPU | GHSA-42h4-gpjh-8xhf |

两条公告的首个修复版本均为 `domutils 4.1.0`。[告警 73](https://github.com/Liao-Ke/obsidian/security/dependabot/73) [告警 76](https://github.com/Liao-Ke/obsidian/security/dependabot/76)

## 修改范围

- 在 `package.json` 中升级数学渲染插件，定向覆盖 VitePress 的插件版本约束，并清理已失去依赖对象的 `css-what` override。
- 更新 `package-lock.json` 中数学渲染插件的依赖树。
- 在 `.vitepress/config.mts` 中适配新版块公式的键盘焦点设置。

## 核心实现

将 `markdown-it-mathjax3` 从 `4.3.2` 升级到 `5.2.0`。新版通过 `mathxyjax3 0.8.3` 渲染公式，旧版引入的 `juice`、Cheerio、CSS 选择器和 `domutils` 依赖链随之移除。

VitePress `1.6.4` 的可选 peer 依赖声明为 `markdown-it-mathjax3 ^4`。使用 `overrides.vitepress.markdown-it-mathjax3` 引用 `$markdown-it-mathjax3`，让 VitePress 采用根目录声明的插件版本。

新版公式输出增加了外层包裹，VitePress 对块公式开头的匹配无法设置键盘焦点。在现有 Markdown 配置回调中包装 `math_block` 渲染规则，为缺少 `tabindex` 的 `mjx-container` 添加 `tabindex="0"`。

## 影响范围

改动覆盖数学公式的构建渲染及其依赖树。公式通过 VitePress 的 `math` 配置启用，行内与块公式采用 SVG 输出。

## 验证方式

- `npm ci` 已通过，最终依赖可按 CI 安装入口重建。
- `npm ls markdown-it-mathjax3 mathxyjax3 domutils --all` 已通过，VitePress 与根目录共用 `markdown-it-mathjax3 5.2.0`，依赖树中已移除 `domutils`。
- `npm audit --json` 报告 0 个漏洞。
- 使用 Vite 的配置加载器读取实际 `.vitepress/config.mts`，通过 VitePress 的 `createMarkdownRenderer()` 验证了行内公式、块公式及键盘焦点、分式与根号、对齐公式、颜色与数学字体、货币文本处理。
- `npm run docs:build` 已通过，耗时 26.87 秒。
- 检查了 50 个构建后的 HTML 页面，其中 3 个块公式均具有唯一的 `tabindex="0"`，MathJax 错误标记计数为 0。

## 已知限制

此次升级跨越插件主版本，VitePress 的插件版本约束依赖上述定向 override。本地验证环境为 Node.js `24.18.0`。GitHub 告警的关闭需要变更进入 GitHub 默认分支并完成 Dependabot 重新扫描。

构建输出了 `compressed-json` 语法高亮回退提示，以及压缩后 chunk 超过 500 kB 的提示。

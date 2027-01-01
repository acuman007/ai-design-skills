# AI 设计技能与 DESIGN.md 精选合集

本仓库汇总公开、可再分发的 AI 设计技能与 `DESIGN.md` 规范，方便按任务取用。收录内容均保留原作者署名与原始许可证；本合集是第三方整理，不代表上游项目或原作者的官方认可。

灵感来自 [@RealMarvelX 的帖子](https://x.com/RealMarvelX/status/2138309433088176195)。帖子中可直接复制的 8 项 GitHub 资源已按原许可证收录；另外 2 项只保留外链。

完整来源、抓取 commit 与版权声明见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

## 收录目录

| 名称 | 本地目录 | 简介 | 上游 | 许可证 |
|---|---|---|---|---|
| Gemini Frontend Design | [`skills/gemini-frontend-design/`](skills/gemini-frontend-design/) | 面向网页新建与改版的前端设计规则，覆盖视觉方向、排版、首屏、图像、动效与交付检查。 | [google-gemini/demolab](https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design) | Apache-2.0 |
| DESIGN.md 规范 | [`design-systems/design-md-spec/`](design-systems/design-md-spec/) | 给编码代理长期参考的设计系统格式：YAML 写精确参数，Markdown 解释设计意图。含 README、设计哲学与完整规范。 | [google-labs-code/design.md](https://github.com/google-labs-code/design.md) | Apache-2.0 |
| Atmospheric Glass | [`design-systems/atmospheric-glass/`](design-systems/atmospheric-glass/) | 天气应用玻璃拟态示例，含 `DESIGN.md`、Tailwind 配置与设计令牌。 | [examples/atmospheric-glass](https://github.com/google-labs-code/design.md/tree/main/examples/atmospheric-glass) | Apache-2.0 |
| Extract Design MD | [`skills/extract-design-md/`](skills/extract-design-md/) | 从现有前端源码或线上网址提取设计系统，输出带 YAML 头部的 `DESIGN.md`。 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-design/skills/extract-design-md) | Apache-2.0 |
| Nano Banana Parallax | [`skills/nano-banana-parallax/`](skills/nano-banana-parallax/) | 用分层透明素材制作滚动驱动的 4K 2.5D 叙事网站，含提示词配方与生成/验收脚本。 | [google-gemini/demolab](https://github.com/google-gemini/demolab/tree/main/skills/nano-banana-parallax) | Apache-2.0 |
| Enhance Prompt | [`skills/enhance-prompt/`](skills/enhance-prompt/) | 把模糊的界面想法改写成更具体、适合 Stitch 生成的提示词，并可注入已有 `DESIGN.md`。 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-utilities/skills/enhance-prompt) | Apache-2.0 |
| Modern Web Guidance | [`skills/modern-web-guidance/`](skills/modern-web-guidance/) | 现代网页最佳实践技能与指南，避免代理沿用过时写法。另附 Chrome 扩展技能。 | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | 代码 Apache-2.0；`guides/` 为 CC-BY-4.0 |
| Accessibility Debugging | [`skills/a11y-debugging/`](skills/a11y-debugging/) | 借助 Chrome DevTools MCP 在真实浏览器中做无障碍审计、焦点与对比度检查。 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/main/skills/a11y-debugging) | BSD-3-Clause |

各条目目录内附有对应上游 `LICENSE`。Modern Web Guidance 另附 CC-BY-4.0 文本与许可说明。

## 仅收录外链（未复制正文）

以下两项出现在原帖清单中，但本仓库不镜像其正文：

| 名称 | 链接 | 说明 |
|---|---|---|
| Nano Banana 3 提示词指南 | [Google Cloud 博客](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) | 介绍 Nano Banana 3 的生图与编辑写法。该文是博客文章，未见开放转载许可，因此只提供链接与本段简介。 |
| Remotion AI Skills | [文档](https://remotion.dev/docs/ai/skills) · [remotion-dev/skills](https://github.com/remotion-dev/skills) | 面向 Remotion 视频制作的技能集。仓库使用自定义 Remotion License，未明确授予公开再分发这些文档的权利，因此只提供链接与本段简介。 |

## 使用说明

按任务挑选技能，不要把全部规则合并成一份总提示词。不同条目的规则本来就会冲突。例如 Atmospheric Glass 使用较小的标签字号和大量渐变，而 Gemini Frontend Design 要求首屏文字不小于 13px，并避免默认的装饰套路；Modern Web Guidance 对行宽、字号和回退方案也有自己的约束。

部分技能需要额外运行环境：

- `nano-banana-parallax`：需要 Node.js、sharp、Playwright，以及环境变量 `GEMINI_API_KEY`（或 `GOOGLE_API_KEY`）。
- `a11y-debugging`：需要已连接的 Chrome DevTools MCP。
- `modern-web-guidance`：完整检索流程依赖 `npx modern-web-guidance@latest` CLI（Node.js 22+）。本仓库保留指南全文，便于人工阅读。
- `extract-design-md`：从线上网址提取时，脚本会用本地浏览器渲染页面。

技能内部的 `references/`、`scripts/`、`examples/` 相对路径保持原样，便于直接按各 `SKILL.md` 使用。

## 许可与更新

- 不要用单一仓库级许可证覆盖第三方内容。再分发时请同时保留各目录中的原始许可证与本仓库的 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
- 收录文件是抓取时的上游快照，不会自动同步。更新时请重新核对许可证、路径与 commit。
- 本仓库自行撰写的中文导读（本 README、`THIRD_PARTY_NOTICES.md`、Modern Web Guidance 的 `NOTICE.md`）仅用于说明与导航。

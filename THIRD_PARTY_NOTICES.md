# 第三方声明

本文件列出合集中收录的上游项目。原始文件均为抓取时的未修改快照；本合集只做了目录整理，并补上各条目的许可证副本与本说明文件。收录这些内容不表示 Google、Chrome、Edge、Firefox、MDN、Stitch 或其他上游作者对本合集的认可、赞助或官方背书。

抓取日期：2027-01-01。各仓库均取当时默认分支的最新 commit。

## 收录清单

| 本合集路径 | 上游仓库 | 上游路径 | Commit SHA | 版权声明 | 许可证 |
|---|---|---|---|---|---|
| [`skills/gemini-frontend-design/`](skills/gemini-frontend-design/) | [google-gemini/demolab](https://github.com/google-gemini/demolab) | `skills/gemini-frontend-design/`、`LICENSE` | `19edd061dae1c4d792928177b7b8a16f0de8e7b6` | 技能元数据署名为 Google Gemini；同仓库脚本署名为 Copyright 2026 Google LLC。`LICENSE` 正文未填写具体版权人。 | Apache-2.0 |
| [`design-systems/design-md-spec/`](design-systems/design-md-spec/) | [google-labs-code/design.md](https://github.com/google-labs-code/design.md) | `README.md`、`PHILOSOPHY.md`、`docs/spec.md`、`LICENSE` | `326ec860e51fce0241ce4d750df0fe880a374759` | 同仓库示例文件署名为 Copyright 2026 Google LLC。`LICENSE` 正文未填写具体版权人。未收录第三方 `.agents/skills` 与内部测试夹具。 | Apache-2.0 |
| [`design-systems/atmospheric-glass/`](design-systems/atmospheric-glass/) | [google-labs-code/design.md](https://github.com/google-labs-code/design.md) | `examples/atmospheric-glass/`（`DESIGN.md`、`README.md`、`tailwind.config.js`、`design_tokens.json`）、`LICENSE` | `326ec860e51fce0241ce4d750df0fe880a374759` | Copyright 2026 Google LLC（见 `tailwind.config.js` 文件头）。 | Apache-2.0 |
| [`skills/extract-design-md/`](skills/extract-design-md/) | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | `plugins/stitch-design/skills/extract-design-md/`、`LICENSE` | `5f0a59a4b58fd4e1eac60b95447bfb8005412902` | 同仓库其他技能脚本署名为 Copyright 2026 Google LLC。`LICENSE` 正文未填写具体版权人。为保持技能可运行，一并收录 `scripts/` 与 `tests/`。 | Apache-2.0 |
| [`skills/nano-banana-parallax/`](skills/nano-banana-parallax/) | [google-gemini/demolab](https://github.com/google-gemini/demolab) | `skills/nano-banana-parallax/`、`LICENSE` | `19edd061dae1c4d792928177b7b8a16f0de8e7b6` | Copyright 2026 Google LLC（见 `scripts/layer_pipeline.mjs`、`scripts/qa_capture.mjs`）。技能元数据署名为 Google Gemini。 | Apache-2.0 |
| [`skills/enhance-prompt/`](skills/enhance-prompt/) | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | `plugins/stitch-utilities/skills/enhance-prompt/`、`LICENSE` | `5f0a59a4b58fd4e1eac60b95447bfb8005412902` | 同仓库其他技能脚本署名为 Copyright 2026 Google LLC。`LICENSE` 正文未填写具体版权人。 | Apache-2.0 |
| [`skills/modern-web-guidance/`](skills/modern-web-guidance/) | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | `README.md`、`LICENSE`、`skills/modern-web-guidance/`、`skills/chrome-extensions/` | `f86bda736bdb4cf7391e097b74adb0c2c8b700d0` | 上游 README 写明由 Google Chrome、Microsoft Edge、Mozilla Firefox 与 MDN 团队共同维护；部分文档来自 MDN Web Docs（Mozilla Contributors）以及 W3C、WHATWG、IETF 规范。`LICENSE` 正文未填写具体版权人。 | 代码 Apache-2.0；`guides/` 为 CC-BY-4.0 |
| [`skills/a11y-debugging/`](skills/a11y-debugging/) | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | `skills/a11y-debugging/`、`LICENSE` | `c8b74b6ef217e6471ead2cb8eeb490b365ad89ae` | Copyright 2026 The Chromium Authors。上游 `package.json` 作者为 Google LLC。 | BSD-3-Clause |

## 路径整理说明

- 各技能内部相对路径（`references/`、`scripts/`、`examples/`、`guides/`）保持不变。
- Modern Web Guidance 的上游 `skills/modern-web-guidance/SKILL.md` 与 `guides/` 放在本合集 `skills/modern-web-guidance/` 下；`skills/chrome-extensions/` 放在同目录的 `chrome-extensions/` 中，以便保留该技能自己的 `references/` 相对路径。
- DESIGN.md 规范只收录 `README.md`、`PHILOSOPHY.md`、`docs/spec.md` 与 `LICENSE`。

## 仅外链、未复制的资源

| 资源 | 链接 | 原因 |
|---|---|---|
| Google Cloud：Nano Banana 提示词指南 | https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana | 博客文章，未见开放转载许可。 |
| Remotion AI Skills | https://remotion.dev/docs/ai/skills · https://github.com/remotion-dev/skills | 自定义 Remotion License，未明确授予公开再分发这些文档的权利。 |

## 许可证文本位置

- Apache-2.0：各对应目录中的 `LICENSE`。
- CC-BY-4.0：[`skills/modern-web-guidance/LICENSE-CC-BY-4.0.txt`](skills/modern-web-guidance/LICENSE-CC-BY-4.0.txt)，说明见 [`skills/modern-web-guidance/NOTICE.md`](skills/modern-web-guidance/NOTICE.md)。
- BSD-3-Clause：[`skills/a11y-debugging/LICENSE`](skills/a11y-debugging/LICENSE)。

再分发本合集时，请保留上述许可证副本、版权与归属声明，以及本文件。不得使用 Google、Chrome 或贡献者名义为本合集背书。

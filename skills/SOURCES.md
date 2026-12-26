# Skills 来源与许可

本目录下的 6 个 skill 来自 GitHub 上的开源仓库，内容保持原样；收录日期：2026-12-26。

| Skill | 上游仓库 | 上游路径 | 固定版本（commit） | 许可证 |
| --- | --- | --- | --- | --- |
| [code-review-expert](code-review-expert/SKILL.md) | [sanyuan0704/sanyuan-skills](https://github.com/sanyuan0704/sanyuan-skills) | `skills/code-review-expert/` | `08b6572ef108f22d4e8a3ecf9182a4bbef097744` | MIT |
| [refactor-advisor](refactor-advisor/SKILL.md) | [laolaoshiren/claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh) | `skills/refactor-advisor/` | `b3e83e456a27e7f2c0c6f8222cc36ae360e5c529` | MIT |
| [test-generator](test-generator/SKILL.md) | [laolaoshiren/claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh) | `skills/test-generator/` | `b3e83e456a27e7f2c0c6f8222cc36ae360e5c529` | MIT |
| [github-actions-gen](github-actions-gen/SKILL.md) | [laolaoshiren/claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh) | `skills/github-actions-gen/` | `b3e83e456a27e7f2c0c6f8222cc36ae360e5c529` | MIT |
| [zh-readme](zh-readme/SKILL.md) | [laolaoshiren/claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh) | `skills/zh-readme/` | `b3e83e456a27e7f2c0c6f8222cc36ae360e5c529` | MIT |
| [apple-design](apple-design/SKILL.md) | [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) | `/`（仓库根） | `1a49b2289d23e34be196334786c8d176827586a5` | MIT（代码与自写文本）；`references/hig/` 为 Apple HIG 原文，不在 MIT 内 |

各 skill 用途：

- **code-review-expert**：专家级代码审查，关注 SOLID、安全、性能、错误处理与边界条件。
- **refactor-advisor**：重构顾问，识别代码坏味道与耦合热点，输出可分阶段验证的中文重构方案。
- **test-generator**：依据真实代码契约生成并验证单元测试 / 集成测试。
- **github-actions-gen**：分析项目并生成或修订安全、可验证的 GitHub Actions workflow。
- **zh-readme**：先分析项目，再撰写或优化面向中文开发者的 README。
- **apple-design**：依据 Apple Human Interface Guidelines 评审与改进 UI/UX，覆盖无障碍、平台规范、视觉与交互、暗色模式、Liquid Glass 与代码审查；`references/hig/` 收录 123 页 Apple 指南原文，按原样保留。

## 许可证原文

- [sanyuan-skills LICENSE](_licenses/sanyuan-skills-LICENSE.txt)（MIT，Copyright (c) 2025 sanyuan0704）
- [claude-code-skills-zh LICENSE](_licenses/claude-code-skills-zh-LICENSE.txt)（MIT，Copyright (c) 2026 laolaoshiren）
- [apple-design-skill LICENSE](_licenses/apple-design-skill-LICENSE.txt)（MIT，Copyright (c) 2026 Peilin Wu）
- [apple-design-skill NOTICE](_licenses/apple-design-skill-NOTICE.md)（Apple HIG 原文的来源与授权边界说明）

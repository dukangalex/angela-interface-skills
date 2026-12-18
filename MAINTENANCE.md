# 维护台账（MAINTENANCE）

按月巡查上游与同类项目：候选先入台账，收编须自有化落地并过基线复测。逐期追加，不改旧期。

## 2026-12-18 首期（上游水位 v1.23.0 / 672ae44 → v1.26.1 / f8457b0）

巡查面与结论：

1. 原上游 jakubkrehel/skills：收编后 22 个提交。实质变化三件——新增技能 viewport-audit、better-layout 收缩与换行规则、better-motion 图标交叉淡入适用面与 reduced-motion 代码配方；其余为文风收紧（f8457b0）、AGENTS 规约改 linter 加测试（ef043cc 起）、dependabot 自动合并。
2. 同类：anthropics/skills 的 frontend-design（先定方向再写码、反模板）与本仓定位互补但本地方已有同类覆盖，无新增实证缺口，不立候选；vercel-labs 的 web-design-guidelines 本地已装，不重复收。
3. 本地试用反馈：14 件与仓内正本逐字节一致，afk 与 upskill 未装入 custom-skills，口径未漂移；2026-11-26 全展示面优化曾实际使用本套技能，无误报记录在案。命中与误报尚无专门台账，本期起在本文件逐期记。

本期收编（已落地，plugin.json 1.0.0 → 1.1.0，custom-skills 同步）：

- better-layout「Say which children shrink」：固定件 flex-shrink: 0、文本件 min-width: 0、grid 轨道 minmax(0, 1fr)，含 spacing-and-adaptivity.md 配方与 scroll-margin 补充。来源上游 2dfc03c、ee62c73。
- better-motion：图标交叉淡入适用面扩到选中工具栏与加载/成功指示，transitions.md 补 Tailwind 与 Motion 的 reduced-motion 代码配方。来源上游 f8457b0 前后同批修订。

基线复测：frontmatter name 与目录、README 条目三处一致（16 件全过，description 未变）；收缩规则单一出处（只在 better-layout，其余技能无 min-width: 0 复述）；抽 better-layout 对真实界面试评审——指令与共识清单 .card h2 为 flex 行、.num 徽章无 flex-shrink: 0，长标题（如 item-26）可把徽章压扁，按 reporting.md 格式记为一条布局发现，输出格式合规。该界面本身不在本仓维护范围，只作试评审样本，未改。

候选（未收编，待拍板）：

- viewport-audit（上游 5ca76be 新增，https://github.com/jakubkrehel/skills/tree/main/skills/viewport-audit）：逐路由从 320px 到桌面扫宽度、修破损与别扭处、存标注前后截图到桌面，用户点名触发。证据：上游多次试跑迭代（7fa86ec、f8acb46）、overflow sweep 与 regression test（4f80445）。适配点：正对本方手机到桌面一屏全显与响应式验收；但收编意味着本地启用子集 14 → 15、且它会写截图到桌面，属使用口径变更，待用户拍板后再自有化落地与复测。
- scripts/lint.mjs 加 lint.test.mjs（上游 ef043cc）：把 AGENTS.md 散文规约改成可执行 linter 与测试。证据：上游 CI 已启用（.github/workflows/lint.yml）。适配点：本仓 AGENTS.md 仍是散文规约，linter 可防 description 与 README 漂移、规则重复；但引入 Node 脚本与 CI 属仓结构变更，待拍板。

未收：上游文风收紧批（f8457b0 触及几乎全部技能文件）只作情报，不跟随逐字同步；本仓技能正文保持收编时措辞，仅吸收上述实质规则。

## 2026-12-18 候选收编（用户拍板两件都收）

- viewport-audit：自有化落地 skills/viewport-audit/（SKILL.md 与 browsers/checks/no-browser/regression-test/reporting 参考文件、measure.js、sweep.mjs、agents/openai.yaml），源自上游 5ca76be、f8457b0 水位；无推广内容，许可证与致谢见 CREDITS.md。装入 ~/workspace/custom-skills/viewport-audit，本地启用子集 14 → 15；afk 与 upskill 仍只存仓不装。AGENTS.md 补 user-invoked 名单与理由、规则归属表一行；README 补中文条目（frontmatter description 英文原文，措辞对应）。
- scripts/lint.mjs 加 lint.test.mjs：源自上游 ef043cc，落仓 scripts/。按本仓口径适配三处：插件名校验改 angela-interface-skills；README 行校验改中文条目格式（只查行存在，description 措辞人工对应）；对应测试用例同步改。本仓无 CI，未新建对外发布，本地可跑。
- plugin.json 1.1.0 → 1.2.0。
- 基线复测：node scripts/lint.mjs 过（lint: ok，含目录/frontmatter name/display_name 三处一致、README 行齐、规则单一出处与链接检查，17 件技能全过）；node --test scripts/lint.test.mjs 17/17 过；custom-skills 与仓内 viewport-audit 逐文件 diff 一致，启用计数实测 15。抽 viewport-audit 对真实界面试评审：已安装工具清单.html 无宽度断点、含 width:1080px 容器，按技能口径这只是去 320px 看的理由、不是 finding，报告格式照 reporting.md 记为待扫项，未改该界面。

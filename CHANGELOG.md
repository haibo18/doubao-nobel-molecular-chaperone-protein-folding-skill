# Changelog / 变更记录

All notable changes to this topic repository are documented here.
本课题仓库的所有重要变更均记录于此。

## 0.1.0 — 2026-12-06 (Asia/Shanghai)

### Added / 新增

- Initial public repository for the molecular chaperone-mediated protein folding topic (Hsp70/DnaK and GroEL–GroES chaperonin machinery).
  分子伴侣介导的蛋白折叠课题（Hsp70/DnaK 与 GroEL–GroES 伴侣素机器）的初始公开仓库。
- Bilingual README: README.md (Chinese) and README.en.md (English), section-aligned.
  中英双语 README，章节逐条对齐。
- Lean 4 open-proposition stub: Topic.lean under namespace NobelDaily.
  Lean 4 开放命题 stub：namespace NobelDaily 下的 Topic.lean。
- Lean toolchain and Lake configuration: lean-toolchain (leanprover/lean4:v4.37.0-rc1), lakefile.toml with defaultTargets and lean_lib named NobelDaily.
  Lean 工具链与 Lake 配置：lean-toolchain 固定 v4.37.0-rc1，lakefile.toml 的 defaultTargets 与 lean_lib 名为 NobelDaily。

### Notes / 说明

- The `sorry` in Topic.lean marks an open goal; it is not a completed proof and is not verified against Mathlib in the cloud runtime.
  Topic.lean 中的 sorry 标记开放目标，不是已完成证明，且未在云端对照 Mathlib 编译验证。
- License: Apache-2.0.
  许可：Apache-2.0。

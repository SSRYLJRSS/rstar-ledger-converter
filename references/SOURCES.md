# 来源与许可（SOURCES）

本包由仓库 `scripts/package_import_skill.py` 从以下源文件确定性生成：

- `SKILL.md` ← 主仓 `skills/rstar-ledger-converter/` 的 Skill 正文源文件（按包内路径改写相对链接）
- `references/format-spec.md` ← `skills/rstar-ledger-converter/references/format-spec.md`
- `VERSION` ← `skills/rstar-ledger-converter/VERSION`
- `QUICKSTART.md` ← `docs/skills/quick-start.md`（按包内路径或仓库地址改写相对链接）
- `LICENSE` ← 仓库根 `LICENSE`（逐字节原样复制，MITNC-1.0）
- `README.md` ← 打包器生成的纯文档导航

格式语义以仓库冻结规范 `docs/import/standard-ledger-v1.md`、`standard-ledger-v2.md`、`ledger-package-v1.md`、`rstar-account-init-v1.md` 与 Rust 导入实现为准；本包只携带便于 Agent 阅读的精简说明。

`SHA256SUMS` 覆盖包内除自身外的全部文件（格式 `<sha256>  <path>`）；可在包根运行 `sha256sum -c SHA256SUMS` 校验。

## SkillHub 变体

本目录由 `scripts/package_skillhub.py` 在发布包副本上生成：仅在此副本的 `SKILL.md` frontmatter 注入 `slug`/`version`/`displayName`/`summary`/`license`/`homepage`/`tags`（仓库源说明文件不含平台字段），并按最终内容重算 `SHA256SUMS`。

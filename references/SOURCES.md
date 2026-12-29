# 来源与校验和（SOURCES）

本文件由仓库 `scripts/package_import_skill.py` 生成；不修改任何规范、示例或向量字节。

- `references/standard-ledger-v1.md` ← `docs/import/standard-ledger-v1.md`（逐字节一致，固定 LF）
- `references/standard-ledger-v1.sha256` ← `docs/import/standard-ledger-v1.sha256`（SHA-256 `6776d8b669deb7ba533a8be4fe1dd5de90b055b09524a3097866927e789ef1bc`）
- `references/photo-package-v1.md` ← `docs/import/photo-package-v1.md`（逐字节一致，固定 LF）
- `references/photo-package-v1.sha256` ← `docs/import/photo-package-v1.sha256`（SHA-256 `86531657fa95d7fc62b98f65890a256d9b3d5a796602037d2a796d041ebfa4d7`）
- `references/photo-package-v2.md` ← `docs/import/photo-package-v2.md`（逐字节一致，固定 LF）
- `references/photo-package-v2.sha256` ← `docs/import/photo-package-v2.sha256`（SHA-256 `d79d0164d54d4c2ec85bda29857a7072fea4354a89bd28d6548db08fee4a1387`）
- `references/standard-ledger-v2.md` ← `docs/import/standard-ledger-v2.md`（逐字节一致，固定 LF）
- `references/standard-ledger-v2.sha256` ← `docs/import/standard-ledger-v2.sha256`（SHA-256 `1ed8930ea0682a9993068479d77de53548f69adf10ee7559b1ec2d09e117d900`）
- `references/ledger-package-v1.md` ← `docs/import/ledger-package-v1.md`（逐字节一致，固定 LF）
- `references/ledger-package-v1.sha256` ← `docs/import/ledger-package-v1.sha256`（SHA-256 `b6f826a974d3ddfa8685af97ceb623932e0bf75c813d61fc4939fc807d842685`）
- `references/rstar-account-init-v1.md` ← `docs/import/rstar-account-init-v1.md`（逐字节一致，非冻结账户初始化包规范）
- `references/source-mappings.md` ← `skills/rstar-ledger-converter/references/source-mappings.md`
- `references/photo-workflow.md` ← `skills/rstar-ledger-converter/references/photo-workflow.md`（指向仓库源 Skill 说明的链接改写为包内 `../SKILL.md`）
- `references/book-context-v1.md` ← `skills/rstar-ledger-converter/references/book-context-v1.md`
- `references/onboarding.md` ← `skills/rstar-ledger-converter/references/onboarding.md`
- `references/troubleshooting.md` ← `skills/rstar-ledger-converter/references/troubleshooting.md`
- `references/beginner-guide.md` ← `skills/rstar-ledger-converter/references/beginner-guide.md`（纯文本小白教程）
- `references/third-party-headers/` ← `skills/rstar-ledger-converter/references/third-party-headers/`（8 类第三方逐表头说明）
- `examples/` ← `skills/rstar-ledger-converter/examples/`（100% 合成数据；含 `legacy-fixtures/` 与 `third-party-synthetic/`）
- `templates/` ← `skills/rstar-ledger-converter/templates/`（100% 合成数据；含 `book-context.v1.json` 与 `rstar-account-init-v1.csv`）
- `test-vectors/` ← `skills/rstar-ledger-converter/test-vectors/`（100% 合成数据；含 v1/v2、photo、account-init、legacy/mapping/third-party 向量）
- `scripts/` ← `skills/rstar-ledger-converter/scripts/`（Python 3.8+ 纯标准库，零联网；含 v1/v2 校验、统一账单包制作/校验、safe_convert 新旧命令、账户初始化包校验、h1 导入键助手、固定 legacy 适配器、严格 context 向导与合成二进制示例物化脚本）
- `SKILL.md` ← `skills/rstar-ledger-converter/` 的仓库源 Skill 说明（打包时改名为包内入口 `SKILL.md`）
- `VERSION` ← `skills/rstar-ledger-converter/VERSION`
- `LICENSE` ← 仓库根 `LICENSE`（逐字节原样复制，MITNC-1.0）
- `QUICKSTART.md` ← `docs/skills/quick-start.md`（仅改写相对链接为包内路径或仓库地址）
- `README.md`（由打包器生成的包内导航）

`SHA256SUMS` 覆盖包内除自身外的全部文件（格式 `<sha256>  <path>`）；可在包根运行 `sha256sum -c SHA256SUMS` 校验。

## SkillHub 变体

本目录由 `scripts/package_skillhub.py` 在发布包副本上生成：仅在此副本的 `SKILL.md` frontmatter 注入 `slug`/`version`/`displayName`/`summary`/`license`/`homepage`/`tags`（仓库源说明文件不含平台字段），并按最终内容重算 `SHA256SUMS`。

# Portal 提交材料：GenVM v0.4 迁移教程（2026-12-25 备，未提交）

## 建议投递类别
- 首选：Educational Content（社区贡献，10–1,000 CP）——教程类内容，含可验证 tx 证据。
- 备选：开发者里程碑（20–500 BP）——若表单要求里程碑证明，用同一材料。
- 注意：不要投 Intelligent Contracts 类别，那是合约本身（已待审，见下）。

## 标题
GenVM v0.4 Migration Guide: Fixing Silent FinishedWithError Deployments on Bradbury

## 描述（英文，≤1000 字符）
A field guide from a real failed night: my RubricOracle and SemanticTally deployments to Bradbury kept ending in FinishedWithError with no code and no stderr. The cause was not budget, class naming, or contract logic — Bradbury runs GenVM v0.4 while my files pinned the old v0.2 SDK in the Depends header. The tutorial walks through the symptom, the minimal-contract test that isolates the header, the six mechanical changes (v0.4.0 line, Depends hash, imports, gl.contract.Contract, gl.storage.TreeMap/@gl.storage.allow, run_nondet rename), and three-step verification on Clarke then Bradbury with transaction hashes. Both contracts now run on Bradbury: RubricOracle 0x5aA9fa512e64E9FcbE426b577A8435a128f51983, SemanticTally 0x48fb27a25Da5f4Bf2dca5E5C85Ad8F11dc78d6ea. Ends with a pre-deploy checklist for other builders.

## 证明链接清单
- 教程全文：TUTORIAL.md（提交前需 Shu 决定发布位置：GitHub 仓库 README/文件、X 长帖或文章平台；Portal 证明优先 github-repo 或 studio-contract 格式 URL，explorer 链接单独不行）
- 源码仓库：https://github.com/0xbugx2/rubric-oracle 、https://github.com/0xbugx2/semantic-tally
- Bradbury 合约：RubricOracle 0x5aA9fa512e64E9FcbE426b577A8435a128f51983（tx 0xba698942033d4da4d4cb08bed0305e9924bf1f7726fd319c194a21f1cb35e453）；SemanticTally 0x48fb27a25Da5f4Bf2dca5E5C85Ad8F11dc78d6ea（tx 0xa6db4b2b37b9dbc0a7b7ac3905e94ec0ac5477e84ea68eb1fb25bfd8b7d402d4）
- 失败证据 tx（教程内引用）：0x8105e2c9a87fdc143c883e35964c3c19a45383d94f98bc188ec587bf9f1d2377、0x9b91aecfcc27f717d2fe81a5ea670f2041b31878238618efe06f472857851f1a

## 与待审 IC 提交的区别（防重复说明，必要时写进提交备注）
- 待审的 RubricOracle / SemanticTally Intelligent Contracts 提交（2026-12-21）评的是合约本身的设计与实现。
- 本提交是教育内容：迁移过程、故障诊断方法和检查清单，交付物是教程，不是合约。合约地址仅作可验证证据引用。
- SemanticTally Projects 已通过 120 点，与本教程无关。

## 提交前待 Shu 决定
1. 教程发布位置（建议：推到 rubric-oracle 仓库 docs/ 或新建仓库，再用 github-repo URL 作证明；或发 X 长帖用帖子链接）。
2. 投 Educational Content 还是开发者里程碑。
3. 提交动作在 Portal 登录会话完成，钱包/签名步骤 Shu 本人确认。

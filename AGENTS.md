# ledger — agent context

> **属于多 repo 产品的一部分。** 产品级上下文（愿景、repo 地图、目标架构、决策）在枢纽 repo
> **about-me**：https://github.com/HelloJocelyn/about-me.git
> 本地通常位于 `../about-me/ai-context/`（先读 `README.md`、`REPOS.md`）；不在本地就 clone 它或运行其 `scripts/bootstrap-workspace.sh`。
>
> 本 repo 的角色：个人记账与资金分析（LedgerX），含认证、量化/市场分析等子模块；对应产品的个人账单管理 / 理财状态管理模块。
>
> 不要在这里重复产品级信息；这里只写本 repo 特有的约定。

## 本 repo 特有约定
- `auth/` 是全产品共用的统一认证服务（独立部署），修改时避免与账本业务耦合。
- （待补充：如何运行、目录结构、注意事项。现有摘要见 about-me/ai-context/repos/ledger.md）

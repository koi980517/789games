# 【789games】邀请好友 · 31 天首存绑定关系

被邀请人注册后 31 天内首存 → 关系锁定；未充值 → 第 32 天自动解除。现有逻辑不变，邀请关系表新增「待定 / 锁定 / 解除」状态；5ji-wanghong 代理线豁免；解除用户进入「三级代理解除关系统计」。

| 资料 | 地址 |
|---|---|
| 原型 v1.0（在线） | https://koi980517.github.io/789games/invite-bind-31d/invite-bind-31d-prototype-v1.0.html |
| PRD v1.0（完整版） | https://claude.ai/artifact/GWjgSiECqNo4GvrcPAgojo |
| PRD 简版 | [docs/PRD.md](docs/PRD.md) |

原型页签：规则演示（拖动天数 / 首存日 / 代理线，看链条状态与 L1–L3 返利结算）· 玩家端（Invite Record、Remind、被邀请人提示）· 运营后台（注册明细、账户汇总、解除关系统计）· 改动对照。

示例数据，非线上配置；时间均为 GMT+8。

## 变更记录
| 日期 | 版本 | 变更 |
|---|---|---|
| 2026-12-01 | v1.0 | 首版：三状态、5ji-wanghong 豁免、解除专属统计、整条下级线停发、不换邀请人 |

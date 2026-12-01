# 【789games】登录送彩金活动（白名单）多任务并行 PRD v1.0（简版）

2026-12-01 · Koi ｜ 完整版：https://claude.ai/artifact/6JxQ9DSxGQ1ybRUdaJvJJb ｜ 原型：https://koi980517.github.io/789games/login-whitelist-multi/login-whitelist-multi-prototype-v1.0.html

## 1. 背景
现网同一时间只能有一个白名单登录送活动生效。改为可同时开启多个；同一账号在多个开启中的名单里，登录后每个活动各弹一次任务弹窗、各领一次。

前置问题（11-12 QA）：新建 `whitelistLoginReward/create` 500、编辑保存可能清空名单；H5 登录后无弹窗。需先修。

## 2. 规则（已定 12-01）
| 项目 | 规则 |
|---|---|
| 同时开启 | 不限个数，活动时间可重叠 |
| 资格 | 每个活动单独判断：开启 + 时间内（GMT+8）+ 在名单 + 满足本活动门槛 + 预算够 + 未领 |
| 同账号多名单 | **全部可领**，命中几个领几个 |
| 弹窗 | **获得几个奖励就连续弹几个**，不设上限；关一个弹下一个 |
| 领取次数 / 门槛 / 发放方式 | **按现有活动规则，不改**；去重按 activityId 区分 |
| 预算 / 流水 / 文案 | 各活动独立 |
| 活动关闭 / 过期 | 只影响自己；已弹未领点 Claim 返回 `This event has ended.`，不发奖 |

领取处理：校验 → activityId+userId 加锁 → 重新校验资格 → 扣本活动预算 → 写记录（唯一索引）+ 入账 + 稽核；requestId 幂等。

## 3. 前台
- 登录后拉任务数组，按「弹出顺序」升序（相同按开始时间），在队列 key `promo-login-whitelist` 位置串行弹出，弹完进入下一个 key。
- W1 手动领取弹窗（Claim）；W2 自动到账通知（OK，展示后不再弹）；W3 失败 toast。

## 4. 后台
| 位置 | 改动 |
|---|---|
| 列表 | 新增 名单人数、已领人数、弹出顺序（可编辑）、活动状态（进行中/未开始/已结束/预算用完/已关闭）；状态列为开关，即时生效；顶部提示当前进行中个数 |
| 开启确认 | 去掉单一开启拦截；开启前二次确认，列出其他进行中活动与名单重叠人数（按手机号去重，只提示不拦截） |
| 创建 / 编辑 | 字段沿用现网，新增「弹出顺序」；保存为开启时走同样的确认 |
| 统计 | 活动多选筛选；按活动汇总；新增「多活动领取人数」；明细加活动编号 / 名称 |
| 日志 | 开关、弹出顺序、新建、编辑，旧值 → 新值 |

## 5. 接口（草案）
| 方法 | 路径 | 说明 |
|---|---|---|
| GET | /api/activity/whitelistLoginReward/tasks | 返回可领任务数组（activityId、claimType、amount、popUpMessage、status） |
| POST | /api/activity/whitelistLoginReward/claim | activityId + requestId |
| POST | /api/activity/whitelistLoginReward/popupShown | activityId |
| POST | /api/admin/activity/whitelistLoginReward/overlap | 返回与各进行中活动的重叠人数 |

## 6. 验收要点
- 同时开 3 个活动保存 / 开关不报错；重叠人数与 CSV 比对一致
- 同时在 A、B（手动）C（自动）名单：按顺序弹 3 个，不叠加；到账 3 笔、稽核 3 条
- 连点 / 重试 / 多端同时领同一活动只到账 1 次
- 队列中途关闭 B：B 不再弹，已弹的 Claim 不发奖
- A 预算用完不影响 B；00:00:00 GMT+8 边界；H5 / PWA / iOS / Android 逐端

## 7. 待确认
1. 手动领取类关闭未领，下次登录是否再弹（默认再弹）
2. 触发时机：每次登录 / 每天首次
3. 现网「只能一个生效」的实现位置（后台 / 后端 / 前端）
4. 是否同步上 789bingo
5. 埋点通道

## 变更记录
| 日期 | 变更 |
|---|---|
| 2026-12-01 | v1.0；定：全部可领、获得几个连续弹几个、按现有活动规则 |

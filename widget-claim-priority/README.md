# 789games · 首页挂件可领取状态置顶 + 小红点 v1.0

首页右侧「JOIN NOW」挂件：玩家有可领取的奖励或次数时，对应挂件显示小红点并排到最前；领完后红点清除，恢复默认顺序。

- 原型：[widget-claim-priority-prototype-v1.0.html](https://koi980517.github.io/789games/widget-claim-priority/widget-claim-priority-prototype-v1.0.html)（单文件，GitHub 上点 Download raw file 可下载，浏览器直接打开）
- English prototype: [widget-claim-priority-prototype-v1.0-en.html](https://koi980517.github.io/789games/widget-claim-priority/widget-claim-priority-prototype-v1.0-en.html)
- Jira：GAM-1665（子任务 GAM-1666 后端、GAM-1667 H5 前端、GAM-1668 APP 前端、GAM-1669 H5 后台、GAM-1670 美术）
- Jira（789bingo）：BB789BINGO-8596（子任务 8597–8601）
- 页签：玩家端演示 / H5 后台说明页 / 现有挂件盘点 / 规则与待确认

| 默认顺序 | 挂件 | 可领取状态 |
|---|---|---|
| 1 | Cashback & Return（次日返水） | 有，本次新增红点 |
| 2 | Crown Rush（流水闯关） | 有，本次新增红点 |
| 3 | Egg Smash（砸金蛋） | 有 |
| 4 | Invite Now（邀请好友） | 暂按无处理，待确认 |
| 5 | Lucky Spin（老用户充值转盘） | 有 |
| 6 | 签到 / 白名单签到（二选一） | 有 |
| 7 | Free Spin（新用户转盘） | 有 |

排序：可领取的在前，按最近获得时间从近到远；时间相同按默认顺序；其余保持默认顺序。红点状态由 config 按玩家返回。后台只做只读说明页，不可配置。

2026-12-22 · Koi

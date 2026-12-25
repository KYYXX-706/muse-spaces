# 羊毛情报局

## 功能

免费福利情报站：监控 8 类（AI 会员、免费 API/Token、免费服务器、免费域名托管、正版软件授权、平台会员限免、Steam/Epic 免费游戏、隐藏优惠兑换码），每天三次定时搜刮、去重、下架过期；统计栏、S 级警报、搜索、分类/状态/评级筛选、倒计时、收藏、已领取标记。红金奶油网格风（设计例外）。

## 数据模型

条目：{id,title,category,level:S|A|B|C,status,url,deadline,claimed,favorite,foundAt}。示例条目为虚构占位。

## 动作清单（Actions）

listdeals, refreshdeals, toggleclaimed, togglefavorite

## 重建/运行

搜刮任务需自备信息源与去重规则（同福利改名合并）。

设计规范见 `../docs/design-system.md`。

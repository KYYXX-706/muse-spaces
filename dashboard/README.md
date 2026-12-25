# Muse 面板

## 功能

跟进事项汇总面板：每天清晨静默刷新快照（最多 10 件、“需要你”最多 5 件）；事项左划完成/删除带撤销；详情精简居中小窗；“传达”把请求发进各事项自己的对话并回执状态；天气卡与今日速览。

## 数据模型

快照：{updatedAt,items[{title,area,summary,detail,status,date,request,chatName}],upcoming[],todaySummary,weather}；传达请求：{requestId,title,status:pending|delivered|failed,chatId}。示例为虚构事项。

## 动作清单（Actions）

getpanel, relayrequest, relaystatus, replacepanelsnapshot, reportrelayresult, requestpanelsync, seedpanelifempty, syncpanelitem

## 重建/运行

刷新由定时任务整份替换快照；已解决事项移除且不加回。

设计规范见 `../docs/design-system.md`。

# 个人账本

## 功能

个人收支账本：按所属月、个人份额统计收入/净消费/结余；分类下钻、待核往来单列、流水筛选、月度复盘；新流水导入先预览去重再追加，重复行跳过不覆盖。规则：内部转账剔除、共同开销按份额计、月底预发收入归下月、押金单列资产。

## 数据模型

流水：{id,date,belongMonth,category,amount,shareRatio,personalAmount,source,status:confirmed|pending,note}；调整：{month,name,amount,reason}；结转：{name,amount,status:open|settled}。示例数据全部虚构。

## 动作清单（Actions）

addadjustment, addcarryover, getledger, importtransactions, listtransactions, previewimport, savedocument, savemonthmeta, seedhistorical, updatecarryover, updatetransaction

## 重建/运行

按动作清单实现；导入流程 previewimport → importtransactions。

设计规范见 `../docs/design-system.md`。

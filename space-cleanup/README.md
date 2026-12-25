# 空间清理

## 功能

盘点全部空间、项目/目标、对话、文件、定时任务与系统占用，生成清理清单；用户标记保留/已完成/待清理/不确定，照片展示真实缩略图可放大逐张标记；标记不删除，执行前逐项确认清单、红色确认后才提交执行，同一清单不重复提交；清单每天自动重新核对且保留标记。

## 数据模型

清单项：{id,kind:space|project|chat|file|cron|system,name,size,mark,protected}；照片：{id,thumbRef,mark}；提交快照：{snapshotId,items[],status}。

## 动作清单（Actions）

executecleanup, getcleanupdecisions, getinventory, getphotothumb, refreshinventory, resetmarks, saveinventory, setmarks, setphotomarks, syncphotosnow

## 重建/运行

删除动作必须经用户确认；受保护项不可标待清理。

设计规范见 `../docs/design-system.md`。

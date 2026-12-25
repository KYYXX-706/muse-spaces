# 教培

## 功能

周课表管理：固定周课、请假/单次调课、班课成员、学生学习情况备注；按自然月实际排课自动算周/月收入；学校课可整合进同一周表但不计收入与课时。电脑资料库：按学生分组的本地文件路径索引（可搜索、复制路径），为快照需定期再同步。

## 数据模型

课：{id,student,grade,subject,weekday,start,end,feePerLesson,notes}；例外：{lessonId,date,status:leave|rescheduled|normal,newStart,newEnd}；成员：{id,lessonId,name,notes}。示例数据全部虚构。

## 动作清单（Actions）

addlesson, deletelesson, deletemember, getdata, savemember, seedinitial, setexception, updatelesson

## 重建/运行

按动作清单实现；收入=当月实际开课节数×每节课时费（请假扣除、调课按实际时长）。

设计规范见 `../docs/design-system.md`。

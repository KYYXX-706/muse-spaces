# AI 数学识题课堂

## 功能

拍题/输入题目 → 识别为结构化 LessonSpec → 动态几何图形 + 教学白板演示。三通道识题：AI 识题（默认）、本地文字解析（离线）、可选 BYOK 多模态接口（默认关，key 只存浏览器）。图形引擎：自研 SVG + GeoGebra 官方嵌入双引擎，CDN 失败自动切换。解析前显示额度预估；多步详解开关默认关（省 token），关时只出识别结果、完整图形、答案与一句话结论。

## 数据模型

LessonSpec：{id,title,problem,steps[],objects[]（点/线/圆/函数及约束）,answer,conclusion}；识题请求：{id,status:pending|recognizing|done|failed,imageRef,note}。

## 动作清单（Actions）

create_lesson, delete_lesson, delete_lesson_image, delete_request, duplicate_lesson, get_lesson, list_lessons, list_pending_requests, list_requests, recognize_photo, recognize_text, relay_to_agent, save_request, submit_lesson, update_lesson

## 重建/运行

按动作清单实现 CRUD 与识题通道；示例见 example-data.json。

设计规范见 `../docs/design-system.md`。

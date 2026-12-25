# 天气

## 功能

城市天气：实况温度/体感、一句话预报、空气质量、逐小时降雨概率与雨量、7 天趋势、骑电瓶车结论。默认城市走彩云天气（需自备 token），第 4–7 天与定位/搜索地点走 Open-Meteo 并标注来源；打开超 30 分钟自动更新，手动刷新限频。

## 数据模型

天气快照：{city,updatedAt,current{temp,feelsLike,condition,aqi},hourly[{time,rainProb,rainMm}],daily[{date,high,low,condition}],rideVerdict,source}。

## 动作清单（Actions）

getplaceweather, getweather, refreshweather, savecaiyunweather, searchplaces

## 重建/运行

自备彩云 token 存服务端密钥；Open-Meteo 免 key。

设计规范见 `../docs/design-system.md`。

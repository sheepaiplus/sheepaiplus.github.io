# 模型数据更新日志 2026-12-29

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-28T23:01:10.643773+00:00
- 上一版本：2026-12-28
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing-2026-12-29.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：89d5c0027ba8ebddf5048c485f966bf4f60a53626b5ed31e3f2fec654aad57fc
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-29.html`

## 数据统计

- 模型数：280
- 有效分组：62
- 厂商数：23
- 调用端点数：194
- 计费类型：audio 3、basic 217、cache 20、image 6、step 34

## 变化摘要

- 新增模型：4
- 移除模型：7
- 字段变化模型：25
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：25

## 新增模型

doubao-seed-audio-1-5-261128, gemini-flash-latest, gemini-flash-lite-latest, seed-audio-1.0

## 移除模型

gpt-4o-mini-tts, jev-1.14.0, jev-1.16.0, o1, o1-2024-12-17, o3, o3-2025-04-16

## 校验与详细差异

完整字段变化见同目录下的 `changes.json`。

价格锚点：

```json
[
  {
    "name": "claude-opus-5",
    "base_input": 5.0,
    "aws_bedrock_1_input": 4.323564
  },
  {
    "name": "gpt-5.6-sol",
    "stage_1_input": 5.0,
    "stage_2_input": 10.0
  }
]
```

价格为模型广场估算值，最终以 Sheep AI Plus 实际扣费为准。

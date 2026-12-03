# 模型数据更新日志 2026-12-04

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-03T23:00:58.214916+00:00
- 上一版本：2026-12-03
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：21b63aec5ff32e0080248bcf44e8bd194028b6b3148093f81a175104a508a472
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-04.html`

## 数据统计

- 模型数：289
- 有效分组：65
- 厂商数：22
- 调用端点数：186
- 计费类型：audio 2、basic 227、cache 17、image 8、step 35

## 变化摘要

- 新增模型：8
- 移除模型：7
- 字段变化模型：18
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：18

## 新增模型

gpt-3.5-turbo, gpt-3.5-turbo-0125, gpt-4-turbo, gpt-4-turbo-2024-04-09, gpt-5-codex, gpt-chat-latest, grok-1.5-video, grok-imagine-image

## 移除模型

gemini-4-argon, gpt-5-pro, gpt-5-search-api, gpt-5-search-api-2025-10-14, gpt-5.2-pro, gpt-5.4-mini-2026-03-17, gpt-5.4-pro-2026-03-05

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

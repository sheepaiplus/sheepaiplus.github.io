# 模型数据更新日志 2026-12-15

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-14T23:01:31.836820+00:00
- 上一版本：2026-12-14
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing-2026-12-15.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：b4aa7e81e3e7b15778e9384adfe180a42fc869cd0ebdaff2393415ba47be1d93
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-15.html`

## 数据统计

- 模型数：283
- 有效分组：62
- 厂商数：24
- 调用端点数：187
- 计费类型：audio 3、basic 221、cache 17、image 7、step 35

## 变化摘要

- 新增模型：2
- 移除模型：6
- 字段变化模型：3
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：3

## 新增模型

kling-image-v4, kling-image-v4-long

## 移除模型

gemini-4-argon, gpt-5-2025-08-07, gpt-5-mini, gpt-5-mini-2025-08-07, gpt-5-nano, gpt-5-nano-2025-08-07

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

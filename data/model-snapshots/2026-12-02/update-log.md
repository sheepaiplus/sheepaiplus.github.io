# 模型数据更新日志 2026-12-02

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-01T23:01:21.053352+00:00
- 上一版本：2026-12-01
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：4fc4b77a48967c853bd1acb5c9471436c08d44b8bcb0effef804cf7341a2f0c6
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-02.html`

## 数据统计

- 模型数：295
- 有效分组：65
- 厂商数：22
- 调用端点数：186
- 计费类型：audio 2、basic 232、cache 17、image 8、step 36

## 变化摘要

- 新增模型：0
- 移除模型：7
- 字段变化模型：24
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：23
- `supported_endpoint_types`：1

## 移除模型

aigc-image-kling, claude-opus-4-1-20250805, claude-sonnet-4-5-20250929, gemini-2.5-flash, grok-4-20-non-reasoning, grok-4-20-reasoning, llama-3.3-70b-instruct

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

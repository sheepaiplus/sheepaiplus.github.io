# 模型数据更新日志 2027-01-01

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-31T23:00:34.646110+00:00
- 上一版本：2026-12-31
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：af5fe2fa60b2da1d920cd2df0279854d526345760b260648d5c05e8878081ef9
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2027-01-01.html`

## 数据统计

- 模型数：282
- 有效分组：62
- 厂商数：23
- 调用端点数：194
- 计费类型：audio 3、basic 219、cache 19、image 6、step 35

## 变化摘要

- 新增模型：3
- 移除模型：0
- 字段变化模型：12
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：9
- `model_ratio`：3

## 新增模型

gpt-5.3-codex, gpt-5.5-pro, kling-3.0-turbo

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

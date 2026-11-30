# 模型数据更新日志 2026-12-01

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-11-30T23:03:35.455254+00:00
- 上一版本：2026-11-29
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：61595af19cb4b75e859678489189dc802e9a7e4c94fa9003462cdfa76076e2ca
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-01.html`

## 数据统计

- 模型数：302
- 有效分组：65
- 厂商数：22
- 调用端点数：186
- 计费类型：audio 2、basic 235、cache 19、image 8、step 38

## 变化摘要

- 新增模型：0
- 移除模型：15
- 字段变化模型：26
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：23
- `model_price`：2
- `model_ratio`：2

## 移除模型

doubao-seed-1-6-251015, doubao-seed-1-6-flash-250828, doubao-seed-1-6-thinking-250615, doubao-seed-1-6-thinking-250715, doubao-seed-1-6-vision-250815, doubao-seed-2-0-mini-260215, doubao-seed-2-0-mini-260428, gpt-3.5-turbo-1106, gpt-5-chat-latest, gpt-5.1-chat-latest, gpt-5.1-codex, gpt-5.2-chat-latest, gpt-oss-120b, mimo-v2.5, mimo-v2.5-pro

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

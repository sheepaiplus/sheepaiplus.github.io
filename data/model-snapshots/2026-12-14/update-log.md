# 模型数据更新日志 2026-12-14

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-13T23:01:31.179486+00:00
- 上一版本：2026-12-10
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：35aa095d698ea38bf3c59b3f88fbf3387eb097d243e283054bb36e8340ab30a4
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-14.html`

## 数据统计

- 模型数：287
- 有效分组：62
- 厂商数：24
- 调用端点数：187
- 计费类型：audio 3、basic 225、cache 17、image 7、step 35

## 变化摘要

- 新增模型：8
- 移除模型：4
- 字段变化模型：23
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：23
- `supported_endpoint_types`：1

## 新增模型

gpt-3.5-turbo, gpt-3.5-turbo-0125, gpt-4-turbo-2024-04-09, gpt-5-codex, gpt-6.3-astra, gpt-chat-latest, magi-2, o4-mini-2025-04-16

## 移除模型

gpt-5, veo_3_1, veo_3_1-components, veo_3_1-fast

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

# 模型数据更新日志 2026-12-30

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-29T23:00:35.664430+00:00
- 上一版本：2026-12-29
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing-2026-12-30.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：98b18f7e1611cd8b1637078639278de05445903408669dc72ad6eee513949f1e
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-30.html`

## 数据统计

- 模型数：280
- 有效分组：62
- 厂商数：23
- 调用端点数：194
- 计费类型：audio 3、basic 218、cache 19、image 6、step 34

## 变化摘要

- 新增模型：1
- 移除模型：1
- 字段变化模型：9
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：9

## 新增模型

qwen-audio-3.1-asr-flash

## 移除模型

claude-opus-4-5-20251101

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

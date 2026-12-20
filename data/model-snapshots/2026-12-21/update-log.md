# 模型数据更新日志 2026-12-21

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-20T23:00:47.873119+00:00
- 上一版本：2026-12-20
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing-2026-12-21.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：a011f4c3f4a5efcce6298b1991893365c2b3a2baf4cbf7dacf048e2af005ec67
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-21.html`

## 数据统计

- 模型数：274
- 有效分组：62
- 厂商数：24
- 调用端点数：189
- 计费类型：audio 3、basic 214、cache 17、image 6、step 34

## 变化摘要

- 新增模型：6
- 移除模型：0
- 字段变化模型：8
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：4
- `supported_endpoint_types`：4

## 新增模型

qwen3.5-122b-a10b, qwen3.5-27b, qwen3.5-35b-a3b, qwen3.5-397b-a17b, qwen3.5-plus, qwen3.5-plus-2026-02-15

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

# 模型数据更新日志 2026-12-19

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-18T23:01:06.026413+00:00
- 上一版本：2026-12-18
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing-2026-12-19.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：51d055474ef1e971e368e16c2a3676f87f2700c93756bf8340c875613978b889
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-19.html`

## 数据统计

- 模型数：276
- 有效分组：62
- 厂商数：24
- 调用端点数：189
- 计费类型：audio 3、basic 216、cache 17、image 6、step 34

## 变化摘要

- 新增模型：0
- 移除模型：3
- 字段变化模型：23
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：20
- `supported_endpoint_types`：3

## 移除模型

gpt-5.5-pro, mj_describe, mj_fast_variation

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

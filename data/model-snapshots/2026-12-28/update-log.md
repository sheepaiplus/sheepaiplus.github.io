# 模型数据更新日志 2026-12-28

> 维护者记录：保存数据来源、校验信息和归档位置，不作为面向用户的公告。

## 版本与来源

- 生成时间（UTC）：2026-12-27T23:01:29.573229+00:00
- 上一版本：2026-12-24
- 数据源：https://sheepaiplus.top/api/pricing
- 源文件：pricing-2026-12-28.json
- 原始响应：raw.json.gz
- 原始数据 SHA-256：05c42dfc8d48f9fb5a941d73046dfc7c35ff06e781310695d8d028106aeb94a2
- 清洗快照：`cleaned.json`
- 机器差异：`changes.json`
- 用户公告：`announcements/models-update-2026-12-28.html`

## 数据统计

- 模型数：283
- 有效分组：62
- 厂商数：24
- 调用端点数：191
- 计费类型：audio 3、basic 220、cache 20、image 6、step 34

## 变化摘要

- 新增模型：8
- 移除模型：3
- 字段变化模型：23
- 分组倍率变化：0

## 字段变化分布

- `enable_groups`：23

## 新增模型

doubao-seedance-2-6-flash-261215, gpt-4.1-2025-04-14, gpt-4.1-nano-2025-04-14, hy4.1-flash, kimi-k3.2-flash, kling-image, kling-video-v4.5-preview, omni-1.2-flash

## 移除模型

gpt-5.2-codex, gpt-5.3-codex, jev-1.13.0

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

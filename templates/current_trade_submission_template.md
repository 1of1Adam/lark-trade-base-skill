# Current Trade Submission Template

适用对象：当前这张 `A股价格行为交易系统 v1 Demo 2026Q1` 的 `交易表`

## 1. 已核对可用命令

- `lark-cli base +field-list`
- `lark-cli base +record-get`
- `lark-cli base +record-list`
- `lark-cli base +record-upsert`
- `lark-cli base +record-upload-attachment`
- `lark-cli api POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/search`

## 2. 允许上传的字段

| 字段名 | 类型 | 开仓时 | 平仓时 | 备注 |
|---|---|---|---|---|
| `交易标题` | text | 必填 | 不改 | 固定格式：`MM-DD 股票名称` |
| `股票代码` | text | 必填 | 不改 | 如 `600519` |
| `股票名称` | text | 必填 | 不改 | 如 `贵州茅台` |
| `策略分组` | select | 必填 | 通常不改 | 当前只允许 3 个选项 |
| `策略` | link | 可选 | 可选 | 只有拿到 `策略库` 的 `record_id` 时才写 |
| `状态` | select | 必填 | 必填 | 开仓写 `持仓中`，平仓写 `已结束` |
| `开仓时间` | datetime | 必填 | 不改 | `YYYY-MM-DD HH:mm` |
| `开仓价格` | number | 必填 | 不改 | 两位小数 |
| `止损价` | number | 必填 | 可改 | 两位小数 |
| `目标价` | number | 必填 | 可改 | 两位小数 |
| `投入金额` | number/currency | 必填 | 可改 | 人民币 |
| `入场逻辑` | text | 必填 | 可补 | 开仓理由 |
| `持仓过程摘要` | text | 可选 | 建议补 | 持仓过程说明 |
| `复盘一句话` | text | 可选 | 建议补 | 平仓后最好写 |
| `平仓时间` | datetime | 留空 | 必填 | `YYYY-MM-DD HH:mm` |
| `平仓价格` | number | 留空 | 必填 | 两位小数 |
| `出场原因` | select | 留空 | 必填 | 必须匹配现有选项 |
| `入场图` | attachment | 单独上传 | 不改 | 不进 `+record-upsert` JSON |
| `出场图` | attachment | 留空 | 单独上传 | 不进 `+record-upsert` JSON |

## 3. 不允许上传的字段

以下字段全部为自动计算，禁止写入：

- `盈亏比`
- `净收益额`
- `收益率`
- `单笔风险金额`
- `计划盈亏比`
- `持仓天数`
- `盈利额`
- `亏损额`
- `交易结果标签`
- `最近20标记`
- `买卖股数`
- `胜负值`

## 4. 当前允许的选项值

### `策略分组`

- `突破加跟随`
- `两段式回调到EMA20`
- `高量顶入场 / 高量底出场`

### `状态`

- `持仓中`
- `已结束`

### `出场原因`

- `移动止盈`
- `触发止损`
- `冲高减仓后离场`
- `跌破关键位`
- `尾盘纪律离场`

## 5. 开仓安全模板

这个 JSON 可以直接作为 `+record-upsert --json` 的基础模板：

```json
{
  "交易标题": "03-29 贵州茅台",
  "股票代码": "600519",
  "股票名称": "贵州茅台",
  "策略分组": "突破加跟随",
  "状态": "持仓中",
  "开仓时间": "2026-03-29 09:35",
  "开仓价格": 1688.0,
  "止损价": 1649.0,
  "目标价": 1768.0,
  "投入金额": 120000.0,
  "入场逻辑": "放量突破后回踩承接，按计划介入。",
  "持仓过程摘要": "首笔录入，可先简写；后续有变化再补。",
  "复盘一句话": ""
}
```

## 6. 平仓更新模板

当你已经拿到 `record_id` 时，只更新这些字段：

```json
{
  "状态": "已结束",
  "平仓时间": "2026-04-02 14:46",
  "平仓价格": 1769.0,
  "出场原因": "移动止盈",
  "持仓过程摘要": "盘中冲高后分时承接走弱，按计划锁定利润。",
  "复盘一句话": "执行基本到位，下一次可以更早减仓。"
}
```

## 7. 全量可写字段模板

这是“全量字段口径”的展示模板，不是直接原样提交的 JSON。  
真实提交时，删掉你没有值的字段，再发给 `+record-upsert`。

```jsonc
{
  "交易标题": "03-29 贵州茅台",
  "股票代码": "600519",
  "股票名称": "贵州茅台",
  "策略分组": "突破加跟随",
  "策略": [{ "id": "rec_strategy_id" }], // 可选
  "状态": "持仓中",
  "开仓时间": "2026-03-29 09:35",
  "开仓价格": 1688.0,
  "止损价": 1649.0,
  "目标价": 1768.0,
  "投入金额": 120000.0,
  "入场逻辑": "放量突破后回踩承接，按计划介入。",
  "持仓过程摘要": "首笔录入，可先简写；后续有变化再补。",
  "复盘一句话": "",
  "平仓时间": "2026-04-02 14:46",
  "平仓价格": 1769.0,
  "出场原因": "移动止盈"
}
```

## 8. 附件上传模板

### 入场图

```bash
lark-cli base +record-upload-attachment \
  --base-token <base_token> \
  --table-id <table_id> \
  --record-id <record_id> \
  --field-id "入场图" \
  --file /absolute/path/to/entry.png
```

### 出场图

```bash
lark-cli base +record-upload-attachment \
  --base-token <base_token> \
  --table-id <table_id> \
  --record-id <record_id> \
  --field-id "出场图" \
  --file /absolute/path/to/exit.png
```

## 9. 查重模板

当前表没有 `外部唯一键`。  
如果没有 `record_id`，先用下面这组键查：

- `交易标题`
- `股票代码`
- `开仓时间`
- 必要时补 `状态 = 持仓中`

对应示例见：

- [canonical_trade_record.json](/Users/adampeng/knowledge/lark-base-stock-automation/templates/canonical_trade_record.json)
- [raw_search_by_unique_key.json](/Users/adampeng/knowledge/lark-base-stock-automation/templates/raw_search_by_unique_key.json)

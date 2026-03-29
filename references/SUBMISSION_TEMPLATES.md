# 交易复盘系统 — 写入模板

> 基于 Base `WTS1bOPbQaiwRPsdZVeckP7FnNd` 的实际字段结构
> 最后更新：2026-03-29
> 字段名来源：`lark-cli base +field-list` 实际返回值

---

## 1. 字段分类总览

### 1.1 交易表 (`tbl6iXqOu13iyzAl`) — 31 字段

| 字段名 | field_id | 类型 | 可写 | 值格式 |
|--------|----------|------|------|--------|
| 交易标题 | fld4kgr9H7 | text | ✅ | `"01-05 金山办公"` |
| 股票代码 | fldVDECP5l | text | ✅ | `"688111"` |
| 股票名称 | fldTvROX0n | text | ✅ | `"金山办公"` |
| 开仓价格 | fldbTWxtne | number(2) | ✅ | `235.47` |
| 平仓价格 | fldQjClCYz | number(2) | ✅ | `251.31` |
| 止损价 | fld4RHOF0F | number(2) | ✅ | `223.84` |
| 目标价 | fldOj6BJ5l | number(2) | ✅ | `263.49` |
| 投入金额 | fldElupEox | currency(CNY,2) | ✅ | `70468.76` |
| 开仓时间 | fldgfxCmpG | datetime | ✅ | `"2026-01-05 10:24"` |
| 平仓时间 | fldn2uAX9b | datetime | ✅ | `"2026-01-12 14:42"` |
| 状态 | fldrhPtuGB | select(单选) | ✅ | `"持仓中"` / `"已结束"` |
| 策略分组 | flduqut93m | select(单选) | ✅ | `"突破加跟随"` / `"两段式回调到EMA20"` / `"高量顶入场 / 高量底出场"` |
| 出场原因 | fldv8vKREj | select(单选) | ✅ | `"移动止盈"` / `"冲高减仓后离场"` / `"触发止损"` / `"跌破关键位"` / `"尾盘纪律离场"` |
| 策略 | fldppvRpCY | link | ✅ | `[{"id":"recvffbUahQ8xs"}]` |
| 入场逻辑 | fldGkW3CKJ | text | ✅ | `"突破平台后放量..."` |
| 持仓过程摘要 | fldBZWiHTn | text | ✅ | `"开仓后承接良好..."` |
| 复盘一句话 | fldaeJivd8 | text | ✅ | `"按预案执行..."` |
| 入场图 | fldkOmZbWe | attachment | 📎 | 用 `+record-upload-attachment` |
| 出场图 | fldnjP4dzn | attachment | 📎 | 用 `+record-upload-attachment` |
| 净收益额 | fldw77ijIs | formula | ❌ | 自动：投入×(平仓价-开仓价)/开仓价 |
| 盈利额 | fldjeO6qDA | formula | ❌ | 自动：max(0, 净收益额) |
| 亏损额 | flddzD8Ake | formula | ❌ | 自动：max(0, -净收益额) |
| 盈亏比 | fldh3NSdTD | formula | ❌ | 自动：净收益额/单笔风险金额 (R-Multiple) |
| 收益率 | fldZkw5GgW | formula | ❌ | 自动 |
| 计划盈亏比 | fldCuyZ8cu | formula | ❌ | 自动：(目标价-开仓价)/(开仓价-止损价) |
| 单笔风险金额 | fldNuGRV13 | formula | ❌ | 自动 |
| 持仓天数 | fldXDsOYXm | formula | ❌ | 自动 |
| 交易结果标签 | fldPChA4Y4 | formula | ❌ | 自动："持仓中"/"盈利"/"亏损"/"保本" |
| 买卖股数 | fldHLP8GbU | formula | ❌ | 自动：ROUND(投入金额/开仓价格) |
| 最近20标记 | fldnyCcBMh | formula | ❌ | 自动：RANK<=20 |
| 胜负值 | fld6WbtaKR | formula | ❌ | 自动：0/1 |

### 1.2 策略库 (`tblS0Jy7Fc5RODkk`) — 14 字段

| 字段名 | field_id | 类型 | 可写 | 值格式 |
|--------|----------|------|------|--------|
| 策略名称 | fldAqdLus2 | text | ✅ | `"突破加跟随"` |
| 策略分组 | fldAdx74hW | select(单选) | ✅ | `"突破加跟随"` |
| 入场条件 | fldr7LEX96 | text | ✅ | `"平台突破后..."` |
| 出场条件 | fldEL58Yf8 | text | ✅ | `"先兑现一部分..."` |
| 仓位原则 | fldTLQW5p7 | text | ✅ | `"首次确认50%-60%..."` |
| 适用场景 | fldWxP7er1 | text | ✅ | `"主升段最强..."` |
| 代表形态图 | fldlHuYYKQ | attachment | 📎 | 用 `+record-upload-attachment` |
| 日期 | fldOHMsbJw | datetime | ✅ | `"2026-03-29 10:00"` |
| 总交易数 | fldpzaWSCD | formula | ❌ | 自动 |
| 胜率 | fldWGW8mVl | formula | ❌ | 自动 |
| 平均盈亏比 | fldE7owkVC | formula | ❌ | 自动：Avg Win / Avg Loss |
| 盈利因子 | fldgTbMNFj | formula | ❌ | 自动：ROUND(总盈利/总亏损, 2) |
| 总盈亏 | fldv3tzean | formula | ❌ | 自动 |
| 平均收益率 | fldJjMFH0h | formula | ❌ | 自动 |

### 1.3 账户权益日表 (`tblBp3YZhdBPYuHF`) — 15 字段（全部可写）

| 字段名 | field_id | 类型 | 值格式 |
|--------|----------|------|--------|
| 日期 | fldP6W56DH | datetime | `"2026-03-29 09:00"` |
| 日期结束 | fldYtGvebo | datetime | `"2026-03-29 18:00"` |
| 日期标签 | fldRGzWEjA | text | `"2026-03-29"` |
| 日盈亏标题 | fldxkzy8UV | text | `"+4740 1胜0负"` |
| 当日交易数 | fldvkYBCLZ | number(0) | `1` |
| 当日胜笔数 | fldil25E0H | number(0) | `1` |
| 当日亏笔数 | fldPXgDzE6 | number(0) | `0` |
| 当日已实现盈亏 | fld4IGy8qg | currency(CNY,2) | `4740.41` |
| 累计已实现盈亏 | fldUrFssxZ | currency(CNY,2) | `54657.75` |
| 累计权益 | fldzFnXlz6 | currency(CNY,2) | `554657.75` |
| 回撤 | fld2bRJfP1 | progress%(Red) | `0.0171` (= 1.71%) |
| 当前盈利因子 | fldT3INbpY | number(2) | `2.06` |
| 当前胜率 | fldDl8rVM7 | progress%(Blue) | `0.5333` (= 53.33%) |
| 当前盈亏比 | fldIsLIxxW | number(2) | `1.81` |
| 最新行标记 | fldfAnaYXH | checkbox | `true` / `false` |

---

## 2. 写入模板

### 2.1 开仓：创建交易记录

```bash
lark-cli base +record-upsert \
  --base-token WTS1bOPbQaiwRPsdZVeckP7FnNd \
  --table-id tbl6iXqOu13iyzAl \
  --json '{
    "交易标题":    "03-29 贵州茅台",
    "股票代码":    "600519",
    "股票名称":    "贵州茅台",
    "开仓价格":    1688.00,
    "止损价":      1625.00,
    "目标价":      1850.00,
    "投入金额":    84400.00,
    "开仓时间":    "2026-03-29 09:35",
    "状态":        "持仓中",
    "策略分组":    "突破加跟随",
    "策略":        [{"id":"recvffbUahQ8xs"}],
    "入场逻辑":    "突破1680平台后放量确认，回踩1685承接，介入"
  }'
```

> **不要写的字段**：净收益额、盈利额、亏损额、盈亏比、收益率、计划盈亏比、单笔风险金额、持仓天数、交易结果标签、买卖股数、最近20标记、胜负值 — 全部自动计算。

### 2.2 平仓：更新交易记录

```bash
lark-cli base +record-upsert \
  --base-token WTS1bOPbQaiwRPsdZVeckP7FnNd \
  --table-id tbl6iXqOu13iyzAl \
  --record-id <record_id> \
  --json '{
    "平仓价格":    1724.59,
    "平仓时间":    "2026-03-29 14:42",
    "状态":        "已结束",
    "出场原因":    "移动止盈",
    "持仓过程摘要": "开仓后第二天冲高回落，回踩1695承接住，第三天突破前高后持有",
    "复盘一句话":  "入场位置准确，止盈偏早，可以再拿一天"
  }'
```

### 2.3 上传入场图/出场图

```bash
# 入场图
lark-cli base +record-upload-attachment \
  --base-token WTS1bOPbQaiwRPsdZVeckP7FnNd \
  --table-id tbl6iXqOu13iyzAl \
  --record-id <record_id> \
  --field-id fldkOmZbWe \
  --file /path/to/entry_chart.png

# 出场图
lark-cli base +record-upload-attachment \
  --base-token WTS1bOPbQaiwRPsdZVeckP7FnNd \
  --table-id tbl6iXqOu13iyzAl \
  --record-id <record_id> \
  --field-id fldnjP4dzn \
  --file /path/to/exit_chart.png
```

### 2.4 日终：更新账户权益日表

#### 2.4.1 先取消旧行的最新标记

```bash
lark-cli base +record-upsert \
  --base-token WTS1bOPbQaiwRPsdZVeckP7FnNd \
  --table-id tblBp3YZhdBPYuHF \
  --record-id <旧最新行_record_id> \
  --json '{"最新行标记": false}'
```

#### 2.4.2 创建今日行（全量字段）

```bash
lark-cli base +record-upsert \
  --base-token WTS1bOPbQaiwRPsdZVeckP7FnNd \
  --table-id tblBp3YZhdBPYuHF \
  --json '{
    "日期":          "2026-03-29 09:00",
    "日期结束":      "2026-03-29 18:00",
    "日期标签":      "2026-03-29",
    "日盈亏标题":    "+4740 1胜0负",
    "当日交易数":    1,
    "当日胜笔数":    1,
    "当日亏笔数":    0,
    "当日已实现盈亏": 4740.41,
    "累计已实现盈亏": 59398.16,
    "累计权益":      559398.16,
    "回撤":          0,
    "当前盈利因子":  2.15,
    "当前胜率":      0.5484,
    "当前盈亏比":    1.85,
    "最新行标记":    true
  }'
```

### 2.5 新建策略

```bash
lark-cli base +record-upsert \
  --base-token WTS1bOPbQaiwRPsdZVeckP7FnNd \
  --table-id tblS0Jy7Fc5RODkk \
  --json '{
    "策略名称":   "缩量回踩EMA60",
    "策略分组":   "缩量回踩EMA60",
    "入场条件":   "强趋势股回踩到EMA60附近，缩量企稳后介入",
    "出场条件":   "跌破EMA60或前低离场",
    "仓位原则":   "试探仓30%，确认后补到60%",
    "适用场景":   "中期趋势修复阶段",
    "日期":       "2026-03-29 10:00"
  }'
```

> **不要写的字段**：总交易数、胜率、平均盈亏比、盈利因子、总盈亏、平均收益率 — 全部跨表 formula 自动计算。

---

## 3. 策略 link 字段 record_id 对照表

| 策略名称 | record_id | 策略分组选项值 |
|---------|-----------|-------------|
| 突破加跟随 | `recvffbUahQ8xs` | `突破加跟随` |
| 两段式回调到EMA20 | `recvffbUqOTgmI` | `两段式回调到EMA20` |
| 高量顶入场 / 高量底出场 | `recvffbUG3qhdf` | `高量顶入场 / 高量底出场` |

---

## 4. 注意事项

1. **日期格式**：统一 `"YYYY-MM-DD HH:mm"`，与字段 format 一致
2. **progress 字段**（回撤、当前胜率）：写小数，如 `0.0171` 表示 1.71%
3. **currency 字段**（投入金额等）：直接写数字，如 `84400.00`，不要带 ¥ 符号
4. **select 字段**：必须写已有选项的精确文本，区分大小写和空格
5. **link 字段**：写 `[{"id":"rec_xxx"}]`，不要写裸字符串
6. **attachment 字段**：禁止在 `+record-upsert` 中伪造，必须用 `+record-upload-attachment`
7. **formula 字段**：禁止写入，填了会被忽略或报错

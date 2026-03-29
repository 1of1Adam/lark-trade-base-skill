# AI Stock Submission Protocol for Lark Base

## 0. Scope

本协议只解决一件事：

- 让 AI 稳定地把股票交易相关记录写入飞书 Base
- 明确何时用 `lark-cli base +...`
- 明确何时必须补原生 OpenAPI
- 明确字段值格式、只读边界、幂等写入、附件、统计、自动化边界

默认语言：中文字段名 + English 命令名。

---

## 0.1 Current Live Base Override

以下内容基于当前正在使用的真实 Base 核对，时间点：`2026-03-29`。

### 当前真实表结构

当前这份交易系统不是第 6 节里那套老的多表模型，而是这 3 张表：

| 表名 | 角色 | AI 是否直接写入 |
|---|---|---|
| `策略库` | 策略卡与策略统计 | 否，默认人工维护 |
| `交易表` | 唯一交易主表 | 是，后续所有日常上传默认只写这里 |
| `账户权益日表` | 资金曲线 / 回撤 / 日历统计 | 否，按交易结果同步，不单独人工逐笔写 |

### 当前已核对可用命令名

以下命令名已按当前 CLI 实际帮助核对，可直接使用：

- `lark-cli base +table-get`
- `lark-cli base +field-list`
- `lark-cli base +record-get`
- `lark-cli base +record-list`
- `lark-cli base +record-upsert`
- `lark-cli base +record-upload-attachment`
- `lark-cli base +data-query`
- `lark-cli api POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/search`

### 当前 `交易表` 写入规则

以后默认只上传 `交易表` 的可写字段。

#### 开仓时建议写入

| 字段名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `交易标题` | text | 是 | 固定格式：`MM-DD 股票名称` |
| `股票代码` | text | 是 | 如 `600519` |
| `股票名称` | text | 是 | 如 `贵州茅台` |
| `策略分组` | select | 是 | 只能是现有策略选项 |
| `状态` | select | 是 | 开仓时写 `持仓中` |
| `开仓时间` | datetime | 是 | `YYYY-MM-DD HH:mm:ss` |
| `开仓价格` | number | 是 | 两位小数 |
| `止损价` | number | 是 | 两位小数 |
| `目标价` | number | 是 | 两位小数 |
| `投入金额` | number/currency | 是 | 人民币金额 |
| `入场逻辑` | text | 是 | 开仓理由 |
| `持仓过程摘要` | text | 否 | 可先留空，后续补 |
| `复盘一句话` | text | 否 | 开仓时可留空 |
| `平仓时间` | datetime | 否 | 开仓时通常为空 |
| `平仓价格` | number | 否 | 开仓时通常为空 |
| `出场原因` | select | 否 | 开仓时通常为空 |

#### 附件字段

| 字段名 | 类型 | 写法 |
|---|---|---|
| `入场图` | attachment | 先 `+record-upsert`，再 `+record-upload-attachment` |
| `出场图` | attachment | 平仓更新后，再 `+record-upload-attachment` |

#### 可写但默认不作为首选上传目标

| 字段名 | 类型 | 说明 |
|---|---|---|
| `策略` | link | 只有在你已经拿到 `策略库` 对应 `record_id` 时才写；当前统计主要依赖 `策略分组`，不是这个 link |

#### 绝对不要上传

以下字段当前全部是系统计算结果，只读：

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

### 当前更新规则

#### 平仓更新时

找到原记录后，只更新这些字段：

- `状态` = `已结束`
- `平仓时间`
- `平仓价格`
- `出场原因`
- `持仓过程摘要`
- `复盘一句话`

然后单独上传：

- `出场图`

#### 查找优先级

1. 已知 `record_id`：直接 `+record-upsert --record-id`
2. 不知道 `record_id`：优先用 raw `records/search`
3. 当前真实表里没有 `外部唯一键`，所以不要再沿用旧模板里的 `外部唯一键` 查重

当前更稳的查重键：

- `交易标题`
- `股票代码`
- `开仓时间`

如果仍然命中多条，停止并要求人工确认，不自动更新。

---

## 1. Capability Router

| 意图 | 首选能力 | 原生端口 | 结论 |
|---|---|---|---|
| 取表结构 | `lark-cli base +table-get` / `+field-list` | `base/v3` | 直接用 shortcut |
| 新建或更新单条记录 | `lark-cli base +record-upsert` | `base/v3` | 直接用 shortcut |
| 读取明细记录 | `lark-cli base +record-list` / `+record-get` | `base/v3` | 直接用 shortcut |
| 上传附件到记录 | `lark-cli base +record-upload-attachment` | shortcut 内部封装 | 直接用 shortcut，不要手写附件 payload |
| 临时聚合统计 | `lark-cli base +data-query` | `base/v3` | 直接用 shortcut |
| 新建 formula / lookup / workflow | `lark-cli base +field-create/+field-update/+workflow-*` | shortcut 封装 | 直接用 shortcut，并先读 guide |
| 按唯一业务键精确查重 | `lark-cli api POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/search` | `bitable/v1` | 这是当前最值得用 OpenAPI Explorer 补的缺口 |
| 批量创建/批量更新/子记录等 shortcut 未覆盖能力 | `lark-cli api ...` | `bitable/v1` | 先走 OpenAPI Explorer 文档挖掘流程 |

硬规则：

- 对于已经被 `lark-cli base +...` 覆盖的能力，不要绕到 `lark-cli api`。
- 只有 shortcut 明显缺口，才启动 `lark-openapi-explorer`。
- 不要把 `base/v3` 的参数习惯和 `bitable/v1` 的参数习惯混用。

---

## 2. Token Rules

### 2.1 Base token

- 始终传 `--base-token`
- 不要传完整 URL
- 不要把 `wiki_token` 直接当 `base_token`

### 2.2 如果输入是 `/wiki/...`

先执行：

```bash
lark-cli wiki spaces get_node --params '{"token":"<wiki_token>"}'
```

当返回：

- `obj_type = bitable`
- `obj_token = <real_base_token>`

后续所有 `lark-cli base +...` 都使用 `obj_token`。

### 2.3 Identity and permission baseline

执行前先明确身份：

- `--as user`：适合访问用户自己的文档与 Base
- `--as bot`：适合应用级操作，但不天然拥有用户文档权限

默认判断：

- 如果目标 Base 是用户自己的实际交易账本，优先假设 `user`
- 如果要后台自动跑，必须额外核对 app scope、文档可管理权限、是否已被添加为文档应用

特别注意：

- `+data-query` 对权限更敏感，调用者通常需要目标 Base 的管理员 / Full Access 权限
- 涉及人员字段时，`user_id_type` 与执行身份都要一起核对

---

## 3. Preflight Sequence

任何写入前，固定执行下面顺序，不能跳：

1. 解析 `base_token`
2. `lark-cli base +table-get --base-token <base> --table-id <table>`
3. 如果只需要更轻量字段清单，再补 `lark-cli base +field-list --base-token <base> --table-id <table>`
4. 将目标字段分成三类：
   - `storage`: 可写
   - `system`: 只读
   - `computed`: 只读
5. 只有确认字段 `type / style / multiple` 后，才允许组装 payload
6. 如果需要幂等写入但没有 `record_id`，先查重，再决定 create / update

串行纪律：

- 所有 `+xxx-list` 一律串行
- 不要并发跑 `+table-list / +field-list / +record-list / +view-list`
- `+record-list --limit` 最大 `200`，超过必须分页

---

## 4. Interface-Specific Value Shapes

同一个字段，在不同接口里的值格式不完全一样。AI 不能混。

### 4.1 `+record-upsert` 写记录

| 字段类型 | 值格式 |
|---|---|
| text / url / phone | `"文本"` |
| number | `12.34` |
| select 单选 | `"选项名"` |
| select 多选 | `["选项A","选项B"]` |
| datetime | `"YYYY-MM-DD HH:mm:ss"` |
| checkbox | `true` / `false` |
| user | `[{"id":"ou_xxx"}]` |
| link | `[{"id":"rec_xxx"}]` |

注意：

- 对 shortcut，日期优先用 `"YYYY-MM-DD HH:mm:ss"`
- 不要在 `+record-upsert` 里伪造附件数组

### 4.2 `+view-set-filter`

| 字段类型 | 值格式 |
|---|---|
| text / formula | `"文本"` |
| number | `123` |
| select | `["选项名"]` |
| user | `[{"id":"ou_xxx"}]` |
| link | `[{"id":"rec_xxx"}]` |
| datetime | `"ExactDate(2026-03-29)"` / `"Today"` |

注意：

- 这是写视图配置，不是纯读
- 不要为了临时查重去改业务视图，除非你明确在维护一个专用过滤视图

### 4.3 `+data-query`

| 字段类型 | filter.value 形状 |
|---|---|
| text | `["文本"]` |
| number / currency | `["123.45"]` |
| progress | `["0.34"]` |
| select | `["选项名"]` |
| user | `["ou_xxx"]` |
| empty / non-empty | `[]` |

注意：

- `+data-query` 的过滤值大量使用字符串数组
- `progress` 用小数，不是百分比整数

### 4.4 Raw `records/search`

原生搜索接口：

```bash
lark-cli api POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/search
```

典型规则：

- text/select 过滤值：`["文本或选项名"]`
- user 过滤值：`["ou_xxx"]`
- 数字过滤值：`["123.45"]`
- 这是最适合做精确查重的原生接口

### 4.5 Lookup / formula special warning

- `formula` 与 `lookup` 的创建值格式不要套用 `+record-upsert`
- `lookup` 的 `constant` / `field_ref` 规则单独看 guide
- 不要把 `+view-set-filter`、`+data-query`、raw `records/search` 的值格式搬去写 lookup 条件

---

## 5. Writable vs Read-Only

### 5.1 允许直接写入

- 文本
- 数字
- 日期时间
- 单选 / 多选
- checkbox
- user
- link
- 电话
- URL
- 地理位置

### 5.2 禁止直接写入

- `formula`
- `lookup`
- `auto_number`
- `created_time`
- `modified_time`
- `created_by`
- `modified_by`

附件规则：

- 本地文件写入附件字段时，必须走 `+record-upload-attachment`
- 如果绕开 shortcut，必须先上传素材拿 `file_token`，再写记录
- `+record-upload-attachment` 的本地文件上限是 `20MB`

---

## 6. Recommended Stock Schema

本节是历史上的通用参考模型，不是当前真实在用的 Base 结构。
如果目标就是现在这张 A 股价格行为交易表，默认以 `0.1 Current Live Base Override` 为准。

默认不要把所有东西堆进一张大表。

### 6.1 最小稳态结构

1. `Trades`
   只放 AI 直接写入的原始交易事实
2. `Positions`
   放长期展示的派生汇总结果
3. 可选：`Accounts`
   放账户参数

### 6.2 `Trades` 推荐字段

| 字段名 | 类型 | 是否可写 | 说明 |
|---|---|---|---|
| `外部唯一键` | text | 是 | 幂等写入主键，强烈建议保留 |
| `股票代码` | text | 是 | 如 `600519` |
| `股票名称` | text | 是 | 如 `贵州茅台` |
| `市场` | select | 是 | 主板 / 创业板 / 科创板 / 港股 / 美股 |
| `账户` | select 或 link | 是 | 账户归属 |
| `方向` | select | 是 | 买入 / 卖出 / 分红 / 转股 / 手续费调整 |
| `成交时间` | datetime | 是 | 写 shortcut 时统一 `YYYY-MM-DD HH:mm:ss` |
| `成交数量` | number | 是 | 股数 |
| `成交价格` | number | 是 | 单价 |
| `手续费` | number | 是 | 直接存原始费用 |
| `币种` | select | 是 | CNY / HKD / USD |
| `策略标签` | multi-select | 是 | 可选 |
| `备注` | text | 是 | 可选 |
| `成交凭证` | attachment | 通过专用命令 | 图片 / PDF |
| `成交金额` | formula | 否 | `[成交数量] * [成交价格]` |
| `净现金流` | formula | 否 | 按方向决定正负 |
| `创建时间` | system | 否 | 自动维护 |
| `更新时间` | system | 否 | 自动维护 |

### 6.3 `外部唯一键` 推荐生成方式

推荐拼法：

```text
<账户>|<股票代码>|<方向>|<成交时间>|<成交价格>|<成交数量>
```

如果上游券商已经有成交单号，则优先直接用券商单号。

### 6.4 Extended multi-table model

如果目标不是“只记一笔成交”，而是长期维护交易系统，推荐直接分成多表。

| 表名 | 角色 | 默认写入来源 |
|---|---|---|
| `账户` | 主数据 | 人工维护或低频同步 |
| `策略库` | 主数据 | 人工维护 |
| `市场环境` | 日级环境 | AI 或人工日更 |
| `交易计划` | 入场前计划 | AI 写入 |
| `成交明细` | 真实成交事实 | AI 写入 |
| `交易复盘` | 完结后复盘 | AI 或人工补写 |
| `账户日快照` | 每日权益与回撤 | AI 日终写入 |

推荐顺序：

1. 先稳定 `账户 / 策略库`
2. 再写 `市场环境`
3. 入场前写 `交易计划`
4. 成交后只写 `成交明细`
5. 交易结束后补 `交易复盘`
6. 日终更新 `账户日快照`

核心原则：

- `交易计划` 和 `成交明细` 不要混成一张表
- `成交明细` 只存事实
- `交易复盘` 只存结果与偏差
- `账户日快照` 只存日级账户状态
- 如果你的真实 Base 还没有这些表，这里应视为推荐结构，不是必须照抄的固定表名

---

## 7. Idempotent Write Protocol

目标：避免重复写入同一笔成交。

### 7.1 已知 `record_id`

直接更新：

```bash
lark-cli base +record-upsert \
  --base-token <base> \
  --table-id <table> \
  --record-id <record_id> \
  --json '<payload>'
```

### 7.2 不知道 `record_id`

当前真实表没有 `外部唯一键`，先查：

- `交易标题`
- `股票代码`
- `开仓时间`
- 必要时补 `状态 = 持仓中`

#### 推荐 raw search

```bash
lark-cli api POST /open-apis/bitable/v1/apps/<app_token>/tables/<table_id>/records/search \
  --data '{
    "field_names": ["交易标题","股票代码","开仓时间","状态"],
    "filter": {
      "conjunction": "and",
      "conditions": [
        {
          "field_name": "交易标题",
          "operator": "is",
          "value": ["03-29 贵州茅台"]
        },
        {
          "field_name": "股票代码",
          "operator": "is",
          "value": ["600519"]
        },
        {
          "field_name": "开仓时间",
          "operator": "is",
          "value": ["2026-03-29 09:35:00"]
        },
        {
          "field_name": "状态",
          "operator": "is",
          "value": ["持仓中"]
        }
      ]
    },
    "automatic_fields": false
  }'
```

决策：

- `0` 条命中：create
- `1` 条命中：取 `record_id`，update
- `>1` 条命中：停止，报重复冲突，不自动写

### 7.3 不推荐的查重方式

- 不要直接依赖 `+record-upsert` 自动查重，它不会查
- 不要临时改业务视图做查重，除非存在专门为机器读取准备的独立视图

---

## 8. Create / Update Payload Templates

### 8.1 Canonical create payload

```json
{
  "交易标题": "03-29 贵州茅台",
  "股票代码": "600519",
  "股票名称": "贵州茅台",
  "策略分组": "突破加跟随",
  "状态": "持仓中",
  "开仓时间": "2026-03-29 09:35:00",
  "开仓价格": 1688.0,
  "止损价": 1649.0,
  "目标价": 1768.0,
  "投入金额": 120000.0,
  "入场逻辑": "放量突破后回踩承接，按计划介入。",
  "持仓过程摘要": "首笔录入，可先简写；后续有变化再补。",
  "复盘一句话": ""
}
```

### 8.2 Attachment step

先创建或找到记录，再上传附件：

```bash
lark-cli base +record-upload-attachment \
  --base-token <base> \
  --table-id <table> \
  --record-id <record_id> \
  --field-id "入场图" \
  --file /absolute/path/to/entry.png
```

### 8.3 Raw batch fallback

只有在需要高吞吐历史回填时，才允许切 raw batch API。

优先顺序：

1. 普通日常写入：单条 `+record-upsert`
2. 批量历史回填：`batch_create / batch_update`

批量也必须遵守：

- 单批不超过 `500`
- 单表写入仍然串行
- 仍然要先做幂等判断，不要盲目批量灌入

---

## 9. Formula / Lookup / Data Query Split

### 9.1 Formula

默认首选。

适合：

- 单笔成交额
- 单笔净现金流
- 盈亏标签
- 持有天数
- 跨表累计买入 / 卖出 / 手续费
- 最近成交时间

要求：

- 先读 formula guide
- 创建时显式确认你已经读过 guide
- 表名 / 字段名必须来自真实结构，不允许脑补

### 9.2 Lookup

不是默认首选。

只在以下情况使用：

- 用户明确要求 lookup
- 固定 `from / select / where / aggregate` 建模更自然

### 9.3 Data Query

只做一次性统计，不做长期存储字段。

适合：

- 本月买入总额
- 按股票代码统计成交次数
- 按账户统计胜率
- 排名 / 比较 / 平均 / 求和

关键限制：

- 不能直接拿 `formula / lookup / link / attachment / auto_number / created_time / modified_time` 做 `dimensions / measures / filters / sort`
- 只支持白名单字段类型
- 调用者通常需要目标 Base 的管理员 / Full Access 权限

结论：

- 想长期显示：`formula`
- 想临时统计：`+data-query`
- 想固定跨表拉值：`lookup`

---

## 10. Workflow Boundary

关于自动化：

- 如果是完整 workflow 定义管理，优先 `lark-cli base +workflow-create / +workflow-update / +workflow-get`
- 使用前必须读：
  - `lark-base-workflow-schema.md`
  - 对应命令的 reference
- `+workflow-list / +workflow-get / +workflow-enable / +workflow-disable` 也不要跳过对应 reference 与 schema

不要自行猜：

- Step `type`
- Trigger 配置字段
- Branch / Loop 结构

原生 OpenAPI 当前公开文档里，最清晰可见的是：

- 列出 workflow：`GET /open-apis/bitable/v1/apps/:app_token/workflows`
- 开关 workflow 状态：`PUT /open-apis/bitable/v1/apps/:app_token/workflows/:workflow_id`

因此：

- 开关状态可以 raw API
- 完整定义层面的创建、读取、替换，优先继续用本地 shortcut + schema

---

## 11. Endpoint Map

| 能力 | 推荐命令 | 端口 |
|---|---|---|
| 读表 | `+table-get` | `GET /open-apis/base/v3/bases/:base_token/tables/:table_id` |
| 读字段 | `+field-list` | `GET /open-apis/base/v3/bases/:base_token/tables/:table_id/fields` |
| 列记录 | `+record-list` | `GET /open-apis/base/v3/bases/:base_token/tables/:table_id/records` |
| 新增记录 | `+record-upsert` | `POST /open-apis/base/v3/bases/:base_token/tables/:table_id/records` |
| 更新记录 | `+record-upsert --record-id` | `PATCH /open-apis/base/v3/bases/:base_token/tables/:table_id/records/:record_id` |
| 改视图筛选 | `+view-set-filter` | `PUT /open-apis/base/v3/bases/:base_token/tables/:table_id/views/:view_id/filter` |
| 聚合分析 | `+data-query` | `POST /open-apis/base/v3/bases/:base_token/data/query` |
| 精确查重 | `lark-cli api ... records/search` | `POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/search` |
| 列 workflow | `+workflow-list` 或 raw | `GET /open-apis/bitable/v1/apps/:app_token/workflows` |
| 开关 workflow | `+workflow-enable/+workflow-disable` 或 raw | `PUT /open-apis/bitable/v1/apps/:app_token/workflows/:workflow_id` |

### 11.1 OpenAPI Explorer protocol

只有在 shortcut 没覆盖时，才允许走这套流程：

1. 先确认 `lark-cli base --help` 是否已覆盖
2. 再查 `https://open.feishu.cn/llms.txt`
3. 再查模块文档，如 `llms-docs.txt`
4. 再查具体 API 文档
5. 最后才调用 `lark-cli api`

固定要求：

- 不猜 API 路径
- 不猜参数名
- 不因为“想更底层”就绕开 shortcut
- raw 写接口必须先确认意图与影响范围

---

## 12. Failure Map

| 错误 | 含义 | 动作 |
|---|---|---|
| `1254045` | 字段名不存在 | 重新读字段结构，不要猜字段名 |
| `1254015` | 字段类型不匹配 | 按接口重新核对值格式 |
| `1254064` | 日期格式错误 | shortcut 写 `"YYYY-MM-DD HH:mm:ss"`；raw API 写毫秒时间戳 |
| `1254066` | user 字段错误 | 核对 `user_id_type` 与 `[{id}]` / `["ou_xxx"]` 是否混用 |
| `1254067` | link 字段错误 | link 写 `[{id:"rec_xxx"}]`，不要写裸字符串到 shortcut |
| `1254068` | URL 字段错误 | raw API 需 `{text,link}`；不要只传字符串 |
| `1254069` / `1254303` | 附件错误 | 必须先上传素材，或直接用 `+record-upload-attachment` |
| `1254291` | 写冲突 | 单表写接口禁止并发，改串行 + 重试 |
| `1254302` | 权限不足 | 给 user 或 app 补可管理权限 / 高级权限 |
| `空结果但其实有数据` | 常见于权限不足或高级权限未授予 | 优先核对调用身份、Full Access、是否被添加为文档应用 |
| `base_token invalid` | token 用错 | 若源自 wiki，先 `wiki spaces get_node` 取 `obj_token` |

---

## 13. Hard Do / Hard Don't

### Do

- 写之前先读结构
- 把 `外部唯一键` 作为幂等基准
- 只写存储字段
- 把统计和派生尽量下沉到 formula / Positions 表
- 所有 list 命令串行执行

### Don’t

- 不要把 `formula / lookup / system` 当写入目标
- 不要让 `+record-upsert` 负责查重
- 不要把附件直接塞进 `+record-upsert`
- 不要把 `+record-list` 当统计引擎
- 不要把 `+data-query` 拿来聚合 formula 字段
- 不要把 `base/v3` 与 `bitable/v1` 的值格式混用
- 不要为了临时读数据去污染业务视图

---

## 14. Source Priority

优先级从高到低：

1. 真实表结构返回值
2. 本地 skill reference
3. 官方 OpenAPI 文档
4. 历史经验

如果 1 和 2 冲突，以 1 为准。
如果 shortcut 与 raw API 文档值格式不同，按当前接口各自的规则执行，不做跨接口迁移。

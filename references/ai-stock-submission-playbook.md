# AI Stock Submission Playbook for Lark Base

## 0. Purpose

本文件给 AI 用，不给人类解释概念。

目标：

1. 把股票、交易计划、成交明细、交易复盘稳定写入飞书 Base。
2. 明确何时用 `lark-cli base`，何时才允许切到原生 OpenAPI。
3. 固定字段职责、值格式、调用顺序、报错回退方式，减少模型自行猜测。

---

## 1. Default execution policy

### 1.1 Default tool choice

优先级固定如下：

1. `lark-cli base +...`
2. `lark-cli wiki spaces get_node`（仅用于 wiki token 解析）
3. `lark-cli api ...`（只在 shortcut 没覆盖时使用）

### 1.2 Hard no-go rules

- 不要把 `+record-upsert` 当成“自动查重 upsert”
- 不要跳过 `+field-list` / `+table-get` 直接构造 payload
- 不要把 formula / lookup / 系统字段当成可写字段
- 不要把 wiki token 直接传给 `--base-token`
- 不要在 Base 场景默认改走 `bitable/v1`
- 不要混用 shortcut payload 口径与 raw API payload 口径
- 不要忽略 `--as user|bot` 的身份差异

---

## 2. Endpoint families

## 2.1 Shortcut family used by `lark-cli base`

这套是默认路径。

| Capability | Preferred command | Endpoint family |
|---|---|---|
| 单条记录创建/更新 | `lark-cli base +record-upsert` | `base/v3/bases/:base_token/...` |
| 聚合分析 | `lark-cli base +data-query` | `base/v3/bases/:base_token/data/query` |
| 表/字段/视图管理 | `+table-*` / `+field-*` / `+view-*` | shortcut 封装 |
| 附件挂到已有记录 | `+record-upload-attachment` | shortcut 封装 |
| workflow 创建/读取/更新 | `+workflow-create/get/update` | `base/v3` + 本地 schema |

## 2.2 Raw OpenAPI family used only as fallback

这套只在 shortcut 缺能力时使用。

| Capability | Raw endpoint |
|---|---|
| 条件查找记录 | `POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/search` |
| 单条创建记录 | `POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records` |
| 单条更新记录 | `PUT /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/:record_id` 或等价文档更新接口 |
| 批量创建记录 | `POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/batch_create` |
| 批量更新记录 | `POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/batch_update` |
| 列出 workflow | `GET /open-apis/bitable/v1/apps/:app_token/workflows` |
| workflow 启停 | `PUT /open-apis/bitable/v1/apps/:app_token/workflows/:workflow_id` |

### 2.3 Important difference

`lark-cli base` 不是对官方 `bitable/v1` 的逐字映射。

因此：

- 用 shortcut 时遵守 shortcut 文档
- 用 raw API 时遵守官方 OpenAPI 文档
- 不能把一套值格式直接搬到另一套

---

## 3. Token resolution

## 3.1 Base URL

如果输入是：

```text
https://{domain}/base/{base-token}?table={table-id}&view={view-id}
```

则：

- `base-token` -> `--base-token`
- `table-id` -> `--table-id`
- `view-id` -> `--view-id`

## 3.2 Wiki URL

如果输入是：

```text
https://{domain}/wiki/{wiki-token}
```

必须先：

```bash
lark-cli wiki spaces get_node --params '{"token":"<wiki_token>"}'
```

然后：

- 只有当 `node.obj_type = "bitable"` 时才继续
- 后续 Base 使用 `node.obj_token`

---

## 4. Capability decision matrix

| Need | Default path | Raw API allowed? | Notes |
|---|---|---|---|
| 看 Base 结构 | `+table-list`, `+table-get`, `+field-list` | 否 | 先查结构，再写任何 payload |
| 新增一条股票/交易记录 | `+record-upsert` | 否 | 默认路径 |
| 已知 `record_id` 时更新记录 | `+record-upsert --record-id` | 否 | 默认路径 |
| 按业务键找到旧记录 | 先外部维护 `record_id` 映射 | 是 | 找不到映射时才用 `records/search` |
| 批量回填 100+ 条历史记录 | 否 | 是 | 用 `batch_create` / `batch_update` |
| 上传截图/复盘图到已有记录 | `+record-upload-attachment` | 是 | 原生链路更底层，默认不用 |
| 做收益统计/状态分布 | `+data-query` | 否 | 不返回 `record_id` |
| 新建公式字段 | `+field-create` + formula guide | 否 | 必须先读公式指南 |
| 新建 lookup 字段 | `+field-create` + lookup guide | 否 | 只有用户明确需要时才用 |
| workflow 创建/更新 | `+workflow-create/update` | 否 | 不自行猜 raw workflow API |
| workflow 列表/启停核对 | `+workflow-list/enable/disable` | 是 | raw 公开文档只够核对 list/status |

---

## 5. OpenAPI explorer protocol

只有在确定 shortcut 不够用时，才允许启动这套流程。

固定顺序：

1. 先检查现有命令是否已覆盖
2. 再查官方 `llms.txt`
3. 再查对应模块文档
4. 再查具体 API 文档
5. 最后才允许调用 `lark-cli api`

执行模板：

```bash
# Step 1: 先确认 shortcut 是否已覆盖
lark-cli base --help

# Step 2: 查顶层索引
curl -L --silent https://open.feishu.cn/llms.txt

# Step 3: 查模块文档
curl -L --silent https://open.feishu.cn/llms-docs/en-US/llms-docs.txt

# Step 4: 查具体 API 文档
curl -L --silent https://open.feishu.cn/document/docs/bitable-v1/app-table-record/search.md

# Step 5: 只有此时才能 raw 调用
lark-cli api POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/search --data '{...}'
```

对 Base 场景的特别约束：

- 如果 `lark-cli base +...` 已覆盖，OpenAPI Explorer 立即停止
- 不要为了“更底层”就绕过 shortcut
- 不要猜 API 路径或参数名
- 写入类 raw API 必须先确认意图和影响范围

---

## 6. Write-order rules for stock automation

## 6.1 Minimal single-table mode

适合“我只想让 AI 记一笔交易”。

表名建议：`交易表`

写入顺序：

1. `+field-list` 读取字段结构
2. 直接 `+record-upsert`
3. 如果有图，再 `+record-upload-attachment`

补充限制：

- `+record-list --limit` 最大 `200`
- 附件单文件最大 `20MB`
- `+data-query` 通常需要目标 Base 的管理员 / Full Access 权限

## 6.2 Recommended multi-table mode

适合长期可分析账本。

推荐使用以下表职责：

| 表名 | 角色 | 主要用途 |
|---|---|---|
| `账户` | 主数据 | 账户风险参数、费用参数、仓位约束 |
| `策略库` | 主数据 | 策略模板、适配环境、历史统计 |
| `市场环境` | 日级环境表 | 当日市场阶段、主线题材、仓位建议 |
| `交易计划` | 计划层 | 交易想法、触发条件、计划区间、风险收益比 |
| `成交明细` | 订单/成交层 | 买卖成交时间、价格、数量、费用 |
| `交易复盘` | 完结层 | 持仓结果、偏差、净收益、R 倍数 |
| `账户日快照` | 日级权益层 | 每日权益、回撤、仓位利用率 |

推荐写入顺序：

1. 主数据：`账户` / `策略库`
2. 日上下文：`市场环境`
3. 入场前：`交易计划`
4. 有真实成交后：`成交明细`
5. 交易结束后：`交易复盘`
6. 日终权益：`账户日快照`

---

## 7. Stock-specific table contracts

以下字段名来自本地交易 demo，应视为推荐示例，不应假设真实 Base 一定同名。

## 7.1 `交易计划`

业务主键：`计划ID`

建议写入字段：

- `计划ID`
- `计划日期`
- `账户名称`
- `股票代码`
- `股票名称`
- `市场板块`
- `所属行业`
- `主线题材`
- `策略名称`
- `周期级别`
- `逻辑摘要`
- `触发条件`
- `计划入场下限`
- `计划入场上限`
- `计划止损价`
- `计划止盈1`
- `计划止盈2`
- `计划仓位%`
- `计划资金基数`
- `计划状态`
- `计划漏斗阶段`
- `有效截止日`
- `放弃原因`

自动计算字段建议：

- `计划入场中枢`
- `风险幅度%`
- `预期收益幅度1`
- `预期收益幅度2`
- `计划盈亏比1`
- `计划盈亏比2`
- `计划风险金额`

## 7.2 `成交明细`

业务主键：`成交ID`

建议写入字段：

- `成交ID`
- `成交时间`
- `账户名称`
- `股票代码`
- `股票名称`
- `策略名称`
- `买卖方向`
- `执行性质`
- `订单场景`
- `成交价格`
- `成交数量`
- `佣金率bp`
- `印花税率%`
- `其他费率%`
- `备注`

自动计算字段建议：

- `成交金额`
- `手续费`
- `印花税`
- `其他费用`
- `总成本`
- `净流入流出`
- `买入股数`
- `卖出股数`

## 7.3 `交易复盘`

业务主键：`复盘ID`

建议写入字段：

- `复盘ID`
- `开仓日期`
- `平仓日期`
- `账户名称`
- `股票代码`
- `股票名称`
- `策略名称`
- `市场阶段`
- `实际峰值仓位%`
- `持有交易日数`
- `盘中最大有利偏移%`
- `盘中最大不利偏移%`
- `实际退出原因`
- `偏差类型`
- `计划一致性`
- `执行等级`
- `纪律评分`
- `计划达成度`
- `实际入场均价`
- `实际出场均价`
- `买入总股数`
- `卖出总股数`
- `买入总金额`
- `卖出总金额`
- `费用合计`
- `净收益额`
- `收益率%`
- `R倍数`
- `盈利标记`
- `是否盈利`
- `盈利额`
- `亏损额`
- `入场偏差%`
- `仓位偏差pp`
- `复盘结论`
- `下次改进`

自动计算字段建议：

- `交易结果标签`
- `持仓效率`

## 7.4 Minimal `交易表`

如果只保留单表，可复用以下字段：

- `交易标题`
- `股票代码`
- `股票名称`
- `策略分组`
- `状态`
- `开仓时间`
- `开仓价格`
- `止损价`
- `目标价`
- `投入金额`
- `入场逻辑`
- `入场图`
- `平仓时间`
- `平仓价格`
- `出场原因`
- `出场图`
- `持仓过程摘要`
- `复盘一句话`

自动计算字段建议：

- `净收益额`
- `收益率`
- `单笔风险金额`
- `R`
- `计划盈亏比`
- `持仓天数`
- `盈利标记`
- `盈利额`
- `亏损额`
- `交易结果标签`
- `是否盈利`

---

## 8. Value-shape contract

## 8.1 When using `lark-cli base +record-upsert`

使用以下形状：

| 字段类型 | 推荐值 |
|---|---|
| text / phone / url | 字符串 |
| number | 数字 |
| 单选 | 字符串 |
| 多选 | 字符串数组 |
| datetime | `"YYYY-MM-DD HH:mm:ss"` |
| checkbox | `true` / `false` |
| user | `[{"id":"ou_xxx"}]` |
| link | `[{"id":"rec_xxx"}]` |
| location | `{"lng":116.3,"lat":39.9}` |
| attachment | 不直接写，走 `+record-upload-attachment` |

## 8.2 When using raw `bitable/v1`

使用官方文档口径：

| 字段类型 | 推荐值 |
|---|---|
| text | 字符串 |
| number | 数字 |
| 单选 | 选项名 |
| 多选 | 选项名数组 |
| datetime | 毫秒时间戳 |
| checkbox | 布尔值 |
| user | `[{"id":"..."}]`，与 `user_id_type` 一致 |
| link | 记录 ID 数组 |
| url | `{"text":"...","link":"https://..."}` |
| attachment | `[{"file_token":"..."}]` |
| location | `"lng,lat"` 字符串 |

### 8.3 One critical warning

不要把 shortcut 的日期字符串直接拿去喂 raw API。

不要把 raw API 的附件 `file_token` payload 直接当成 shortcut 常规写法。

---

## 9. Idempotency strategy

## 9.1 Best strategy

每张会被反复更新的表都保留业务主键字段。

推荐主键：

- `账户ID`
- `环境ID`
- `计划ID`
- `成交ID`
- `复盘ID`

并额外维护一份外部映射：

```json
{
  "交易计划": {
    "PLAN-2026-001": "recxxxx"
  },
  "成交明细": {
    "TRD-001": "recxxxx"
  }
}
```

这样更新时直接：

```bash
lark-cli base +record-upsert --record-id <known_record_id> ...
```

## 9.2 Fallback strategy

如果没有映射，允许使用 raw search：

```bash
lark-cli api POST /open-apis/bitable/v1/apps/:app_token/tables/:table_id/records/search --data '{...}'
```

适用场景：

- 需要按 `计划ID` 找旧记录
- 需要按 `股票代码 + 计划日期 + 账户名称` 找候选记录

不适用场景：

- 常规单条新增
- 纯统计分析

---

## 10. Attachment policy

## 10.1 Default path

如果记录已经存在，优先：

```bash
lark-cli base +record-upload-attachment \
  --base-token <base> \
  --table-id <table> \
  --record-id <record> \
  --field-id <attachment_field> \
  --file <local_path>
```

限制：

- 目标字段必须真的是附件字段
- 本地 skill 文档写明单文件最大 20MB

## 10.2 Raw path

只有在你必须自己控制素材链路时，才走：

1. Drive media upload
2. 得到 `file_token`
3. 调用记录 create/update/batch_update 写入附件字段

---

## 11. Formula / lookup policy

1. 公式字段优先于 lookup 字段
2. 创建 formula / lookup 前必须先读 guide
3. 引用的表名、字段名必须和 `+table-get` 返回值完全一致
4. 股票场景中，以下内容优先做成 formula，而不是 AI 每次手算：
   - 收益率
   - R 倍数
   - 单笔风险金额
   - 持仓天数
   - 计划盈亏比
   - 账户回撤
   - 策略胜率
   - Profit Factor

---

## 12. Data query policy

`+data-query` 只负责统计，不负责找记录。

适合股票场景的典型用途：

- `交易复盘` 总净收益
- `交易计划` 按 `计划状态` 统计数量
- `成交明细` 按 `股票代码` 汇总成交金额
- `策略库` 按 `策略分类` 统计胜率样本数

不适合：

- 找到一条要更新的记录
- 返回 `record_id`

额外限制：

- 不支持 formula、lookup、attachment、link 等字段参与 dimension/measure/filter/sort
- 调用者需要 Full Access

---

## 13. Workflow boundary

## 13.1 What is confirmed publicly

公开官方文档当前明确可核对的是：

- 列出 workflow
- 开启/关闭 workflow

## 13.2 What should stay in shortcut

以下动作应继续依赖 `lark-cli base` 本地文档与 schema：

- `+workflow-create`
- `+workflow-get`
- `+workflow-update`

理由：

1. 本地 skill 已提供完整 schema
2. 公开 llms 文档没有把 create/get/full update 作为可直接复用的稳定入口列清
3. workflow JSON 结构复杂，猜错 `StepType` 和 `data` 结构的代价很高

## 13.3 Stock automation workflow ideas

适合以后做自动化，但先不要跳过 schema 校验：

- 新增 `交易计划` 记录时，自动发消息提醒
- `计划状态` 变成 `已执行` 时，提醒补 `成交明细`
- `平仓日期` 填完时，提醒补 `交易复盘`
- `有效截止日` 到期且 `计划状态=未触发` 时，自动标记失效

---

## 14. Common failure handling

| Symptom | Meaning | Recovery |
|---|---|---|
| `param baseToken is invalid` | 多半把 wiki token 当成 base token | 重新 `wiki.spaces.get_node` 取 `obj_token` |
| `1254045 FieldNameNotFound` | 字段名不精确匹配 | 重新 `+field-list`，不要信页面肉眼看到的名字 |
| `1254015 Field types do not match` | 值格式不对 | 对照字段类型重建 payload |
| `1254064 DatetimeFieldConvFail` | 日期格式错 | shortcut 用字符串，raw API 用毫秒时间戳 |
| `1254066 UserFieldConvFail` | 人员 ID 类型错 | 检查 `user_id_type` 与 `id` 是否一致 |
| `1254027 UploadAttachNotAllowed` | 附件未挂载/未走正确链路 | 先上传素材或改用 `+record-upload-attachment` |
| 搜索接口成功但返回空 | 高级权限场景下权限不足 | 给用户或应用补可管理权限 |
| workflow 返回权限错误 | 缺高级权限 | Base 内为应用或用户补可管理权限 |

---

## 15. Minimal command recipes

## 15.1 Discover structure

```bash
lark-cli base +table-get --base-token <base> --table-id <table>
lark-cli base +field-list --base-token <base> --table-id <table>
```

## 15.2 Create one trade plan

```bash
lark-cli base +record-upsert \
  --base-token <base> \
  --table-id "交易计划" \
  --json '{
    "计划ID":"PLAN-2026-001",
    "计划日期":"2026-03-29 08:55:00",
    "账户名称":"趋势波段账户",
    "股票代码":"002230",
    "股票名称":"科大讯飞",
    "市场板块":"主板",
    "所属行业":"AI应用",
    "主线题材":"AI应用",
    "策略名称":"平台突破",
    "周期级别":"30m弱转强",
    "逻辑摘要":"放量突破后回踩承接",
    "触发条件":"突破 49.35 后量价同步，且不跌破 47.05",
    "计划入场下限":49.2,
    "计划入场上限":49.49,
    "计划止损价":47.05,
    "计划止盈1":54.32,
    "计划止盈2":56.2,
    "计划仓位%":0.2055,
    "计划资金基数":707315.37,
    "计划状态":"已执行",
    "计划漏斗阶段":"下单执行",
    "有效截止日":"2026-04-02 15:00:00",
    "放弃原因":"无"
  }'
```

## 15.3 Search by business key when no `record_id` exists

```bash
lark-cli api POST /open-apis/bitable/v1/apps/<app_token>/tables/<table_id>/records/search \
  --data '{
    "field_names":["计划ID","股票代码","账户名称"],
    "filter":{
      "conjunction":"and",
      "conditions":[
        {"field_name":"计划ID","operator":"is","value":["PLAN-2026-001"]}
      ]
    }
  }'
```

## 15.4 Batch backfill

```bash
lark-cli api POST /open-apis/bitable/v1/apps/<app_token>/tables/<table_id>/records/batch_create \
  --data '{"records":[{"fields":{...}},{"fields":{...}}]}'
```

## 15.5 Upload entry screenshot

```bash
lark-cli base +record-upload-attachment \
  --base-token <base> \
  --table-id "交易表" \
  --record-id <record_id> \
  --field-id "入场图" \
  --file ./entry.png
```

---

## 16. Final decision boundary

对“AI 自动提交股票/交易”这个任务，默认结论如下：

1. 日常提交：用 `lark-cli base`
2. 单条新增/更新：用 `+record-upsert`
3. 聚合统计：用 `+data-query`
4. 附件：优先 `+record-upload-attachment`
5. workflow 创建与更新：继续用本地 `+workflow-*`
6. 只有以下三类情况才切 raw OpenAPI：
   - 需要按条件找旧记录并拿 `record_id`
   - 需要大批量回填
   - 需要自己控制素材上传到底层 `file_token`

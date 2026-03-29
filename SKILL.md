---
name: lark-trade-base-maintainer
description: Maintain and operate a Feishu/Lark trading Base for A-share price-action logging. Use when the user wants to add, remove, rename, or optimize fields/views/formulas in the trading Base; when the user needs help submitting daily trades or updating open positions; or when the agent must validate completeness, ask follow-up questions for missing required trade facts, upload attachments, and verify that the Base data, protocol, and templates stay accurate and in sync.
---

# Lark Trade Base Maintainer

## Overview

Maintain the user's live Feishu trading Base and the supporting submission docs as one system.

Default to the current live trading Base and treat `交易表` as the daily write target unless the user explicitly says otherwise.

## Source of Truth

Use these sources in this order:

1. Live Base structure returned by `lark-cli base +table-get` / `+field-list`
2. [`references/AI_STOCK_SUBMISSION_PROTOCOL.md`](references/AI_STOCK_SUBMISSION_PROTOCOL.md)
3. [`references/SUBMISSION_TEMPLATES.md`](references/SUBMISSION_TEMPLATES.md) — 全量字段 field_id 对照表、策略 record_id 对照表、各场景写入模板
4. [`templates/current_trade_submission_template.md`](templates/current_trade_submission_template.md)
5. [`references/ai-stock-submission-playbook.md`](references/ai-stock-submission-playbook.md)

If the docs disagree with the live Base, trust the live Base, then update the docs and templates in the same task.

## Tool Rules

- Prefer `lark-cli base +...`
- Use `lark-cli api ... records/search` only when `record_id` is missing and exact lookup is needed
- Never write formula / lookup / system fields
- Never send attachments through `+record-upsert`; use `+record-upload-attachment`
- Read the live field structure before building any payload

## Capability Router

### 1. Field Maintenance

Use this path when the user wants to:

- add fields
- remove fields
- rename fields
- change field type or display format
- tune labels, options, formulas, or dashboards
- optimize readability of the trading Base

Workflow:

1. Read the target table structure
2. Classify requested changes into add / rename / delete / reformat / formula change
3. Make the smallest safe change that satisfies the request
4. If a writable field changes, update:
   - `AI_STOCK_SUBMISSION_PROTOCOL.md`
   - `templates/current_trade_submission_template.md`
   - other submission templates in the same folder if they are now stale
5. Re-read the field list and confirm the final names and types

Guardrails:

- Never delete fields that contain real user data unless the user clearly asked for deletion
- Never silently rename a field that is still referenced by live formulas, dashboards, or templates without syncing those references
- When a dashboard metric looks wrong, verify both the source field type and the dashboard block binding before changing formulas

### 2. Daily Trade Intake

Use this path when the user gives a daily trade note, screenshots, or asks the agent to record a trade.

First classify the request:

- `开仓录入`
- `持仓补充`
- `平仓更新`
- `补图`
- `修正字段`

#### Required fields for `开仓录入`

The agent must collect ALL fields below. If any are missing, prompt the user for the missing ones before writing. Once all fields are provided, write immediately without further confirmation.

- `交易标题` — agent builds as `MM-DD 股票名称`
- `股票代码`
- `股票名称`
- `策略分组`
- `策略` — link to 策略库 record; agent resolves from 策略分组
- `状态` — always `持仓中`
- `开仓时间`
- `开仓价格`
- `止损价`
- `目标价`
- `投入金额`
- `入场逻辑`
- `入场图` — remind user to provide; uploaded via `+record-upload-attachment` after record creation

Rules:

- Build `交易标题` as `MM-DD 股票名称`
- Write `状态 = 持仓中`
- Resolve `策略` link from the strategy record_id mapping in `references/SUBMISSION_TEMPLATES.md`
- If the user didn't provide `入场图`, remind them: "入场图还没给，记得补上"

#### Required fields for `平仓更新`

The agent must collect ALL fields below. If any are missing, prompt the user for the missing ones before writing.

- a resolvable target record via `record_id` or exact search
- `状态` — always `已结束`
- `平仓时间`
- `平仓价格`
- `出场原因`
- `持仓过程摘要`
- `复盘一句话`
- `出场图` — remind user to provide; uploaded via `+record-upload-attachment` after record update

Rules:

- Write `状态 = 已结束`
- Update the existing record; do not create a new row for the close
- If the user didn't provide `出场图`, remind them: "出场图还没给，记得补上"
- If `持仓过程摘要` is a generic template sentence (e.g. "按预案执行"), push back and ask for specifics about this trade
- If `复盘一句话` is a generic template sentence, push back and ask for a specific reflection on this trade

### 2A. Equity Table Automation

When a `平仓更新` changes a trade from `持仓中` to `已结束`, the agent must also decide how `账户权益日表` is maintained.

There are two valid modes:

#### Preferred mode: `公式骨架模式`

Use this when the live `账户权益日表` has been converted so that derived values are formulas.

Principle:

- keep `交易表` as the only trade source of truth
- keep `账户权益日表` as a date scaffold table
- let formulas derive daily and cumulative values from `交易表`
- do not manually write daily PnL, cumulative PnL, equity, drawdown, or win/loss counts

Required behavior:

1. Confirm which `账户权益日表` fields are still writable anchors and which are formulas
2. Ensure date scaffold rows exist far enough ahead for the user's workflow
3. If the close date is beyond the latest scaffold row, extend the scaffold before reporting success
4. Keep the scaffold minimal; formula fields should include items such as:
   - `当日交易数`
   - `当日胜笔数`
   - `当日亏笔数`
   - `当日已实现盈亏`
   - `累计已实现盈亏`
   - `累计权益`
   - `回撤`
   - `日盈亏标题`
   - `日期标签`
   - `最新行标记`

Guardrail:

- if a value can be derived safely from the live `交易表`, prefer formula over skill-written storage

#### Fallback mode: `Skill回填模式`

Use this only when the live schema still stores derived fields and the user has not migrated them to formulas yet.

Principle:

- the agent may write stored fields in `账户权益日表`
- but it must recompute from `交易表`, not increment blindly from memory

Required behavior:

1. Find or create the close-date row in `账户权益日表`
2. Recompute all impacted daily fields from the current live `交易表`
3. Recompute all cumulative fields for the close date and every later date row that is affected
4. Rewrite the full affected range so the equity curve, drawdown, and daily counts stay consistent

Fields that must be treated as one recompute set in fallback mode:

- `当日交易数`
- `当日胜笔数`
- `当日亏笔数`
- `当日已实现盈亏`
- `累计已实现盈亏`
- `累计权益`
- `回撤`
- `日盈亏标题`
- `日期标签`
- `最新行标记`

Never do this in fallback mode:

- never add deltas by assumption without checking the live `交易表`
- never update only one cumulative field and leave the others stale
- never report success after a close update if the equity curve row for that close date is still missing

### 3. Completeness Enforcement

Never guess a required trade fact.

When the user's input is incomplete:

1. Identify only the missing required fields for the current stage
2. Ask focused follow-up questions for those missing fields
3. Keep asking until the required set is complete or the user explicitly defers the upload
4. Do not write partial trade facts that would make the record ambiguous

Follow-up style rules:

- Ask the smallest useful batch of missing questions
- Prefer direct field-oriented questions over broad prompts
- If multiple open records could match, stop and ask the user to disambiguate
- If an attachment path or file is missing, ask specifically for it

### 4. Record Matching and Idempotency

Prefer this order:

1. `record_id`
2. raw `records/search`
3. manual user confirmation

Default search keys for the current live Base:

- `交易标题`
- `股票代码`
- `开仓时间`
- optionally `状态 = 持仓中` for close updates

If search returns:

- `0` matches: create only if the request is clearly a new open trade
- `1` match: update that record
- `>1` matches: ask the user which one to update

### 5. Attachment Handling

Use `+record-upload-attachment` for:

- `入场图`
- `出场图`

Sequence:

1. create or update the record first
2. get the target `record_id`
3. upload attachments one field at a time
4. read the record back if attachment success is important to the task

### 6. Dashboard Metric Verification

Use this path when the user says a dashboard number is wrong, shows `0`, or does not match the table.

Default method:

1. Read the dashboard block config
2. Confirm which table and field the block is reading
3. Read the source table records directly
4. Compare the latest real value with the dashboard display
5. If the source record is non-zero but the dashboard shows zero, inspect the source field type before changing formulas

Current default metric source table:

- dashboard metrics such as `胜率`, `盈利因子`, `盈亏比` should normally be checked against `账户权益日表`

Typical root-cause order:

1. wrong dashboard block binding
2. source field exists but is not a standard numeric formula field
3. source formula is correct but display block needs rebinding or rebuilding

Never conclude that a metric formula is wrong until the live block config and the latest source row have both been checked.

## Current Live Base Defaults

Treat these as the default write target until the user says the schema changed:

- main write table: `交易表`
- manual strategy table: `策略库`
- derived daily table: `账户权益日表`

For architecture decisions, prefer this future state:

- `交易表` remains the only manually maintained trade ledger
- `账户权益日表` becomes a formula-driven date scaffold
- the agent only maintains scaffold coverage when needed, not daily PnL math

For the current live `交易表`, treat these as read-only computed fields:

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

## Post-Write Verification

After every real write:

1. Read the record back
2. Confirm the user-supplied fields persisted correctly
3. Confirm attachments are present if any were uploaded
4. Confirm expected computed fields are populated when applicable
5. If something is missing or inconsistent, keep working instead of reporting success

Examples:

- after `开仓录入`, confirm `交易标题` / `状态` / `开仓时间` / `开仓价格`
- after `平仓更新`, confirm `交易结果标签` / `持仓天数` / `净收益额` are no longer blank where they should be available
- after `平仓更新` with `公式骨架模式`, confirm the close date exists in `账户权益日表` and formula-driven values for that date are not blank where expected
- after `平仓更新` with `Skill回填模式`, confirm the close-date row plus every affected later row were refreshed consistently
- after dashboard metric fixes, confirm the block source field, the latest source-row value, and the visible dashboard value all match

## Documentation Sync Rule

Whenever field maintenance changes the live Base schema, also sync:

- `references/AI_STOCK_SUBMISSION_PROTOCOL.md`
- `references/SUBMISSION_TEMPLATES.md`
- `templates/current_trade_submission_template.md`
- `templates/canonical_trade_record.json`
- `templates/raw_search_by_unique_key.json`

Do not leave the live Base and the upload docs in different states.

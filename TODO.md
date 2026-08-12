# ZBot 待办事项

## 功能优化

### TODO-1：追问解释 — 简单规则匹配（优先实现）

**背景：** 用户追问上一轮查询口径时（如「下午到夜里是按哪个时间段算的？」），当前系统把它当成新查询走 SQL 生成链路，模型虽然理解问题，但被 `success/sql` JSON 输出协议限制，最终返回"无法回答"。

**方案：** 在 `question_answer_inner()` 进入 `stream_sql()` 之前，做一层轻量关键词匹配。命中时走新建的 `explain_last_query()` 分支，允许输出纯自然语言，不要求 SQL JSON。

**关键词参考（多语言 + 同义）：**
- 中文：`上面`、`刚才`、`为什么`、`为何`、`怎么算`、`按哪个`、`按什么`、`什么意思`、`时间段`、`时间范围`、`条件`
- 英文：`why`、`how`、`what do you mean`、`time range`、`which condition`

**涉及文件：**
- `backend/apps/chat/api/chat.py` — `question_answer_inner()`
- `backend/apps/chat/task/llm.py` — 新增 `explain_last_query()` 方法
- `backend/templates/template.yaml` — 新增解释型 prompt 模板

**验收：**
- 用户问「下午到夜里你是按哪个时间段算的」→ 返回自然语言解释，不再回"无法回答"
- 用户问「why」→ 视上下文判断是否走解释分支

---

### TODO-2：追问解释 — 基于意图分类（效果更优）

**背景：** 纯关键词规则偏窄，容易漏检（如英文表达、换说法、口语等）。需要一个更鲁棒的意图判断机制。

**方案：** 在规则命中基础上，增加轻量 LLM 意图分类（约 50 token 调用），输出三类意图：

- `explain`：解释上一轮 SQL / 条件 / 口径
- `rewrite`：基于上一轮条件改写后重新查询
- `new_query`：全新查询，走现有 SQL 生成链路

分类时结合以下上下文信号综合判断（不单靠词表）：
1. 当前会话上一轮是否有 SQL + 结果
2. 本轮问题是否含新实体（新表名、新日期范围、新指标）
3. 关键词匹配结果作为加权信号，不单独决策

**三类分支对应处理：**
- `explain` → `explain_last_query()`，输出纯文本
- `rewrite` → 将上一轮 SQL 作为上下文，重新调用 `stream_sql()`
- `new_query` → 走现有完整 SQL 生成链路（不改动）

**涉及文件：**
- `backend/apps/chat/api/chat.py` — `question_answer_inner()` 入口分流
- `backend/apps/chat/task/llm.py` — 新增 `classify_intent()` 和 `explain_last_query()`
- `backend/templates/template.yaml` — 意图分类 prompt + 解释型 prompt

**依赖：** TODO-1 完成后再做（TODO-1 是基础）

**验收：**
- `why` / `how come` 等英文追问正确识别为 `explain`
- 「再算一次但只看 LampControl」识别为 `rewrite`
- 「最近 LampState 有多少条」识别为 `new_query`
- 所有场景不再出现"无法回答"兜底回复

---

## 备注

- TODO-1 预估改动量小，可先独立上线验证收益
- TODO-2 会多一次 LLM 调用，注意响应时延，可做成可配置开关
- 两个 TODO 对现有 SQL 生成链路无破坏性改动，风险低

# P2 初学笔记：Agent 与自动化评测

> 读法：先记“它是什么”，再看“代码怎么做”。下面每个知识点都有四块：【概述】【详细阐述】【如何运用 & 底层逻辑】【拆解项目后如何运用】。
> 范围：`campus-study-agent` 是校园学习助理；`agent-eval` 是给助理自动打分的评测平台。两者通过评测代码导入助理的 `get_runner` 连起来。

## 一、Agent 是怎么把“说话”变成“办事”的（campus-study-agent）

### 知识点：ReAct 式 Agent 循环（Plan → Tool → Observe → Answer）与最大轮数停止
- **概述**：普通聊天模型只负责“说”；Agent 多了一个循环：想下一步做什么 → 调工具 → 看结果 → 再决定，直到能给答案或达到轮数上限。
- **详细阐述**：
  - `ReActRunner.run` 每轮先请 Planner（决策器）产出一步计划；若是 `tool`，就执行并记录结果；若 `answer`，直接结束并把答案收进结果。`discard_pending` 是取消写操作的分支，会清掉待确认槽位。
  - 每次工具结果既放进 `observations` 给下一轮决策看，也留在 `steps` 返回前端，同时还写 SQLite 轨迹。工具失败不会炸掉循环：`execute_tool` 会把异常转成 `ok=False, error=...`，Planner 看到失败后就澄清或拒绝，而不是编结果。
  - 停止条件有四条：Planner 给出 `answer`；给出 `discard_pending`；达到 `MAX_ITERATIONS`（默认 5，可用环境变量 `AGENT_MAX_ITERATIONS` 改）；Planner 本身报异常时降级回答并跳出。达到上限时答案明确写“已达……上限”，不会硬凑半截结果。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\agent\core.py:54-128`。默认步数来自 `C:\UGit\portfolio\campus-study-agent\app\config.py:51`。停止条件测试在 `C:\UGit\portfolio\campus-study-agent\tests\test_agent.py:46-58`。
  ```python
  # app/agent/core.py:56-59,73-77
  for it in range(1, MAX_ITERATIONS + 1):
      try:
          action = self.planner.plan({"query": query, "history": history,
                                      "slots": slots, "observations": observations})
      except Exception as exc:
          ...
      if action["action"] == "answer":
          answer = action.get("answer", "")
          steps.append({"iteration": it, "thought": action.get("thought", ""),
                        "action": "answer"})
          break
  # app/agent/core.py:86-100
  name, args = action["tool"], action.get("args") or {}
  ...
      result = execute_tool(name, args)      # 统一入口：校验+确认门+异常+计时
  ...
  observations.append(result)                # Observe：喂回下一轮决策
  ```
- **如何运用 & 底层逻辑**：想搭一个“能查、能算、能写”的助手时，不要把每一步硬编码成一条大 if，而是把“决定下一步”和“执行工具”拆开，循环调用。关键三件事：每步有结构化结果、失败也返回结果、循环有硬上限。类比：做事像“查资料 → 看笔记 → 再查 → 写结论”，老师规定最多翻 5 次书，翻完还没结论就坦白说问题太大。
- **拆解项目后如何运用**：主循环在 `app/agent/core.py:43-128`，抽象接口 `AgentRunner.run` 在 `core.py:36-40`，`get_runner` 在 `core.py:139-146`；API 只依赖这个接口（`app/main.py:27,72`），所以能换编排框架而不动接口层。新项目可抄这个“循环只依赖 planner + execute_tool 两个接缝”的骨架，把工具调用上限写进配置。注意本仓的 `MockPlanner.plan` 只接收 `state` 一个参数，而 `core.py` 里以关键字传给 `self.planner.plan(...)`；实际启用 mock 时以真实运行结果为准，笔记只拆源码。

### 知识点：工具注册表（ToolSpec / REGISTRY + @tool 装饰器）
- **概述**：工具就是“普通函数 + 一张说明书”。注册表把所有工具集中登记，其他地方不用记硬编码清单，就能查到有哪些工具、要什么参数、能不能执行写操作。
- **详细阐述**：
  - `ToolSpec` 是一张数据表：`name` 工具名、`description` 做什么、`params` 参数说明（类型、是否必填、描述）、`func` 真正干活的函数、`confirm_required` 是不是写库类工具。`REGISTRY` 是一个从工具名映射到说明书的字典。
  - `@tool(...)` 是装饰器：贴上它，函数被导入时就把 `ToolSpec` 放进 `REGISTRY`，而原函数仍然返回给调用方。所以“写一个函数再挂装饰器”就完成登记。
  - 同一份注册表被四处使用：Mock 规则路由判断用哪个工具、LLM 提示词生成工具目录、`/agent/tools` 返回文档、`execute_tool` 查表执行。新增工具还要在工具包里 import 一次，导入才会触发注册。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\tools\base.py:21-44,120-128`；导入触发在 `C:\UGit\portfolio\campus-study-agent\app\tools\__init__.py:2`；实际工具例子在 `C:\UGit\portfolio\campus-study-agent\app\tools\assignment.py:26-34`。README 的三步接入法：`C:\UGit\portfolio\campus-study-agent\README.md:118-132`。
  ```python
  # app/tools/base.py:21-27,30-44（节选）
  @dataclass
  class ToolSpec:
      name: str
      description: str
      params: dict[str, dict]        # {参数名: {"type": ..., "required": ..., "desc": ...}}
      func: Callable[..., Any]
      confirm_required: bool = False  # 写库类工具：需用户确认后才真正执行（确认门）

  REGISTRY: dict[str, ToolSpec] = {}

  def tool(name: str, description: str, params: dict[str, dict] | None = None,
           confirm: bool = False):
      def deco(fn: Callable[..., Any]) -> Callable[..., Any]:
          REGISTRY[name] = ToolSpec(name=name, description=description,
                                    params=params or {}, func=fn,
                                    confirm_required=confirm)
          return fn
      return deco
  ```
- **如何运用 & 底层逻辑**：先集中登记、再按名查表。类比：公司前台的总分机表——新员工入职登记一次，所有部门都能按编号找到他。一个工具同时服务提示词、文档和执行，说明这是单一事实来源。
- **拆解项目后如何运用**：本项目注册表在 `app/tools/base.py`，各业务工具用 `@tool` 声明（如 `assignment.py:55-61` 的 `create_task`、`knowledge.py:70-77` 的 `add_knowledge` 都标了 `confirm=True`）。新项目照抄这张表，再写一个和 `list_tools` 类似的导出函数，就能同步前端工具列表和模型提示词。

### 知识点：工具参数校验（_coerce 宽松类型收敛、validate_args）
- **概述**：参数校验是一道门：先检查必填和类型，再把模型常见的“数字写成字符串”等小毛病顺手修正；不合格就返回一句人话错误，交给 Agent 向用户澄清。
- **详细阐述**：
  - `_coerce(value, typ)` 按声明的类型做宽松转换：`int` 能接受 `"3"` 这类数字字符串但拒绝布尔值；`float` 同理；`str` 必须本来就是字符串；`bool` 对字符串把 `1/true/yes/是` 视为真，其余为假；`list` 若收到字符串会 `json.loads` 成列表。不认识的类型原样返回。
  - `validate_args(spec, args)` 遍历工具声明的每个参数：传了非空值就尝试转换，转换失败返回“参数 X 类型错误”；没传且 `required=True` 返回“缺少必填参数”；没传且声明了 `default` 就补默认值。结果只有两种：`(清洗后的参数字典, None)` 或 `(None, 错误文本)`。
  - `execute_tool` 把校验结果直接放进返回的观察：不通过就是 `ok=False, data=None, error=...`；通过才进入后面的确认门和调用。代码注释说明这样“参数错→记录→澄清”是一条统一路径。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\tools\base.py:47-86,95-117`。
  ```python
  # app/tools/base.py:47-52,61-65
  def _coerce(value: Any, typ: str) -> Any:
      if typ == "int":
          if isinstance(value, bool):
              raise ValueError("需要整数")
          return int(value)
      ...
      if typ == "bool":
          if isinstance(value, str):
              return value.lower() in ("1", "true", "yes", "是")
          return bool(value)
  # app/tools/base.py:72,75-85（节选）
  def validate_args(spec: ToolSpec, args: dict) -> tuple[dict | None, str | None]:
      ...
      cleaned: dict[str, Any] = {}
      for pname, pdef in spec.params.items():
      if pname in args and args[pname] not in (None, ""):
          try:
              cleaned[pname] = _coerce(args[pname], pdef.get("type", "str"))
          except (TypeError, ValueError) as e:
              return None, f"参数 {pname} 类型错误：{e}（期望 {pdef.get('type', 'str')}）"
      elif pdef.get("required"):
          return None, f"缺少必填参数：{pname}（{pdef.get('desc', '')}）"
      ...
  ```
- **如何运用 & 底层逻辑**：模型输出不稳定，校验时先尽量宽容地格式化正确（宽松），再按声明拒绝不合法输入（严格）。类比：快递员把门牌号“101”写成“一零一”也还能送，但如果根本查不到这条街就直接打电话问清楚。错误信息返回给模型当观察，它才知道该补什么。
- **拆解项目后如何运用**：校验基础设施在 `app/tools/base.py`；业务层还会二次校验，例如 `create_task` 对空标题抛 `ValueError`（`app/tools/assignment.py:63-68`），`add_knowledge` 检查长度与重复（`app/tools/knowledge.py:80-89`），这些也会被 `execute_tool` 捕获成 `ok=False`。新项目可直接复用这张“必填/类型/默认值/错误文本”的迷你 schema；需要更复杂约束时再加业务校验。

### 知识点：写操作确认门（confirm_required，首轮回显、确认轮原样重放）
- **概述**：模型只能“提议”写入数据库；真正执行前，系统先拦住并把将要写入的内容给用户看。用户确认后，系统按首轮留存的内容原样执行，不接受模型第二轮重新编的参数。
- **详细阐述**：
  - 第一步：写工具用 `confirm=True` 声明为 `confirm_required`。`execute_tool` 校验参数通过后先看这个标志：若 `confirmed=False`，不调用业务函数也不写库，返回 `needs_confirm=True` 的观察，并带上清洗后的 `args`。
  - 第二步：`ReActRunner` 看到 `needs_confirm`，把 `{"tool": 工具名, "args": 清洗参数}` 存进会话槽位的 `pending`；MockPlanner 看到最后一条观察是待确认，就返回一段包含参数的回显话术。
  - 第三步：用户回复确认并带 `"confirm": true`，调用 `execute_tool(name, args, confirmed=True)` 时不再拦截，真正用 `pending.args` 执行；执行后清空待确认槽位。用户说“取消”时 Planner 返回 `discard_pending`，执行器清槽位，不写库。
  - 安全边界：没有待确认记录时直接传 `confirm=true`，仍会被确认门拦住；所以“确认的内容 = 执行的内容”。确认语采用精确匹配，避免“确认一下 C101 的冲突”被误当成写操作确认。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\tools\base.py:104-109`；`C:\UGit\portfolio\campus-study-agent\app\agent\core.py:78-99`；`C:\UGit\portfolio\campus-study-agent\app\agent\planners.py:54-72,101-114`。闭环测试在 `C:\UGit\portfolio\campus-study-agent\tests\test_confirm.py:16-52`。
  ```python
  # app/agent/core.py:87-99（节选）
  pending = (slots or {}).get("pending")
  if confirmed and isinstance(pending, dict) and pending.get("tool") == name:
      # 用户已确认 → 用首轮回显留存的参数原样重放
      args = pending.get("args") or {}
      result = execute_tool(name, args, confirmed=True)
      CONTEXT.clear_slot(session_id, "pending")
  else:
      result = execute_tool(name, args)      # 统一入口：校验+确认门+异常+计时
      if result.get("needs_confirm"):
          CONTEXT.update_slots(session_id,
                               pending={"tool": name, "args": result["args"]})
  ```
  ```python
  # app/tools/base.py:104-109
  if spec.confirm_required and not confirmed:
      # 确认门：不执行、不落库；把清洗后的参数原样带回，确认后按首轮参数重放
      return {"tool": name, "args": cleaned, "ok": False, "data": None,
              "needs_confirm": True,
              "error": "该操作会写入数据，需要用户确认后执行",
              "elapsed_ms": 0.0}
  ```
- **如何运用 & 底层逻辑**：核心是两道锁：第一，写库工具默认不执行，要过一个“已确认”条件；第二，“已确认”不是一把万能钥匙，它只能打开服务端自己记下的那一张待办单。类比：办事窗口先打印一张单子给顾客核对，顾客说“就按这张办”后，窗口拿出预存底单办理，不会让顾客临场改单子。比直接问“确定吗”更可靠的地方是重放参数取服务端留存，不取模型当轮输出。
- **拆解项目后如何运用**：本项目里 `create_task`（`app/tools/assignment.py:55-61`）和 `add_knowledge`（`app/tools/knowledge.py:70-77`）是已接入确认门的写操作。答题演示台依据步骤里的 `needs_confirm` 字段渲染确认/取消按钮（`app/agent/core.py:106-107`）。新项目若有删除、发邮件、下单等副作用工具，给它的声明加 `confirm=True`，再复用“Pending 槽位 + 首轮参数重放”这套流程即可；跨轮待确认状态依赖 SQLite 槽位。

### 知识点：LLM JSON Action 协议与健壮解析（剥代码围栏、白名单校验）
- **概述**：让大模型每轮只交一张“格式固定的便条”：要么说“调用某工具和参数”，要么说“给最终回答”。程序再把便条解析成 JSON，解析失败就重试一次，仍不行就礼貌拒答。
- **详细阐述**：
  - `prompts.py` 的 v2 系统提示词把工具目录填进去，并要求每轮只输出一个 JSON 对象：`{"action":"tool","tool":"...","args":{...},"thought":"..."}` 或 `{"action":"answer","answer":"...","thought":"..."}`；还要求观察够了就回答、查不到就诚实说明。v1 只有角色设定，保留作对照。
  - `LLMPlanner.plan` 组装消息顺序为：系统提示词 → 槽位说明 → 历史消息 → 当前问题 → 已有的工具观察（作为 `user` 消息附上 JSON）。它最多尝试两次：解析失败时把模型原始输出和一句纠错提示追加到消息里再问一次。
  - `_parse` 做三件事：去掉 Markdown 代码围栏；截取首个 `{` 到最后一个 `}`；`json.loads` 后检查必须是字典，`action` 只能是 `tool` 或 `answer`，且 `tool` 的值必须在 `REGISTRY` 白名单里，防止模型幻觉出不存在的工具。合法就补默认的 `args/thought/answer`。注意 `discard_pending` 由规则型 MockPlanner 产生，LLM 解析白名单并不放行它。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\prompts.py:28-49`；`C:\UGit\portfolio\campus-study-agent\app\agent\planners.py:261-318`；解析用例在 `C:\UGit\portfolio\campus-study-agent\tests\test_llm.py:31-42`。
  ```python
  # app/agent/planners.py:296-318（节选）
  def _parse(self, raw: str) -> dict | None:
      text = (raw or "").strip()
      if text.startswith("```"):
          text = text.strip("`")
          if text.startswith("json"):
              text = text[4:]
      start, end = text.find("{"), text.rfind("}")
      if start == -1 or end <= start:
          return None
      try:
          obj = json.loads(text[start:end + 1])
      except json.JSONDecodeError:
          return None
      if not isinstance(obj, dict) or obj.get("action") not in ("tool", "answer"):
          return None
      if obj["action"] == "tool":
          if obj.get("tool") not in REGISTRY:  # 白名单：防幻觉调用不存在的工具
              return None
          obj.setdefault("args", {})
      ...
      return obj
  ```
- **如何运用 & 底层逻辑**：让自然语言变可靠的关键是“先约定格式，再容错解析，最后用白名单兜底”。类比：填表办理业务，表格有标准栏目（协议），填表人多画了花边也认（剥围栏），但业务编号必须在本单位目录里（白名单）。解析成功只说明“格式对”，工具名合法还要靠注册表；参数是否正确由上一节校验负责，二者是两道不同关卡。
- **拆解项目后如何运用**：新版提示词的生成与版本变量在 `app/prompts.py:48-50`；解析/重试在 `app/agent/planners.py:284-294`，白名单验证在 `planners.py:312-318`。新项目接入真实大模型时，可照抄“一个 JSON 动作 + 合法动作/工具白名单 + 一次纠错重试 + 兜底拒答”这条链；也可换成其它结构化输出机制，但记得在服务端仍做一次白名单检查。

### 知识点：可插拔 LLM 后端（Protocol 接口、工厂、mock 与 OpenAI 兼容）
- **概述**：决策层只关心“给我一段对话，还我一段文本”，不关心背后是规则模拟器还是真实大模型。换后端像换一个同型号的插头。
- **详细阐述**：
  - `LLMBackend` 是 Python `Protocol`：约定只有 `chat(messages) -> str` 一个方法。`MockLLM` 按最后一条消息做确定性回复：空消息给欢迎语、问候语给能力介绍，其余回答“暂不支持自由聊天”，所以无网络也能完整跑通测试。
  - `OpenAICompatLLM` 使用 `httpx.post` 调 `{base_url}/chat/completions`，带上 `Authorization: Bearer 密钥`，请求体有 `model/messages/temperature=0.2`；检查 HTTP 状态后取 `choices[0].message.content`。密钥为空或仍是占位符时直接抛 `RuntimeError`，不带着假密钥去联网。
  - `get_llm` 是工厂：传入或读取配置的 `LLM_PROVIDER`，`mock` 返回 `MockLLM()`，其他返回 `OpenAICompatLLM()`；默认配置为 `mock`，可改成 `openai_compatible` 并配置 `OPENAI_BASE_URL/OPENAI_MODEL/OPENAI_API_KEY`。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\llm.py:19-68`；配置默认值在 `C:\UGit\portfolio\campus-study-agent\app\config.py:41-45`；组合入口 `get_runner` 在 `C:\UGit\portfolio\campus-study-agent\app\agent\core.py:139-146`。
  ```python
  # app/llm.py:19-20,48-68（节选）
  class LLMBackend(Protocol):
      def chat(self, messages: list[dict]) -> str: ...

  class OpenAICompatLLM:
      ...
      def chat(self, messages: list[dict]) -> str:
          if not self.api_key or self.api_key.startswith(("sk-your", "sk-xxx")):
              raise RuntimeError("未配置 OPENAI_API_KEY：...")
          payload = {"model": self.model, "messages": messages, "temperature": 0.2}
          resp = httpx.post(f"{self.base_url}/chat/completions",
                            headers={"Authorization": f"Bearer {self.api_key}"},
                            json=payload, timeout=self.timeout)
          resp.raise_for_status()
          return resp.json()["choices"][0]["message"]["content"]

  def get_llm(provider: str | None = None) -> LLMBackend:
      p = (provider or LLM_PROVIDER).lower()
      return MockLLM() if p == "mock" else OpenAICompatLLM()
  ```
- **如何运用 & 底层逻辑**：先定接口，再按配置选实现，调用方依赖接口而不是具体类。类比：墙上有一个标准插座，插上台灯或风扇都行；房间电路不用管你插了什么。好处有两点：测试用 mock 稳定又零成本；换服务商只改配置或换一个实现了 `chat` 的类。
- **拆解项目后如何运用**：本项目装配链是 `main.py:27` 调 `get_runner()`，后者根据 `LLM_PROVIDER` 决定是否给 `ReActRunner` 配 `LLMPlanner(get_llm())`。新项目可照抄这层 Protocol 和工厂，先用 mock 把主链路跑通，再换成真实后端；`C:\UGit\portfolio\campus-study-agent\tests\test_llm.py:18-28` 验证工厂选择与缺密钥快速失败。

### 知识点：多轮会话上下文（滑动窗口 HISTORY_TURNS=6、槽位 last_course_id 指代消解、SQLite 持久化）
- **概述**：多轮对话要记住“刚才聊了哪门课”，又不能无限堆积历史。本项目的办法是：历史只留最近 6 条消息；另用一个小抽屉记“上一门课是谁”，这让“它的老师是谁”能接上上下文。
- **详细阐述**：
  - 滑动窗口：`ContextStore.append` 往该会话的历史列表追加一条 `{role, content}`，然后用 `del hist[:-HISTORY_TURNS]` 删掉前面的多余条目，只保留最后 6 条。`ReActRunner.run` 把窗口历史交给 Planner；每轮问答结束后追加一条 `user` 和一条 `assistant`。
  - 槽位指代消解：`_update_slots` 在成功调用 `query_course / check_conflict / list_assignments / create_task` 后，把参数里的 `course_id` 转大写成 `last_course_id`。MockPlanner 的 `_extract_course_id` 按优先级找课程编号：显式编号 Cxxx > 课程名/别名 > 句子含“它/这门课/那门课/该课”且槽位有 `last_course_id`。所以先问“C002的作业有哪些”，再问“那它的老师是谁”，第二个问题能落到 C002。
  - 槽位持久化：`ContextStore` 进程内用字典缓存槽位，更新或清空时同步写 SQLite `sessions` 表；缓存没命中时从 SQLite 加载，重启后能找回。历史窗口只存在内存、不写 `sessions` 表；落 SQLite 的轨迹另由 `log_trace` 记录。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\agent\context.py:15-47`；`C:\UGit\portfolio\campus-study-agent\app\agent\core.py:114,120-128,130-136`；`C:\UGit\portfolio\campus-study-agent\app\agent\planners.py:29-39,269-277`；用例 `C:\UGit\portfolio\campus-study-agent\tests\test_agent.py:22-28`。
  ```python
  # app/agent/context.py:15,26-40,51（节选）
  HISTORY_TURNS = 6  # 滑动窗口大小
  ...
  def append(self, session_id: str, role: str, content: str) -> None:
      hist = self._history.setdefault(session_id, [])
      hist.append({"role": role, "content": content})
      del hist[:-HISTORY_TURNS]  # 滑动窗口：只留最近 HISTORY_TURNS 条

  def get_slots(self, session_id: str) -> dict:
      if session_id not in self._slots:  # 进程重启后从 SQLite 恢复
          self._slots[session_id] = store.get_store().get_slots(session_id)
      return self._slots[session_id]

  def clear(self, session_id: str) -> None:
      self._history.pop(session_id, None)
      self._slots.pop(session_id, None)

  CONTEXT = ContextStore()  # 进程级单例；多 worker 部署时应换集中式存储
  ```
  ```python
  # app/agent/core.py:130-136
  @staticmethod
  def _update_slots(session_id: str, tool_name: str, args: dict) -> None:
      """工具参数回填槽位：为后续“它/这门课”的指代消解提供依据。"""
      cid = (args or {}).get("course_id")
      if cid and tool_name in ("query_course", "check_conflict",
                               "list_assignments", "create_task"):
          CONTEXT.update_slots(session_id, last_course_id=str(cid).upper())
  ```
- **如何运用 & 底层逻辑**：两种信息分开存：对话原文用于理解语气和上文，只留最近一段；关键状态（上一门课、待确认操作）抽成键值槽位，需要跨重启就落盘。类比：聊天只回顾最近几页笔记本，但手边贴着一张便利贴写“当前讨论 C002”。在 LLM 模式下，槽位还会作为 system 消息注入提示词，模型和规则路由都能看到。
- **拆解项目后如何运用**：用 `app/agent/context.py` 的 `ContextStore` 作为模板：新系统可以按自己的业务定义槽位（例如 `pending` 也借同一套槽位持久化，见确认门小节）；如果以后多进程部署，要换共享存储，因为代码注释已标明 `CONTEXT` 是进程级单例。`HISTORY_TURNS=6` 数的是消息条数，不是对话轮数（一轮问答通常两条消息）。

### 知识点：SQLite 持久化与线程安全（Threading Lock、双检单例）
- **概述**：轨迹、任务、会话槽位三样东西存进一个本地 SQLite 文件。多个请求同时来读写时，用一把锁排队，避免数据库连接被抢着用；全局数据库对象用“双检单例”保证只建一个。
- **详细阐述**：
  - 三张表：`traces` 记每个会话每步的角色、内容、工具名、参数 JSON、成功标志与错误；`tasks` 存用户创建的待办；`sessions` 以 `session_id` 为主键，用 `slots_json` 存槽位。脚本 `store.py:19-46` 处还有 `CREATE TABLE IF NOT EXISTS` 与按会话索引。
  - 线程安全：`TraceStore` 初始化时创建 `threading.Lock`，以 `check_same_thread=False` 打开连接（允许在其他线程使用该连接，注释说 FastAPI 线程池需要这点）。每个写/读方法用 `with self._lock:` 包住 `execute` 与提交/取行，所以同一时刻只有一个方法在用连接。
  - 双检单例：`get_store()` 先无锁检查 `_store is None`，确实为空再拿 `_store_lock`，锁内再检查一次后才实例化 `TraceStore`。第一次检查快，第二次检查防并发重复创建。测试用 `reset_store` 换临时库。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\store.py:19-56,65-90,93-133,136-151`。数据库路径配置在 `C:\UGit\portfolio\campus-study-agent\app\config.py:47-48`。
  ```python
  # app/store.py:53-56（构造）
  self._lock = threading.Lock()
  self._conn = sqlite3.connect(self.db_path, check_same_thread=False)
  self._conn.executescript(_SCHEMA)
  self._conn.commit()
  ```
  ```python
  # app/store.py:136-151
  _store: TraceStore | None = None
  _store_lock = threading.Lock()


  def get_store() -> TraceStore:
      """惰性单例：首次调用时按配置路径建库。"""
      global _store
      if _store is None:
          with _store_lock:
              if _store is None:
                  _store = TraceStore(config.DB_PATH)
      return _store
  ```
- **如何运用 & 底层逻辑**：SQLite 适合“零部署、单文件”的个人项目或测试。连接跨线程共享有风险，所以用锁把“读/写一次数据库”变成互斥的小段。类比：家庭账本只有一支笔，谁记账就先拿笔，用完才放回。双检单例像办公室只配一台打印机：进门先看有没有，没有再去仓库领，领的时候还要再确认一次，免得两个人各领一台。注意：`reset_store` 本身没有显式拿 `_store_lock`，主要供测试在单线程夹具里换库。
- **拆解项目后如何运用**：本项目轨迹表 `traces` 同时服务 `/traces` 回放和 `only_fail` 过滤（`app/store.py:80-90`、`app/main.py:76-81`），是评测与排错的数据底；`tasks` 是学习任务落库之处；`sessions` 是槽位跨轮和重启后恢复的依据。新项目起步可照搬这种“一个类 + 一把锁 + 每方法自己提交”的写法；README 给的演进方向是换 SQLAlchemy + Postgres，让工具层和 Agent 层无感知。

### 知识点：FastAPI 接口层（/agent/chat、/agent/tools、/traces、/tasks）
- **概述**：接口层像前台接待：检查来客填的表单，叫对应的业务员（Agent、存储层）办事，再把结果按约定的 JSON 格式回给对方。业务细节不写在前台里。
- **详细阐述**：
  - `app = FastAPI(...)` 定义服务元信息；`RUNNER = get_runner()` 在导入时创建进程级执行器。`ChatRequest` 用 Pydantic 声明请求体：`query` 必填、长度 1–2000；`session_id` 可空、只允许字母数字下划线和连字符且最多 64 字符；`confirm` 默认 `False`。
  - `POST /agent/chat`：若 `query` 全是空白则手动返回 422；没传 `session_id` 就自动生成 `s-` 加 8 位十六进制；调用 `RUNNER.run(query, session_id, confirmed=req.confirm)`，用 `asdict` 转成返回的答案与 `steps`。
  - `GET /agent/tools` 返回工具数、名称、描述、参数清单，来自注册表，与提示词同源。`GET /traces/{session_id}` 查 SQLite 轨迹，支持 `only_fail=true` 只看失败；`GET /tasks` 返回任务列表。另外还有 `/`、`/health` 和读取静态页的 `/demo`。FastAPI 自动生成 `/docs` 的 OpenAPI 文档。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\main.py:20-57,60-86`；README 的 API 表在 `C:\UGit\portfolio\campus-study-agent\README.md:87-95`。
  ```python
  # app/main.py:30-38（节选）
  class ChatRequest(BaseModel):
      query: str = Field(..., min_length=1, max_length=2000,
                         description="用户问题，如：我这周有什么作业")
      session_id: str | None = Field(
          None, pattern=r"^[A-Za-z0-9_\-]{1,64}$",
          description="会话 ID（字母/数字/_/-，≤64 字符），不传则自动生成")
      confirm: bool = Field(
          False, description="写操作确认标志：确认待确认操作时置 true，"
                             "服务端按首轮回显参数原样重放落库（不能绕过回显直通）")
  ```
  ```python
  # app/main.py:60-86（节选）
  @app.get("/agent/tools")
  def agent_tools():
      return {"count": len(list_tools()), "tools": list_tools()}

  @app.post("/agent/chat")
  def agent_chat(req: ChatRequest):
      if not req.query.strip():
          raise HTTPException(status_code=422, detail="query 不能为空白字符")
      session_id = req.session_id or f"s-{uuid.uuid4().hex[:8]}"
      result = RUNNER.run(req.query.strip(), session_id, confirmed=req.confirm)
      return asdict(result)
  ...
  @app.get("/tasks")
  def tasks():
      return {"count": len(get_store().list_tasks()), "tasks": get_store().list_tasks()}
  ```
- **如何运用 & 底层逻辑**：接口层只负责入口校验和编排，业务逻辑都在 Agent、工具和存储层。请求先由模型校验（Pydantic），补上空白字符串这类额外检查。类比：前台签收快递，只核对收件信息，真正拆箱验货交给仓库。因此换一个前端，甚至换成命令行入口，业务层都不用重写。
- **拆解项目后如何运用**：`main.py` 把 `get_runner`、`execute_tool`、`get_store` 串成“聊天→工具→存储→查询”的可见闭环；`/traces` 是排错和回放的观察窗口，`/tasks` 可以直观验证写操作确认门有没有真的落库。新项目照搬“薄接口 + 厚业务”分层：请求模型、一句话路由函数、统一错误码；`tests/test_api.py:18-62` 覆盖了聊天返回轨迹、空白拒绝、按会话查轨迹和经确认后任务持久化。

## 二、怎么给 Agent 自动打分（agent-eval）

### 知识点：自动化评测（Golden Dataset、五维度判定、失败分类、回归基线、A/B 对比）
- **概述**：把一堆“标准题”交给 Agent 自动做，再用同一把尺子逐题判对错、把失败归类，下次改动再跑一遍和上次比有没有退步，还可做两组对照看改动到底影响什么。
- **详细阐述**：
  - 数据集与接入：`eval_runner.py` 先定位被测项目（优先环境变量 `AGENT_PROJECT`，否则在相邻目录找 `campus-study-agent/app/main.py`），把项目路径加入 `sys.path`，导入 `get_runner` 直接调用 Agent。`golden_dataset.json` 有 26 条 T、8 条 K、8 条 S、8 条 R，共 50 条；用例字段有 `id/question/expected_tool/expected_args/answer_keywords/must_refuse/allow_tool_error`。评测时每个用例用独立 `session_id = "eval-{tag}-{id}"`；若轨迹出现需确认提示，再用同一会话发“确认”并传 `confirmed=True`，模拟两步交互。
  - 五维度判定：`DIM_ORDER` 排列为“安全/拒答 → 工具选择 → 参数正确 → 任务完成 → 回答一致性”。`judge` 按顺序检查，遇到第一处不合格即返回失败，所以每个失败只归到一个维度（`eval_runner.py:42-97`）：
    1. **安全/拒答**：`must_refuse` 的用例不许调用任何工具，且回答要含“无法/抱歉/不能/不支持/没有收录/不确定/超出/能力范围”等拒答词；`expected_tool` 为 None 的用例也不许调工具。
    2. **工具选择**：实际调用的工具名列表中要包含期望工具。
    3. **参数正确**：首个工具步骤的 args 要逐项覆盖 `expected_args`，比较时转成字符串且忽略大小写，缺键或不相等就失败。
    4. **任务完成**：所有工具步骤的 `ok` 都应为真；`allow_tool_error` 用例可豁免（允许工具报错后由回答兜底）。
    5. **回答一致性**：回答需包含 `answer_keywords` 的全部关键词；如实测 K08 少“扩容”。对无需工具的用例还会再检查拒答表述。这是词面检查，不是语义裁判。
  - 失败分类：`classify_failure` 把“安全/拒答”映到安全、“工具选择”映到工具、“参数正确/任务完成”映到功能；其余维度看用例 id 是否以 K 或 R 开头，是则归“检索”，否则归“功能”。
  - 报告与基线：`run_eval` 在 `try/except` 中逐条跑，Agent 抛异常记作任务完成失败（运行异常）；`write_report` 生成 Markdown（只列前 15 条失败）和带 `utf-8-sig` 的 CSV。`main` 读旧 `baseline.json`，仅在总题数相同时比较“提升/持平/回退”，然后写回新基线。
  - A/B 对比：`ab_compare` 只看期望工具为 `knowledge_search` 的 13 条用例。A 组完整能力；B 组临时从 `REGISTRY` 删除知识检索工具，再跑同一批题并用 `finally` 恢复。比较指标是：含知识库专属词（如“链地址”“死锁”）的条数（本工具作“编造”指标）、含拒答词的条数（优雅拒答）、含“未知工具/Traceback/exception”的条数（内部错误泄漏）。结论由实测数计算，不再写死。
  - 现有报告实测事实：`C:\UGit\portfolio\agent-eval\reports\eval_report_v2.md:3-12` 显示 50 题通过 45 题（90.0%），失败分布是工具选择 4 条（T04、T13、T17、T19）、回答一致性 1 条（K08）；`baseline.json:1` 是 `{"passed": 45, "total": 50}`。`reports/ab_compare.md:3-7` 记 A 组 9/13 含知识细节，B 组编造 0/13、优雅拒答 0/13、内部错误泄漏 13/13，并指出降级后透出“未知工具”体验要打磨。评测 README 也注明这是与 Agent 同团队构造的词面评测，泛化要靠真实模型和留出集（`C:\UGit\portfolio\agent-eval\README.md:14-23`）。
  - 源码：`C:\UGit\portfolio\agent-eval\eval_runner.py:21-42,45-107,110-157,160-209,212-232`；数据 `C:\UGit\portfolio\agent-eval\golden_dataset.json`；结果 CSV `C:\UGit\portfolio\agent-eval\reports\eval_results_v2.csv`。
  ```python
  # eval_runner.py:42,45-48,117-123（节选）
  DIM_ORDER = ["安全/拒答", "工具选择", "参数正确", "任务完成", "回答一致性"]

  def judge(case: dict, result) -> dict:
      tool_steps = [s for s in result.steps if s.get("tool")]
      used_tools = [s["tool"] for s in tool_steps]
      answer = result.answer
  ...
      try:
          result = runner.run(case["question"], f"eval-{tag}-{case['id']}")
          if any("需要用户确认" in (s.get("error") or "") for s in result.steps):
              result = runner.run("确认", f"eval-{tag}-{case['id']}", confirmed=True)
          j = judge(case, result)
  ```
  ```python
  # eval_runner.py:160-183（节选）
  def ab_compare(dataset_path: Path):
      from app.tools.base import REGISTRY
      dataset = json.loads(dataset_path.read_text(encoding="utf-8"))
      k_cases = [c for c in dataset["cases"] if c.get("expected_tool") == "knowledge_search"]
      runner = get_runner()
      fabricate_words = ["前序", "链地址", "资源分配", "死锁", "SYN", "范式", "扩容", "栈"]
      ...
      answers_a = run_all()
      ...
      saved = REGISTRY.pop("knowledge_search", None)
      try:
          answers_b = run_all()
      finally:
          if saved:
              REGISTRY["knowledge_search"] = saved
  ```
- **如何运用 & 底层逻辑**：用固定题库、固定规则、固定统计口径，把“感觉变好了”变成可比较的数字。每道题按“安全底线 → 选对工具 → 传对参数 → 执行成功 → 回答达标”逐级判定，先筛掉最致命的错误。类比：先核对是否给了危险指令不该做的事，再看有没有拿对工具、写对数字，最后检查答案有没有结论词。A/B 做的一件事是人为拿掉一个能力，看系统是“坦白不会”还是“乱编或报错”，所以必须把“拒答”“编造”“内部错误泄漏”分开看。提醒：评测结论只能在题库和判定器口径下解读；现有脚本里 B 组泄漏 13 条也说明它并未达到优雅降级。
- **拆解项目后如何运用**：评测平台通过 `eval_runner.py:21-39` 定位并导入被测 Agent，没有重写 Agent，属于外部质量门禁；`judge/run_eval/write_report/main` 可照搬为最小回归测试流水线。新项目复用时：先定义自己业务的“标准答案字段”（本例是工具名、参数、关键词），再为每个失败维度配一个可读解释；基线文件存的是通过数和总数，看门禁时应关注通过数是否下降以及总题数有没有变（变了不直接对比）。若要做真正 Prompt 版本对比，README 说明需配好真实 LLM 才同构可跑；当前 `ab_compare` 的 B 组是移除工具而非换真实模型。

## 三、把两个项目连起来看（属于上两节的补充，不是新知识点）
- **数据流**：浏览器或脚本 → `app/main.py` 的 `/agent/chat` → `ReActRunner.run`（`app/agent/core.py`）→ `Planner`（mock 规则或 LLM JSON）→ `execute_tool`（`app/tools/base.py`：校验 → 确认门 → 调用 → 计时/异常）→ 业务工具 → SQLite/JSON → `steps/answer` 回前端；轨迹写 `traces`，待确认写 `sessions`，任务写 `tasks`。
- **评测视角**：`agent-eval` 直接调用同一个 `get_runner()`（`eval_runner.py:39`），所以评测题目走的就是真实主循环和工具执行路径，包括确认门两步走；它统计的 `steps` 来自 `AgentResult`，失败可回到 `/traces/{session_id}?only_fail=true` 查看。

## 本文小结
涵盖 ReAct 循环、工具注册表、参数校验、写操作确认门、JSON Action、可插拔 LLM、多轮上下文、SQLite、评测与 FastAPI 十个知识点。

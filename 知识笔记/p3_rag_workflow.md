# P3｜RAG 与 AI 工作流：给初学者的源码笔记

> 本页只讲磁盘上的真实实现，不把设想当功能。涉及的历史修复来自源码注释；评测成绩来自仓库里的报告，本次未重跑。下文节选都带路径与行号；为控制长度，必要时拆成两段或省略缩进层级外的循环头部。

### 知识点：RAG 是什么（检索增强生成）
- **概述**：像“开卷考试”：先翻自己的讲义找出相关段落，再作答。本项目的实现是“找段落 → 拼出带出处的回答”，没有接入大模型。
- **详细阐述**：仓库自称“课程资料知识库问答系统（RAG）”，流程是上传 Markdown → 切分 → 向量化 → 检索 → 带引用的回答或拒答；代码把 TF-IDF 用作“Embedding”。这里的“回答”其实是摘录文档，并没有调用生成模型。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L200–205
  ```python
  def answer(query: str, store: VectorStore, top_k: int = 3) -> dict:
      hits = store.search(query, top_k)
      if not hits or hits[0][1] < REFUSAL_THRESHOLD:
          return {"answer": "知识库中未找到相关内容，无法回答该问题。", "sources": [], "refused": True}
      best, score = hits[0]
      lines = [f"根据《{best.file}》·{best.section}：", best.text[:200] + ("…" if len(best.text) > 200 else "")]
  ```
- **如何运用 & 底层逻辑**：先检索、再给答案、同时给依据。类比：开卷答题写清“答案在第几页”。本实现搜不到可靠依据就拒答；只有找到才返回正文开头最多 200 字，不负责总结未被选中的内容。
- **拆解项目后如何运用**：`core.py` 的 `answer()` 串起“搜索 → 阈值判断 → 摘录与引用”；`app/main.py` L111–113 的 `/api/ask` 调用它。新项目可沿用“先找证据、带出处、允许说不知道”的骨架；若要真正的生成式 RAG，需要另接生成模型，不能把本项目写成已经接了大模型。

### 知识点：Markdown 切分（按标题切节 + 识别代码围栏 + 定长分块）
- **概述**：切分就是把长讲义剪成小卡片，每张卡片标好“从哪份文件、哪节来”。切片越小越好找，但不能剪断关键结构。
- **详细阐述**：`split_markdown()` 逐行读书；“#”到“##”开头行触发换节，标题也留在本节正文里。`in_fence` 记录是否在三个反引号围起来的代码块里，代码块里的 `#` 注释不换节。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L50–59
  ```python
  for line in text.splitlines():
      if line.lstrip().startswith("```"):
          in_fence = not in_fence
          buf.append(line + chr(10))
          continue
      if in_fence:
          buf.append(line + chr(10))
          continue
      m = re.match(r"^(#{1,2})[ \t]+(.+)", line)
  ```
  节结束后 `flush()` 把缓冲文本去掉首尾空白，按 `max_len` 一段段切开（默认 500 字符，评测还试了 300 和 800）；每个块带 `file`、`section`、`pos`（该块的顺序号），另存 `text`。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L43–48
  ```python
  def flush():
      text_body = "".join(buf).strip()
      if not text_body:
          return
      for i in range(0, len(text_body), max_len):
          chunks.append(Chunk(text_body[i:i + max_len], file, section, len(chunks)))
  ```
- **如何运用 & 底层逻辑**：类比：先按书的章节目录分，再把太长的小节按固定字数剪。注意源码实际是**互不重叠的固定长度切片**，不是前后重叠的滑动窗口；“滑窗”只是注释/简历里的说法。开头（还没遇到标题）归入“前言”；`file` 是调用方传入的；代码围栏只识别 ``` 行对自己的开关；`tests/test_robustness.py` L27–33 验证代码里的“#”不会被当章节名。
- **拆解项目后如何运用**：`scripts/build_index.py` L23–24、`eval/run_eval.py` L30–31 和 `app/main.py` L130 都先 `split_markdown()` 再入库。切块长度由 `Chunk` 带来的三段元数据服务于后面的引用。复用要点：把章节和块号随正文一起存；若需要重叠上下文，要自己改切片逻辑，不说已有重叠。

### 知识点：TF-IDF 向量化（固定 4096 维、crc32 定位、平滑 IDF）
- **概述**：把一段文字变成一张“词频成绩单”，长 4096 格。常见的词给低权重，能区分主题的稀有词给高权重，方便比较。
- **详细阐述**：中文按单个汉字、字母数字按连续串来切词并转小写，例如 `ε-δ` 这种符号会被正则忽略。`fit()` 对全库卡片统计：每个词通过 `zlib.crc32(utf-8字节) % 4096` 找到格子；同一块里重复词或哈希碰撞只让该格子的“文档频数”加一次。然后用平滑公式计算 IDF。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L70–75, L93–101
  ```python
  _TOKEN_RE = re.compile(r"[a-zA-Z0-9]+|[\u4e00-\u9fff]")
  # ...
  def fit(self, texts: list[str]):
      df = np.zeros(self.DIM, dtype=np.float32)
      for text in texts:
          slots = {zlib.crc32(t.encode("utf-8")) % self.DIM for t in tokens(text)}
          for s in slots:
              df[s] += 1.0
      n = max(len(texts), 1)
      self.idf = np.log((n + 1.0) / (df + 1.0)) + 1.0
  ```
  向量化时每出现一个词把对应格子 TF 加 1，再乘 IDF，最后除以向量长度做归一化。`fit()` 统计的是**块**数而非文档数。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L103–110
  ```python
  def embed(self, text: str) -> np.ndarray:
      v = np.zeros(self.DIM, dtype=np.float32)
      for t in tokens(text):
          v[zlib.crc32(t.encode("utf-8")) % self.DIM] += 1.0
      if self.idf is not None:
          v *= self.idf
      n = np.linalg.norm(v)
      return v / n if n else v
  ```
- **如何运用 & 底层逻辑**：类比：查食堂菜单时，每张讲义都爱写的“核心思想可以概括为”到处都有，不能代表主题；Dijkstra 这种只在一类题出现的词更值钱。源码注释说纯 TF 会被样板词淹没，平滑 IDF 能压低它们。**为什么不用 `hash()`**：源码注释说 Python 内置 `hash()` 会随进程改变，进程 A 保存的向量格位到进程 B 查询时对不上；`crc32` 是稳定校验和，同一字符串各进程都落到同一格。哈希法零密钥可离线，但会把不同的词撞到同格，也只是词面匹配。
- **拆解项目后如何运用**：`TfEmbedder.fit()` 与 `embed()` 分别在 `core.py` L93–110；`VectorStore.add()` L125–130 每次添卡片都重算全库 IDF 并重嵌入已有卡片；查询时 `search()` L136 用同一个 `embed()`。新项目要固定分词、维度、哈希和 IDF；若换成真实 Embedding API，要自己改实现，仓库明确说未内置切换。

### 知识点：向量索引持久化（三件套、原子替换、一致性校验）
- **概述**：把“所有卡片各自对应的向量”及配套信息写进磁盘，重启后能直接检索。三件套必须是一起生成、对得上号的一套。
- **详细阐述**：保存会写三个文件：`meta.json` 存每块的文本、文件、章节、块号；`matrix.npy` 存行数等于块数的向量矩阵；`idf.npy` 存生成矩阵时用的权重。每个文件先写 `.tmp` 再 `os.replace()` 原子替换，避免写一半；但三个文件分别替换，仍不能看作跨三文件的整体事务，所以加载要检查。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L146–161
  ```python
  meta = [{"text": c.text, "file": c.file, "section": c.section, "pos": c.pos} for c in self.chunks]
  tmp_meta = path / "meta.json.tmp"
  tmp_meta.write_text(json.dumps(meta, ensure_ascii=False), encoding="utf-8")
  os.replace(tmp_meta, path / "meta.json")
  tmp_matrix = path / "matrix.npy.tmp"
  with open(tmp_matrix, "wb") as f:
      np.save(f, self.matrix)
  os.replace(tmp_matrix, path / "matrix.npy")
  if self.embedder.idf is not None:
      tmp_idf = path / "idf.npy.tmp"
      with open(tmp_idf, "wb") as f:
          np.save(f, self.embedder.idf)
      os.replace(tmp_idf, path / "idf.npy")   # IDF 必须随索引持久化，否则查询进程向量失配
  ```
  `load()` 读回文本和矩阵，校验：矩阵是二维、行数等于块数、列数等于 `DIM`；缺 `idf.npy` 或长度不对直接 `ValueError`，提示删除索引后重建。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L175–183, L187–191
  ```python
  if self.matrix.ndim != 2 or self.matrix.shape[0] != len(self.chunks):
      raise ValueError(
          f"索引文件不一致：matrix {self.matrix.shape} vs chunks {len(self.chunks)}，"
          "请删除 data/index/ 后重新执行 scripts/build_index.py")
  if self.matrix.shape[1] != self.embedder.DIM:
      raise ValueError(
          f"matrix 维度 {self.matrix.shape[1]} != DIM {self.embedder.DIM}，"
          "请删除 data/index/ 后重新执行 scripts/build_index.py")
  if idf_file.exists():
      if self.embedder.idf.size != self.embedder.DIM:
          raise ValueError(
              f"idf 维度 {self.embedder.idf.size} != DIM {self.embedder.DIM}，"
              "请删除 data/index/ 后重新执行 scripts/build_index.py")
  ```
- **如何运用 & 底层逻辑**：类比：书签贴错页，查到的分数会挂到别人的卡片上。源码注释记录曾有“新 meta + 旧 matrix”错位；真正加载时校验是为了“宁可报错，不要张冠李戴”。三项检查不等于证明内容来自同一次构建；没有保存哈希指纹。
- **拆解项目后如何运用**：`scripts/build_index.py` L19–26 遍历资料调用 `store.save(INDEX)`；`app/main.py` L24–25 启动时 `store.load(INDEX)`；`tests/test_robustness.py` L36–63 验证保存加载后检索一致、截短矩阵会被拒载。新项目至少记住：查询用的权重也属于索引；模型或维度一改，旧索引需重建。

### 知识点：余弦相似度检索 Top-K 与拒答阈值（0.21 的来历）
- **概述**：把用户问题和每张卡片都变成向量，算它们的方向有多接近，取最像的前 K 张；如果连最像的都低于门槛，就说“没找到”。
- **详细阐述**：向量已经归一化，所以 `matrix @ q` 得到的点积就是余弦相似度；`argsort(-sims)` 从高分到低分排，`top_k` 至少取 1，避免 0 返回空或负数切片。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L132–139
  ```python
  def search(self, query: str, top_k: int = 3) -> list[tuple[Chunk, float]]:
      if not self.chunks:
          return []
      top_k = max(int(top_k), 1)   # 防御：0 返回空、负数触发 Python 负切片多返回 n-1 条
      q = self.embedder.embed(query)
      sims = self.matrix @ q
      idx = np.argsort(-sims)[:top_k]
      return [(self.chunks[i], float(sims[i])) for i in idx]
  ```
  门槛只看第一条最高分：`hits[0][1] < 0.21` 拒答。默认值可被环境变量 `RAG_REFUSAL_THRESHOLD` 覆盖。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L19–21
  ```python
  # 拒答阈值按评测集得分分布选定：可答题最低 0.215(E07)，超纲题最高 0.267(R03)、次高 0.206(R20)，
  # 0.21 = 可答 20/20 全保 + 拒答 19/20（仅 R03 与正主词面重合泄漏，属词面模型的已知边界）
  REFUSAL_THRESHOLD = float(os.environ.get("RAG_REFUSAL_THRESHOLD", "0.21"))
  ```
- **如何运用 & 底层逻辑**：类比：门卫按最高分放行：可答题最低 0.215 高于 0.21 所以能放行；超纲题 R20 的 0.206 被挡，但 R03 的 0.267 因问题与讲义字面重合而误放。0.21 是看评测得分分布（低风险漏放 vs 误拒）的调参选择，不是通用常数；提高会拦更多超纲也会误拒更多好题。这些是源码注释/报告给出的实测值，改语料可能变化。
- **拆解项目后如何运用**：`app/main.py` L31、L104 还限制 API 的 `top_k` 在 1–20。新项目先用带标注的正常问题和超纲问题看最高分分布，再选阈值；别把“拒答率高/低”当单一目标，要看漏放与误拒各多少。

### 知识点：引用来源（file / section / score）与评测命中 / 引用覆盖的区别
- **概述**：答题时别只说“我找到了”，要告诉用户是哪份讲义、哪一节、像到什么程度；这就是引用溯源。
- **详细阐述**：有依据时 `answer()` 摘录最高分块的前 200 字，并列出所有 Top-K 来源：`file` 文件名、`section` 章节名、`score` 四舍五入四位小数；拒答时 `sources=[]`。`pos` 存在块里，但这三元素列表里不含它。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L204–210
  ```python
  best, score = hits[0]
  lines = [f"根据《{best.file}》·{best.section}：", best.text[:200] + ("…" if len(best.text) > 200 else "")]
  if len(hits) > 1:
      lines.append(f"另可参考《{hits[1][0].file}》·{hits[1][0].section}。")
  return {"answer": "\n".join(lines), "refused": False,
          "sources": [{"file": c.file, "section": c.section,
                       "score": round(s, 4)} for c, s in hits]}
  ```
  评测把“检索命中”定义为标准文件出现在检索结果中，把“引用覆盖”定义为回答的 `sources` 里出现标准文件；匹配的是 `gold_file`，不是 `gold_section`。
  `C:\UGit\portfolio\course-kb-qa\eval\run_eval.py` L57–61
  ```python
  files = {h[0].file for h in hits}
  if item["gold_file"] in files:
      hit += 1
  if any(s["file"] == item["gold_file"] for s in res["sources"]):
      cite += 1
  ```
- **如何运用 & 底层逻辑**：类比：不仅抄答案，还拍下书页页码。有章节目录让读者能复核；文件级命中只证明“找对资料”，并不证明具体句子是正确答案。本系统引用的是排序靠前的检索结果，不是人类核验过的事实。
- **拆解项目后如何运用**：`core.py` L208–210 给引用字段；`main.py` L106–108 的 `/api/search` 也返回文件、章节、分数和前 120 字；报告里的 100% 引用覆盖是上述文件级判定。新项目可在元数据中保留更细位置，并把“找对文件”和“答案正确”分开评测。

### 知识点：评测矩阵（切分长度 × Top-K，命中 / 引用 / 拒答）
- **概述**：评测矩阵就是同一套“考卷”换几种切法、取前 3 或前 5 条来考，看怎么配置更稳。
- **详细阐述**：`eval/run_eval.py` 让 `max_len` 取 300/500/800，每组再取 `top_k` 为 3、5，共 6 次测试。`evalset.json` 40 条，`type=answerable` 的 E01–E20 带 `gold_file`、`gold_section`，`refusal` 的 R01–R20 应拒答。指标分别计算：`hit/n_ans`、`cite/n_ans`、`refused_ok/n_ref`。耗时包括 `store.search` 与 `answer` 两次检索。
  `C:\UGit\portfolio\course-kb-qa\eval\run_eval.py` L35–37, L43–48, L65–67
  ```python
  def run_group(store: VectorStore, evalset: list, top_k: int) -> dict:
      hit = cite = refused_ok = 0
      n_ans = n_ref = 0
      # ...
      hits = store.search(item["question"], top_k)
      res = answer(item["question"], store, top_k)
      if item["type"] == "refusal":
          n_ref += 1
          refused_ok += 1 if res["refused"] else 0
      # ...
      return {"检索命中率%": round(hit / n_ans * 100, 1), "引用覆盖率%": round(cite / n_ans * 100, 1),
              "拒答正确率%": round(refused_ok / n_ref * 100, 1),
              "平均耗时ms": round(t_total / (n_ans + n_ref) * 1000, 1),
  ```
  `reports/eval_report.md` L7–10 记录：300 长有 58 块，500/800 长均 40 块；六组命中与引用覆盖都 100%，拒答都 95%。报告 L21–26 说六组都只有 R03 漏拒，分数为 0.267（300 长）或 0.264（500/800）。
  `C:\UGit\portfolio\course-kb-qa\reports\eval_report.md` L7–10
  ```markdown
  | 切分长度 | Top-K | 块数 | 检索命中率% | 引用覆盖率% | 拒答正确率% | 平均耗时ms |
  |---|---|---|---|---|---|---|
  | 300 | 3 | 58 | 100.0 | 100.0 | 95.0 | 0.1 |
  | 300 | 5 | 58 | 100.0 | 100.0 | 95.0 | 0.0 |
  | 500 | 3 | 40 | 100.0 | 100.0 | 95.0 | 0.0 |
  | 500 | 5 | 40 | 100.0 | 100.0 | 95.0 | 0.0 |
  ```
- **如何运用 & 底层逻辑**：类比：同一份试卷做六次模拟考。注意报告结论第 1 条写“最优 300+Top-5”、第 3 条称 Top-5 的引用覆盖“更稳”；六个实测格子却都同为 100%，不能把措辞当成已观察到的提升。Top-K 只影响取多少条候选，拒答只凭最高分，所以增大 K 不会自动修好 R03。同义改写问题仍是本 TF-IDF 方案的已知局限（报告 L19）。
- **拆解项目后如何运用**：评测脚本 `eval/run_eval.py` L75–80 生成六行并由 L95 挑出总分最高、耗时较低的一组；脚本在 L109 写报告，结论部分有实算也有固定文案（如 L102–105），阅读时分别看。新项目固定同一份题集测试每组改动，报告实测数值与失败样例，不要只抄最优结论。

### 知识点：结构化抽取工作流（固定节点、字段类型校验、重试与转人工、指数退避）
- **概述**：像一条流水线：先把招聘描述洗干净，再让模型抽出固定字段，然后用规则验收；没通过就再试，仍失败就交给人工。
- **详细阐述**：`job_workflow/workflow.py` 的节点依次为 `input_clean`（合并空白）、`llm_extract`（调用 Provider 抽象）、`rule_validate`（校验）、未通过再走重试/最终转人工；成功产出 `done`。`get_llm()` 默认返回离线的规则抽取 `MockLLM`，只有 `LLM_PROVIDER=openai_compatible` 才用 OpenAI 兼容接口。真实调用指定 `response_format={"type":"json_object"}` 并把回复 `json.loads` 成字典。
  `C:\UGit\portfolio\ai-workflow-toolkit\job_workflow\workflow.py` L67–70, L83–91
  ```python
  def get_llm():
      if os.environ.get("LLM_PROVIDER", "mock") == "openai_compatible":
          return OpenAICompatLLM()
      return MockLLM()
  # ...
  REQUIRED = {"position": str, "skills": list, "degree": str, "min_years": int, "location": str}
  def node_rule_validate(extracted: dict) -> tuple[bool, list]:
      errors = []
      for k, typ in REQUIRED.items():
          v = extracted.get(k)
  ```
  实际校验会区分缺值、每个字段类型：`min_years` 必须整数且不能是布尔值；文本字段必须 `str`；`skills` 必须是全是字符串的列表，否则字符串改写也放行不了。
  `C:\UGit\portfolio\ai-workflow-toolkit\job_workflow\workflow.py` L94–113
  ```python
  def node_rule_validate(extracted: dict) -> tuple[bool, list]:
      errors = []
      for k, typ in REQUIRED.items():
          v = extracted.get(k)
          if v is None or v == "" or v == []:
              errors.append(f"缺少必填字段 {k}")
          elif typ is int:
              # isinstance(True, int) == True：布尔值会穿透 int 校验，必须显式排除
              if isinstance(v, bool) or not isinstance(v, int):
                  errors.append(f"{k} 需为整数")
          elif typ is str:
              if not isinstance(v, str):
                  errors.append(f"{k} 需为字符串")
          elif typ is list:
              if not isinstance(v, list) or not all(isinstance(x, str) for x in v):
                  errors.append(f"{k} 需为字符串数组")
      return (len(errors) == 0), errors
  ```
  外层最多尝试 `max_retry + 1` 次，默认 2 重试即 3 次；每次保存 `StepResult`（节点名、成功与否、耗时、错误、数据）。Provider 或抽取的异常被捕获；例如 `OpenAICompatLLM` 缺 KEY 会抛 `RuntimeError`，也进入重试。**指数退避**指每次失败后越等越久，这里捕获异常后 `time.sleep(0.5 * (2 ** attempt))`，即 0.5 秒、1 秒。
  `C:\UGit\portfolio\ai-workflow-toolkit\job_workflow\workflow.py` L131–137
  ```python
  llm = get_llm()
  extracted = node_llm_extract(llm, raw)
  steps.append(StepResult(f"llm_extract#{attempt + 1}", True,
                          int((time.perf_counter() - t0) * 1000), data=extracted))
  except Exception as exc:  # noqa: BLE001  真实 API 异常也要留存并参与重试
      steps.append(StepResult(f"llm_extract#{attempt + 1}", False,
                              int((time.perf_counter() - t0) * 1000), str(exc)))
  ```
  `C:\UGit\portfolio\ai-workflow-toolkit\job_workflow\workflow.py` L138–152
  ```python
  status = "manual_confirm" if attempt == max_retry else "retrying"
  if attempt < max_retry:
      time.sleep(0.5 * (2 ** attempt))
  errors = [f"llm_extract 异常: {exc}"]
  extracted = {}
  continue
  ok, errors = node_rule_validate(extracted)
  steps.append(StepResult(f"rule_validate#{attempt + 1}", ok, error=";".join(errors)))
  if ok:
      status = "done"
      break
  status = "manual_confirm" if attempt == max_retry else "retrying"
  ```
  （为满足节选不超过 20 行，上面两段摘录同一循环 L128 起的不同代码体，保留了原有缩进：每段外层还有 `for`/`try` 缩进；`t0` 计时在 L129。）
- **如何运用 & 底层逻辑**：类比：收表时先按格式验表，涂改错交就退回；呼叫环节正好打不通，等半秒再试、再等一秒；三次仍不行就盖“请人工复核章”。注意规则：校验失败是立刻进入下一次，**不 sleep**，也没有把错误文本拼回提示词；退避只发生在异常分支。`manual_confirm` 是返回的状态值，代码里没人自动接手；它表示“该转人工”，不等于发通知或已办妥。数据集 `regress.py` 确认 20 份中 `jd_05`、`jd_15` 转人工，空输入也会走重试后转人工。
- **拆解项目后如何运用**：可在仓库根目录 `ai-workflow-toolkit` 用 `python job_workflow/workflow.py "岗位：Python后端。地点：成都。3 年经验，本科。熟悉 Python/MySQL。"` 跑样例（见 `README.md` L21–30；本次未执行）。`regress.py` L30–36 检查正常样本 `status=done` 且字段齐全，冒烟脚本没有把类型全部再验一遍，类型逻辑见 `node_rule_validate()`。新项目复用这套“校验器 + 有上限重试 + 可观察步骤”的结构；面对 429 等瞬时错误可保留退避，非瞬时错误要有转人工兜底。邮件示例（`email_classifier/classify.py` L22–41、L44–56）也是确定性规则分类→抽取→判重；同类邮件按“类别+截止时间”判重，`due=None` 不参与，防止把无日期待办误删。它是另一条示例流程，不是调用真实大模型。

### 知识点：Dify DSL 对应关系（Python 编排的图形化骨架）
- **概述**：DSL 像“流程图说明书”，把开始、洗文本、找模型、验字段、分支、人工、结束这些方框及箭头写下来。
- **详细阐述**：`ai-workflow-toolkit/job_workflow/dify/job_workflow_dsl.yml` 是手写骨架，顶部注释说明节点 ID/边与 Python 对应、版本不同需导入后微调。YAML 用 `app.mode: workflow` 声明工作流；开始节点的输入变量是 `jd_text`；`input_clean` 是 Python 代码节点；`llm_extract` 是 LLM 节点；`rule_validate` 是代码节点；随后 `if-else` 分流。
  `C:\UGit\portfolio\ai-workflow-toolkit\job_workflow\dify\job_workflow_dsl.yml` L1–5, L9–21
  ```yaml
  app:
    mode: workflow
    name: 求职材料处理
  workflow:
    nodes:
      - id: start
        type: start
        data: { variables: [ { variable: jd_text, type: paragraph, required: true } ] }
      - id: input_clean
        type: code
        data: { code_language: python, code: "def main(jd_text: str) -> dict:\n    import re\n    return {'clean': re.sub(r'\s+', ' ', jd_text).strip()}" }
      - id: llm_extract
        type: llm
        data:
          model: { provider: openai, name: gpt-4o-mini, completion_params: { response_format: json_object } }
          prompt_template:
            - role: user
              text: "从岗位描述抽取 JSON：{position,skills[],degree,min_years,location}，只输出 JSON。\n{{#input_clean.clean#}}"
  ```
  规则节点中 `ok=true` 走 `summarize` 结束，`false` 走 `retry_extract`，再进 `manual_confirm` 人工节点；`retry_extract` 带有 `retry_config.max_retries: 2` 配置。
  `C:\UGit\portfolio\ai-workflow-toolkit\job_workflow\dify\job_workflow_dsl.yml` L40–46, L47–54
  ```yaml
    - id: manual_confirm
      type: human
      data: { title: '抽取失败转人工', desc: '{{#rule_validate.errors#}}' }
    - id: summarize
      type: end
      data: { outputs: [ { variable: extracted, value_selector: [llm_extract, text] } ] }
  edges:
    - { source: start, target: input_clean }
    - { source: input_clean, target: llm_extract }
    - { source: llm_extract, target: rule_validate }
    - { source: rule_validate, target: condition_branch }
    - { source: condition_branch, target: summarize, branch: true }
    - { source: condition_branch, target: retry_extract, branch: false }
    - { source: retry_extract, target: manual_confirm }
  ```
- **如何运用 & 底层逻辑**：类比：一份流程图草稿，方框是节点，线是下一步。**是骨架，不是逐行为一的等价实现**：Python 同一个循环最多重试，异常与校验失败都计入；DSL 的 `retry_extract` 只是配置项，图上网线上失败后前往人工，未画出失败后成功回流校验的路，也没有 Python 的 `steps` 耗时日志。DSL 校验片段对字符串和列表元素类型检查更少，结束节点值选择器也与 Python 汇总字段/格式不同；不能把封面式主链对应当作 DSL 已经过导入验收。`ai-workflow-toolkit/README.md` L53 明确说 Dify DSL 导入验收仍是未来计划，当前口径是显式 Python 编排。
- **拆解项目后如何运用**：先读 `job_workflow/workflow.py` L4–10 与 `dify/job_workflow_dsl.yml` L47–54 对照主链；复用思路是先固定节点输入/输出与分支条件，再做平台映射。若真要在 Dify 用：把 DSL 导入后按当前平台字段微调，单独验证重试（含异常）、严格类型校验、人工节点和导出变量，再上线。

---
**一句话总览**：讲了 RAG 骨架、Markdown 切分、TF-IDF、索引持久化、余弦检索与拒答、引用、评测矩阵、结构化工作流（校验/重试/人工/退避）和 Dify DSL 对照。

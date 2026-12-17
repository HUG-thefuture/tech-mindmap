# 小白技术思维导图 · 知识点拆解

> 读法：每个知识点都按固定的四步讲——
> **① 一句话看懂**（先记这个） → **② 详细阐述**（是什么/为什么） → **③ 底层逻辑 & 怎么用**（原理 + 生活类比） → **④ 项目里怎么用的**（真实代码 + 复用方法）

## 全图目录（树状结构）

- **后端开发 · Python/FastAPI**（12 个知识点）
  - 1. FastAPI 应用与路由注册
  - 2. 依赖注入（Depends）到底解决了什么
  - 3. Pydantic 请求/响应模型与参数校验（model_validator）
  - 4. SQLAlchemy 2.0 模型定义与关联
  - 5. 数据库会话管理（get_db）
  - 6. 口令哈希（PBKDF2 + 随机盐 + 恒定时间比较）
  - 7. JWT 签发与校验（PyJWT）
  - 8. 角色权限控制（require_roles 依赖工厂，401/403 区别）
  - 9. 预约状态机（PENDING→APPROVED→RETURNED 等流转规则）
  - 10. 时段冲突校验（重叠判断的 SQL 条件）
  - 11. 分页查询与 SQL 聚合统计（含连续打卡天数算法）
  - 12. pytest + requests 接口测试（conftest 启动真实子进程、数据隔离）与 Docker Compose 切数据库
- **AI 应用 · Agent 智能体**（10 个知识点）
  - 1. ReAct 式 Agent 循环（Plan → Tool → Observe → Answer）与最大轮数停止
  - 2. 工具注册表（ToolSpec / REGISTRY + @tool 装饰器）
  - 3. 工具参数校验（_coerce 宽松类型收敛、validate_args）
  - 4. 写操作确认门（confirm_required，首轮回显、确认轮原样重放）
  - 5. LLM JSON Action 协议与健壮解析（剥代码围栏、白名单校验）
  - 6. 可插拔 LLM 后端（Protocol 接口、工厂、mock 与 OpenAI 兼容）
  - 7. 多轮会话上下文（滑动窗口 HISTORY_TURNS=6、槽位 last_course_id 指代消解、SQLite 持久化）
  - 8. SQLite 持久化与线程安全（Threading Lock、双检单例）
  - 9. FastAPI 接口层（/agent/chat、/agent/tools、/traces、/tasks）
  - 10. 自动化评测（Golden Dataset、五维度判定、失败分类、回归基线、A/B 对比）
- **AI 应用 · 知识库与工作流**（9 个知识点）
  - 1. RAG 是什么（检索增强生成）
  - 2. Markdown 切分（按标题切节 + 识别代码围栏 + 定长分块）
  - 3. TF-IDF 向量化（固定 4096 维、crc32 定位、平滑 IDF）
  - 4. 向量索引持久化（三件套、原子替换、一致性校验）
  - 5. 余弦相似度检索 Top-K 与拒答阈值（0.21 的来历）
  - 6. 引用来源（file / section / score）与评测命中 / 引用覆盖的区别
  - 7. 评测矩阵（切分长度 × Top-K，命中 / 引用 / 拒答）
  - 8. 结构化抽取工作流（固定节点、字段类型校验、重试与转人工、指数退避）
  - 9. Dify DSL 对应关系（Python 编排的图形化骨架）
- **前端 / Java / 测试**（13 个知识点）
  - 1. Vue 3 + Vite 工程结构与 pnpm Monorepo
  - 2. Pinia 状态管理（setup store、响应式计算与权限菜单）
  - 3. Axios 封装、统一错误归一化与 401 退出
  - 4. Vue Router 路由守卫与动态菜单
  - 5. ECharts 数据看板：异步取数后挂图
  - 6. Spring Boot 分层架构：Controller → Service → Mapper → 表
  - 7. JWT 签发、OncePerRequestFilter 与 ThreadLocal 请求上下文
  - 8. RoleInterceptor + @RequireRole 注解角色校验
  - 9. 统一响应 Result、BusinessException 与全局异常处理
  - 10. MyBatis 映射、实体与条件更新（订单防脏改）
  - 11. Base62 短码算法、冲突重试与“读时 + 定时”过期清理
  - 12. pytest + requests 接口自动化：真后端子进程、数据隔离、自写 HTML 报告
  - 13. Selenium Page Object Model（POM）冒烟测试与失败截图
- **大型项目工程化**（12 个知识点）
  - 1. Koa 洋葱模型中间件执行顺序
  - 2. Sequelize 模型关联与事务
  - 3. JWT 鉴权 + RBAC 权限校验
  - 4. 统一响应格式与全局错误处理
  - 5. 增量数据库迁移脚本的组织
  - 6. Docker Compose + Nginx 同域部署
  - 7. Vue2 + Element UI 后台的权限菜单与路由守卫
  - 8. FastAPI 分层架构（core / models / api / services 分离）
  - 9. SQLAlchemy 2.0 会话与事务边界
  - 10. 定时任务与数据采集管道（采集 → 清洗 → 入库 → 告警）
  - 11. 日志与请求上下文（request_id 全链路追踪）
  - 12. 配置管理（多环境、敏感信息加密）

---

## 使用说明：小白怎么用这张图

1. **先看目录树**，找到你现在最需要补的那类技术；
2. **每个知识点先读「① 一句话看懂」**，能用自己的话复述就算懂了；
3. **再读「② 详细阐述」**，对照代码节选看它真实长什么样；
4. **读「③ 底层逻辑 & 怎么用」**，记住那个生活类比，以后遇到同类问题能想起来；
5. **最后看「④ 项目里怎么用的」**，把知识点钉到真实文件路径上，以后做新项目照着这个结构复用。

> 所有代码节选均来自磁盘上真实源码，并标注了 `文件路径:行号`，可打开核对。

---

# 1. 后端开发 · Python/FastAPI

> Python 后端的第一套完整骨架：接口、数据库、登录鉴权、测试

## 1. FastAPI 应用与路由注册

**① 一句话看懂**

FastAPI 就是一个“接电话总机”——用户发来一个网址请求，它负责找到对应的人（函数）来处理，再把结果回给用户。路由注册就是“告诉总机哪个网址归谁管”。

**② 详细阐述**

FastAPI 是一个用 Python 写网站后台（提供接口 API）的框架。一个网站后台要回答很多网址，比如 `/api/register`（注册）、`/api/devices`（设备列表）。如果每个网址都手写判断，会乱成一团。于是框架提供“路由器（APIRouter）”这个分流工具。

  本项目采用“工厂函数 `create_app()` 集中组装”的写法：先 `FastAPI(...)` 造出一个空应用，把全局异常处理挂上去，再用 `app.include_router(...)` 把用户、设备、预约三个模块分装进去，最后返回这个应用。这样每个模块只管自己的网址，主文件只管拼装，清清楚楚。

  `main.py` 末尾的 `app = create_app()` 会真正造出这个应用对象，外部（uvicorn 服务器）就靠它运行。

  代码节选（`lab_reserve/app/main.py:36-45`）：
  

```python
  def create_app() -> FastAPI:
      app = FastAPI(
          title="实验室设备预约系统后端",
          version="1.0.0",
          description=(
              "用户 / 设备 / 预约 / 审核 / 归还管理；JWT 鉴权与角色控制；"
              "时段冲突校验（409）；状态流转 PENDING→APPROVED/REJECTED/CANCELED，APPROVED→RETURNED。"
          ),
          lifespan=lifespan,
      )
  
```

  挂载路由的代码（`lab_reserve/app/main.py:73-76`）：
  

```python
      # ---- 按模块挂载路由：用户 / 设备 / 预约（简历承诺：按模块划分接口）----
      app.include_router(users.router)
      app.include_router(devices.router)
      app.include_router(reservations.router)
  
```

  路由器内部用前缀 + 子路径拼出完整网址（`lab_reserve/app/routers/devices.py:13`、`:29`）：
  

```python
  router = APIRouter(prefix="/api/devices", tags=["设备"])

  @router.get("", response_model=DevicePage, summary="设备列表（分页 + 按名称搜索）")
  
```

  由于前缀是 `/api/devices`，子路径是空字符串 `""`，合起来就是 `GET /api/devices`。

**③ 底层逻辑 & 怎么用**

现实中你访问一个网址，后台要做的第一步就是“路由匹配”——拿请求的路径和方法（GET/POST）去和注册好的路由表比对，命中就调用对应函数。FastAPI 在你写 `@router.get(...)` 装饰器时，就把这条规则登记进表里了。

  “启动 lifespan”（`main.py:29-33`）则是在应用真正启动时跑一次 `Base.metadata.create_all(bind=engine)` 自动建表——相当于总机开工前先把台账本准备好。

  **生活类比**：把 FastAPI 应用想成一家医院。`create_app()` 是“建医院并挂牌”，`include_router` 是“挂科室牌子”：内科、外科、儿科各管各的病人。病人（请求）来了先到导诊台（路由匹配），导诊台看你要挂哪个科，就把你领到对应医生（处理函数）面前。

**④ 项目里怎么用的**

在本项目里，`lab_reserve/app/main.py:74-76` 挂载了 users/devices/reservations 三个模块，`study_checkin/app/main.py:62-64` 挂载了 users/checkins/stats 三个模块，两边结构完全一样。它解决的问题是：**接口多了不混乱，按业务模块分文件管理**。以后做新项目，你可以照抄这个套路：每个业务一个 `routers/xxx.py`，里面建自己的 `APIRouter(prefix=...)`，最后在 `main.py` 里统一 `include_router`，还能顺手享受自动生成的 `/docs` 接口文档。

---

## 2. 依赖注入（Depends）到底解决了什么

**① 一句话看懂**

依赖注入就是“你别自己找东西，框架会主动把你需要的东西送到你手边”。在函数参数里写 `Depends(...)`，FastAPI 就会先跑一遍那个依赖函数，把它的返回值当参数传给你。

**② 详细阐述**

写接口时经常有“重复准备工作”：每个接口都要先拿到数据库会话、先验证登录用户。如果每个函数都自己写一遍，重复又易错。依赖注入（Dependency Injection）把这些公共逻辑抽成一个个函数，谁需要就在参数里声明 `Depends(函数名)`，框架自动帮你调用并注入结果。

  本项目最典型的例子是接口函数签名（`lab_reserve/app/routers/reservations.py:32-37`）：
  

```python
  @router.post("", response_model=ReservationOut, status_code=status.HTTP_201_CREATED, summary="创建预约")
  def create_reservation(
      payload: ReservationCreate,
      user: User = Depends(get_current_user),
      db: Session = Depends(get_db),
  ) -> Reservation:
  
```

  这里 `create_reservation` 自己完全不操心“用户是谁、数据库会话从哪来”，它只要声明依赖 `get_current_user` 和 `get_db`，框架就会保证：`user` 参数里是已登录的用户对象，`db` 参数里是一个可用的数据库会话。

  更有意思的是依赖可以“套娃”。`get_current_user` 自己也依赖别人（`lab_reserve/app/deps.py:24-27`）：
  

```python
  def get_current_user(
      credentials: HTTPAuthorizationCredentials | None = Depends(_bearer),
      db: Session = Depends(get_db),
  ) -> User:
  
```

  它依赖 `_bearer`（从请求头里抠出 token）和 `get_db`（拿数据库会话）。于是形成一条链：`create_reservation` → `get_current_user` → `_bearer` / `get_db`。框架会按依赖顺序依次解析。

**③ 底层逻辑 & 怎么用**

底层逻辑是**控制反转**：本来是“函数主动去 new 一个对象”，现在变成“框架根据声明，替函数准备好再递进去”。FastAPI 在收到请求时，会先分析路由函数的所有参数，凡是带了 `Depends` 的，就递归地先把这些依赖算出来，缓存起来（默认同一个请求内同一依赖只算一次），再调用你的函数。

  **生活类比**：这就像点外卖。你（接口函数）只管“吃”，不用亲自去菜市场买菜、洗菜、切菜。`Depends(get_db)` 就好比“外卖平台自动配好餐具”，`Depends(get_current_user)` 就好比“骑手先核对了你的身份才把餐给你”。你只声明“我需要餐具和身份核验”，平台安排一切。

**④ 项目里怎么用的**

在本项目里，依赖注入贯穿全部接口：所有需要登录的接口都写 `Depends(get_current_user)`（如 `checkins.py:20`、`users.py:48`），所有碰数据库的接口都写 `Depends(get_db)`；角色控制则用 `Depends(require_roles(...))`（`devices.py:19`）。它解决的是**鉴权、数据库连接、重复逻辑的统一复用**。以后做新项目，凡是“每个接口都要先做的动作”（登录校验、租户识别、限流、日志上下文），都该抽成一个依赖函数，用 `Depends` 注入，而不是复制粘贴。

---

## 3. Pydantic 请求/响应模型与参数校验（model_validator）

**① 一句话看懂**

Pydantic 就是门口的“安检机”——请求数据进来先过一遍安检：类型对不对、长度够不够、数字大不大。不合格的直接拦下来返回 422，合格了才放行给业务代码。

**② 详细阐述**

FastAPI 用 Pydantic（v2）来定义“数据长什么样”。你写一个继承 `BaseModel` 的类，用 `Field` 声明约束，框架就会自动校验传进来的 JSON，还能限制返回给用户的字段格式。

  单个字段的约束用 `Field`（`lab_reserve/app/schemas.py:16-24`）：
  

```python
  class RegisterRequest(BaseModel):
      """注册请求。"""
      username: str = Field(
          min_length=3, max_length=32, pattern=r"^[\w\u4e00-\u9fa5]+$", description="用户名，3-32 位字母/数字/下划线/中文"
      )
      password: str = Field(min_length=6, max_length=64, description="密码至少 6 位")
      role: Literal["student", "teacher", "admin"] = Field(description="角色只允许 student/teacher/admin")
  
```

  `min_length=3` 表示用户名至少 3 位，`pattern` 是正则限制只能字母数字下划线中文，`Literal[...]` 表示角色只能是这三个值之一。

  当校验需要“跨多个字段”时，就要用 `model_validator`。本项目的经典例子是“预约结束时间必须晚于开始时间”（`lab_reserve/app/schemas.py:94-99`）：
  

```python
      @model_validator(mode="after")
      def check_order(self) -> "ReservationCreate":
          # 简历承诺：校验"结束 > 开始"
          if self.end_time <= self.start_time:
              raise ValueError("end_time 必须晚于 start_time")
          return self
  
```

  另外还有一个单字段校验器 `field_validator`，用来把带时区的时间统一去掉时区信息（`schemas.py:85-92`），避免数据库的 naive/aware 时间混用。

  响应模型方面，`model_config = ConfigDict(from_attributes=True)`（`schemas.py:32-33`）允许 Pydantic 直接从 SQLAlchemy 的 ORM 对象“按属性”转成 JSON，比如 `UserOut`。

**③ 底层逻辑 & 怎么用**

底层逻辑是**声明式校验**：你把规则写在模型定义上，框架在反序列化请求体时自动执行。校验失败时 FastAPI 抛 `RequestValidationError`，状态码 422；本项目在 `main.py:55-65` 还重写了异常处理器，把错误信息整理成 `{"detail": [{"loc":..., "msg":...}]}` 的可读格式。

  测试里也验证了这条链路（`tests/test_reservations.py:121-126`）：传 `start_time` 和 `end_time` 都是 9 点，期望 422；传 `capacity: 0`（`test_reservations.py:72-75`）也期望 422，因为设备模型写的是 `capacity: int = Field(gt=0)`（`schemas.py:53`，`gt=0` 即大于 0）。

  **生活类比**：Pydantic 像自动售货机的验钞口。你塞进来的“钱”（请求数据）必须是真钞、面额对、没破损，机器才吐货；一张假币或皱巴巴的残钞，机器立刻吐出来并亮红灯（422），后面的出货流程根本不会启动。

**④ 项目里怎么用的**

在本项目里，请求模型集中在 `lab_reserve/app/schemas.py` 和 `study_checkin/app/schemas.py`，被各路由的 `payload: XxxRequest` 参数引用（如 `users.py:20`、`checkins.py:20`）；响应模型通过 `response_model=...` 声明（如 `reservations.py:32`）。它解决的是**参数合法性统一把关、对外返回字段可控**。以后做新项目，凡是外部输入都要先定义 Pydantic 模型，简单约束用 `Field`，多字段联动用 `@model_validator(mode="after")`，配合 `response_model` 防止把数据库里的敏感字段（如 `password_hash`）泄露出去。

---

## 4. SQLAlchemy 2.0 模型定义与关联

**① 一句话看懂**

SQLAlchemy 的模型（ORM）就是一张数据库表的“Python 化身”——你操作一个 Python 对象，它就帮你翻译成一条条 SQL 去增删改查表里的行，不用手写 SQL。

**② 详细阐述**

SQLAlchemy 是 Python 里最常用的 ORM（对象关系映射）库。2.0 版本推荐用 `Mapped[...]` 类型注解 + `mapped_column(...)` 的写法。定义一个类继承 `Base`，`__tablename__` 指定表名，每个类属性对应一个字段。

  本项目的用户模型（`lab_reserve/app/models.py:30-39`）：
  

```python
  class User(Base):
      __tablename__ = "users"

      id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
      username: Mapped[str] = mapped_column(String(50), unique=True, index=True, nullable=False)
      # 只存 PBKDF2 哈希（见 security.py），绝不存明文
      password_hash: Mapped[str] = mapped_column(String(256), nullable=False)
      role: Mapped[str] = mapped_column(String(16), nullable=False, default="student")
      created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.now, nullable=False)
  
```

  `primary_key=True` 是主键，`unique=True` 是唯一约束，`nullable=False` 是不能为空，`default=datetime.now` 是新建时自动填当前时间。

  表与表之间的关联靠**外键** `ForeignKey("users.id")` 建立，再配 `relationship` 方便对象间跳转（`lab_reserve/app/models.py:54-67`）：
  

```python
  class Reservation(Base):
      __tablename__ = "reservations"

      id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
      user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), nullable=False, index=True)
      device_id: Mapped[int] = mapped_column(ForeignKey("devices.id"), nullable=False, index=True)
      start_time: Mapped[datetime] = mapped_column(DateTime, nullable=False)
      end_time: Mapped[datetime] = mapped_column(DateTime, nullable=False)
      status: Mapped[str] = mapped_column(String(16), nullable=False, default=ReservationStatus.PENDING)
      created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.now, nullable=False)

      device: Mapped["Device"] = relationship(lazy="joined")
      user: Mapped["User"] = relationship(lazy="joined")
  
```

  这里 `user_id`、`device_id` 是外键（真正存在数据库里的列），`relationship` 是 ORM 层面的“快捷引用”——有了它，`reservation.device` 就能直接拿到关联的设备对象。`lazy="joined"` 表示查询时主动用 JOIN 把关联对象一起查出来，避免“查一条主记录又发一条 SQL 去查关联”的 N+1 问题。

  打卡项目里还有**唯一约束**的写法（`study_checkin/app/models.py:28-33`）：
  

```python
  class Checkin(Base):
      __tablename__ = "checkins"
      # 简历承诺：唯一约束保证"每天一次打卡"，重复打卡由应用层转 409 "今日已打卡"
      __table_args__ = (
          UniqueConstraint("user_id", "checkin_date", name="uq_user_checkin_date"),
      )
  
```

  这保证同一个用户的同一天只能有一条打卡记录。

**③ 底层逻辑 & 怎么用**

底层逻辑是**对象-关系映射**：类对应表，对象对应行，属性对应列。你 `db.add(reservation)` 再 `db.commit()`，SQLAlchemy 就帮你拼出 `INSERT INTO reservations (...) VALUES (...)`。
  **生活类比**：把数据库表想成一个 Excel 表格，ORM 模型就是“表格的模板表头”。有了模板，你不用自己拿笔在格子里写（手写 SQL），只要在模板上填对象属性（像填电子表单），系统自动帮你落到表格对应单元格里。外键就像表格里写的“员工编号”，凭它能查到另一张“员工信息表”里的姓名。

**④ 项目里怎么用的**

在本项目里，三个模型定义在 `lab_reserve/app/models.py`，两个模型在 `study_checkin/app/models.py`；`main.py` 里的 `Base.metadata.create_all(bind=engine)` 会根据这些模型自动建表。外键 + `relationship(lazy="joined")` 让预约列表接口能一次性带出设备详情（`reservations.py:90-94`）。它解决的是**用面向对象方式操作数据库、表关系清晰表达**。以后做新项目，每张表写一个模型类，多对一用外键 + relationship，需要“每天只能一条”这类业务唯一性就用 `__table_args__` 加 `UniqueConstraint`。

---

## 5. 数据库会话管理（get_db）

**① 一句话看懂**

数据库会话（Session）就是你和数据库之间的一次“对话窗口”。`get_db` 保证每个请求都拿到一个全新的窗口，请求结束自动关掉，不会一个窗口被好几个人抢着用。

**② 详细阐述**

在 Web 服务里，同时会有很多人发请求。如果所有人共用一个数据库连接/会话，就会互相干扰、事务串味。正确做法是“一个请求一个会话，用完就关”。

  本项目先用 `create_engine` 造引擎（连接的源头），再用 `sessionmaker` 造会话工厂（`lab_reserve/app/database.py:19-26`）：
  

```python
  engine = create_engine(
      DATABASE_URL,
      connect_args=connect_args,
      pool_pre_ping=True,  # MySQL 场景防止连接因闲置超时被服务端断开后复用报错
      future=True,
  )

  SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False, expire_on_commit=False)
  
```

  `pool_pre_ping=True` 意思是连接从池子里拿出来前先 ping 一下，防止 MySQL 因为闲置把连接偷偷断了，你拿到手才发现是坏的。

  然后是关键的请求级依赖 `get_db`（`lab_reserve/app/database.py:33-39`）：
  

```python
  def get_db() -> Generator[Session, None, None]:
      """FastAPI 依赖：每个请求一个独立会话，请求结束自动关闭。"""
      db = SessionLocal()
      try:
          yield db
      finally:
          db.close()
  
```

  这是一个生成器函数：`yield db` 之前的部分在请求开始时执行（造会话），`yield` 把会话交给路由函数用，`yield` 之后（在 `finally` 里）在请求结束时执行（关会话）。放在 `finally` 里保证哪怕业务出错，会话也一定被关闭，不泄漏。

  它被所有碰数据库的接口用 `Depends(get_db)` 注入（知识点 2 已展示），比如 `devices.py:20`、`reservations.py:88`。

**③ 底层逻辑 & 怎么用**

底层逻辑是**生成器依赖的生命周期**：FastAPI 看到依赖是个生成器，会在调用路由前推进到 `yield` 拿到值，等响应发完（哪怕抛异常）再继续推进生成器，执行 `finally` 的清理。这就实现了“请求开始开会话、请求结束关会话”的自动化。
  **生活类比**：`get_db` 像图书馆的“借书台”。每个人（请求）进来都领一个专属的阅览座位（会话），看完书走人时座位自动被收回、桌面被清空（`db.close()`），下一个人进来拿到的是干净的座位。绝不会出现两个人共用一座、桌上堆着上一个人的草稿。

**④ 项目里怎么用的**

在本项目里，`lab_reserve/app/database.py` 和 `study_checkin/app/database.py` 各自有一份几乎一样的 `get_db`，因为两个应用连的是不同数据库（各连各的 `.db` 文件）。它解决的是**会话隔离与资源回收**。以后做新项目，把这套 `create_engine + sessionmaker + 生成器 get_db` 直接复制即可；SQLite 场景记得像 `database.py:17` 那样加 `check_same_thread=False`（因为 FastAPI 会在线程池里跑同步路由）。

---

## 6. 口令哈希（PBKDF2 + 随机盐 + 恒定时间比较）

**① 一句话看懂**

数据库里绝不能直接存用户密码明文。口令哈希就是把密码“搅”成一串看不懂的乱码存起来，登录时用同样方法再搅一遍比对，对上就说明密码正确。

**② 详细阐述**

直接存明文密码，一旦数据库泄露，所有人的密码就裸奔了。所以要用“单向哈希”：能把密码变成乱码，但没法从乱码倒推回密码。

  本项目的实现在 `lab_reserve/app/security.py`。先看两个关键常量（`:23-24`）：
  

```python
  _ITERATIONS = 100_000
  _SALT_BYTES = 16
  
```

  生成哈希（`security.py:27-31`）：
  

```python
  def hash_password(password: str) -> str:
      """生成 PBKDF2 哈希，格式：pbkdf2_sha256$iterations$salt_hex$hash_hex。"""
      salt = secrets.token_hex(_SALT_BYTES)
      digest = hashlib.pbkdf2_hmac("sha256", password.encode("utf-8"), bytes.fromhex(salt), _ITERATIONS)
      return f"pbkdf2_sha256${_ITERATIONS}${salt}${digest.hex()}"
  
```

  三个要素：① **随机盐 salt**：`secrets.token_hex(16)` 生成 16 字节随机数，每个人都不一样，掺进密码里再哈希，这样两个相同密码的人存出来的乱码也不同，防“彩虹表”批量破解。② **10 万次迭代**：故意算很多遍，让暴力破解变得极慢。③ 存成 `算法$迭代次数$盐$哈希` 一段字符串，校验时信息齐全。

  校验（`security.py:34-43`）：
  

```python
  def verify_password(password: str, stored: str) -> bool:
      """校验口令：按存储串中的盐与迭代次数重算,恒定时间比较防时序攻击。"""
      try:
          _scheme, iterations, salt, expected_hex = stored.split("$")
          digest = hashlib.pbkdf2_hmac(
              "sha256", password.encode("utf-8"), bytes.fromhex(salt), int(iterations)
          )
          return hmac.compare_digest(digest.hex(), expected_hex)
      except (ValueError, TypeError):
          return False
  
```

  注意它从存储串里**取出原来的盐和迭代次数**重新计算（因为盐是随机的，必须用它当初的盐），然后用 `hmac.compare_digest` 做“恒定时间比较”——而不是普通的 `==`。

  调用点在注册接口 `users.py:24`（`password_hash=hash_password(payload.password)`）和登录接口 `users.py:41`（`verify_password(payload.password, user.password_hash)`）。

**③ 底层逻辑 & 怎么用**

为什么用 `hmac.compare_digest` 而不是 `==`？因为普通字符串比较一旦发现第一个字符不同就立即返回，耗时会随“猜对多少字符”而变化。攻击者可以靠测量响应时间一点点猜出正确哈希（时序攻击）。`compare_digest` 无论对错都花同样时间，堵住这个漏洞。

  **生活类比**：这像保险箱的密码锁。随机盐相当于每个保险箱出厂时内置一块独一无二的“扰频芯片”，即使两个人设了同样的密码，锁芯里的构造也完全不同（所以破解一个不能破解一片）；10 万次迭代相当于每次开锁都要故意空转很久，让试图逐个试密码的贼慢到放弃；恒定时间比较则像“无论你按对按错，锁都‘咔哒’响一声再弹开”，不给小偷任何“刚才猜对几位”的线索。

**④ 项目里怎么用的**

在本项目里，`lab_reserve/app/security.py` 和 `study_checkin/app/security.py` 是同一套实现（都在 `hash_password` / `verify_password`）。它解决的是**密码存储和校验的安全问题**。以后做新项目，口令哈希务必用 PBKDF2/bcrypt/argon2 这类“慢哈希”，每个密码配独立随机盐，比较用恒定时间函数。代码注释（`security.py:8`）也点明：生产环境建议换成 BCrypt 或 argon2，而且只需替换这两个函数，其余代码不用动——这就是把安全逻辑集中在一个模块的好处。

---

## 7. JWT 签发与校验（PyJWT）

**① 一句话看懂**

JWT（JSON Web Token）就是一张“加密的通行证”。登录成功后服务器发给你一张，以后你每次办事出示它，服务器不用重新查密码就知道你是谁。

**② 详细阐述**

传统的“会话”要服务器记住每个登录用户，占内存还难扩展。JWT 换了个思路：把用户身份信息直接写进一张“带签名的令牌”里发给客户端，服务器自己不存；下次客户端把令牌带回来，服务器验一下签名就能相信里面的内容。

  本项目签发令牌的代码（`lab_reserve/app/security.py:46-55`）：
  

```python
  def create_access_token(user_id: int, role: str) -> str:
      """签发 JWT：payload 含 sub（用户 id）与 role，12 小时后过期。"""
      now = datetime.now(timezone.utc)
      payload = {
          "sub": str(user_id),  # JWT 标准声明：主题，这里存用户 id（字符串）
          "role": role,         # 自定义声明：角色，供前端/网关做粗粒度判断
          "iat": int(now.timestamp()),
          "exp": now + timedelta(hours=ACCESS_TOKEN_EXPIRE_HOURS),
      }
      return jwt.encode(payload, SECRET_KEY, algorithm=JWT_ALGORITHM)
  
```

  payload 里放了：`sub`（用户 id，标准字段）、`role`（角色）、`iat`（签发时间）、`exp`（过期时间，来自配置里的 12 小时）。用密钥 `SECRET_KEY` 和算法 `HS256`（配置见 `config.py:18-20`）签名，防止被篡改。

  校验解码（`security.py:58-71`）：
  

```python
  def decode_token(token: str) -> dict[str, Any]:
      from fastapi import HTTPException  # 局部导入避免循环依赖
      try:
          payload: dict[str, Any] = jwt.decode(token, SECRET_KEY, algorithms=[JWT_ALGORITHM])
      except jwt.ExpiredSignatureError:
          raise HTTPException(status_code=401, detail="登录已过期，请重新登录")
      except jwt.PyJWTError:
          raise HTTPException(status_code=401, detail="无效的登录凭证")
      sub = payload.get("sub")
      if sub is None or not str(sub).isdigit():
          raise HTTPException(status_code=401, detail="无效的登录凭证")
      return payload
  
```

  `jwt.decode` 会用同一个密钥验签，并自动检查 `exp` 是否过期。过期抛 `ExpiredSignatureError`，签名不对或格式坏抛 `PyJWTError`，都转成 401。最后还检查 `sub` 存在且是数字。

  签发时机在登录接口 `users.py:43-44`：登录校验通过后 `create_access_token(user.id, user.role)` 生成，塞进 `TokenResponse` 返回。使用时机在 `deps.py:31`：`decode_token(credentials.credentials)` 把请求头里的令牌解出来。

**③ 底层逻辑 & 怎么用**

底层逻辑是**对称密钥签名**：服务器用 `SECRET_KEY` 签名，也用它验签。令牌内容本身只是 Base64 编码（不是加密，别人能看见），但签名保证“内容没被改过——改一个字节签名就对不上”。所以密钥必须保密（生产要从环境变量注入，见 `config.py:17-18`）。
  **生活类比**：JWT 像游乐园的“手环”。入园时（登录）工作人员核对你的票，给你戴上盖了钢印的手环（签名令牌）。里面写着你的身份和“当天有效”（exp）。之后你玩每个项目只需亮手环，工作人员看钢印是真的、没过期就放行，不用每次都重新验票。钢印（签名）是防伪关键——你自己照做一个假手环，钢印对不上就会被识破。

**④ 项目里怎么用的**

在本项目里，两个应用各有自己的 `security.py`（`study_checkin/app/security.py:40-65` 与 lab_reserve 版本一致）和 `config.py`（各自的密钥不同）。它解决的是**无状态鉴权、登录态跨请求传递**。以后做新项目：payload 只放必要声明（别放密码等敏感信息），务必设置 `exp` 过期时间，密钥走环境变量，校验失败统一抛 401。角色信息也放进去，方便权限判断（衔接知识点 8）。

---

## 8. 角色权限控制（require_roles 依赖工厂，401/403 区别）

**① 一句话看懂**

光登录还不够，还得看“你是谁”——学生不能建设备、不能审核。角色权限控制就是按身份发通行证：身份不够就拒绝。这里要先分清 401 和 403。

**② 详细阐述**

先分清两个状态码（这是面试官爱问的点）：
  - **401 Unauthorized**：“你还没证明自己是谁”——没带令牌、令牌无效/过期、用户不存在。是“身份认证”没过。
  - **403 Forbidden**：“我知道你是谁，但你的级别不够”——已经登录成功，但角色不允许做这件事。是“权限授权”没过。

  本项目怎么实现。第一层：`get_current_user` 负责身份认证，失败给 401（`lab_reserve/app/deps.py:29-35`）：
  

```python
      if credentials is None or credentials.scheme.lower() != "bearer":
          raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="未登录，请先携带 Bearer Token")
      payload = decode_token(credentials.credentials)  # 内部校验失败 -> 401
      user = db.get(User, int(payload["sub"]))
      if user is None:
          raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="用户不存在或已被删除")
      return user
  
```

  第二层：`require_roles` 是一个**依赖工厂**——它本身不校验，而是“生产出一个校验函数”（`lab_reserve/app/deps.py:38-47`）：
  

```python
  def require_roles(*allowed_roles: str) -> Callable[..., User]:
      """角色控制依赖工厂：require_roles("teacher", "admin") 生成校验依赖。"""

      def checker(user: User = Depends(get_current_user)) -> User:
          if user.role not in allowed_roles:
              # 简历承诺/测试场景：student 调用审核接口 -> 403 "无权执行该操作"
              raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="无权执行该操作")
          return user

      return checker
  
```

  传入 `("teacher", "admin")` 就生成一个“只放行教师和管理员”的依赖。用的时候写 `Depends(require_roles("teacher", "admin"))`（如 `devices.py:19`、`reservations.py:104`）。注意 `checker` 内部又依赖 `get_current_user`——先认证（401 关卡）再授权（403 关卡），顺序天然正确。

  还有更细的“业务级权限”：归还接口里判断“是不是本人或是管理角色”（`reservations.py:126-129`）：
  

```python
      is_owner = reservation.user_id == user.id
      is_staff = user.role in ("teacher", "admin")
      if not (is_owner or is_staff):
          raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="无权执行该操作")
  
```

  测试印证：学生建设备 403（`test_reservations.py:60-64`）、学生审核 403（`:229-236`）、他人归还 403（`:264-269`）、没 token 401（`:67-69`）。

**③ 底层逻辑 & 怎么用**

底层逻辑是**闭包 + 依赖工厂**：`require_roles` 接收参数（允许的角色列表），返回一个记住了这些参数的内部函数 `checker`，把它交给 `Depends` 使用。这样不同接口调用工厂时传入不同角色，就能复用同一套校验逻辑。
  **生活类比**：把系统想成一栋大楼。`get_current_user`（401）是门口保安：没工牌的人根本进不了大楼。`require_roles`（403）是各楼层的刷卡门：你能进大楼，但刷不开“教师办公室”那道门，因为你的工牌级别不够。后者（403）能进楼是前提，所以一定先过保安再刷卡门。

**④ 项目里怎么用的**

在本项目里，`deps.py` 的 `require_roles` 被 `devices.py:19`、`reservations.py:104` 等用于“建设备/审核只允许教师管理员”；本人操作用内联判断（`reservations.py:126-129, 146-148`）。它解决的是**按角色精细化控制接口访问**。以后做新项目，把“认证”和“授权”分层：认证抽成 `get_current_user` 统一发 401，授权用工厂函数按需生成发 403，判断顺序别颠倒（没登录的人不该得到 403 而应是 401）。

---

## 9. 预约状态机（PENDING→APPROVED→RETURNED 等流转规则）

**① 一句话看懂**

状态机就是给一张预约单规定好“人生轨迹”：刚建好是待审核，审核后变通过或被驳回，通过后才能归还……不能随便跳步，也不能倒退。

**② 详细阐述**

预约有一串状态，但不是随便乱改的——这就是“状态机”：规定每个状态下允许做什么、能流转到哪些状态。

  项目先定义了状态常量（`lab_reserve/app/models.py:17-27`）：
  

```python
  class ReservationStatus:
      """预约状态常量（与 schema.sql 中 ENUM 保持一致）。"""
      PENDING = "PENDING"      # 待审核
      APPROVED = "APPROVED"    # 已通过（占用设备）
      REJECTED = "REJECTED"    # 已驳回
      CANCELED = "CANCELED"    # 已取消
      RETURNED = "RETURNED"    # 已归还

      # 参与时段冲突判定的"有效"状态：只有待审核和已通过的预约才占用设备
      BLOCKING = (PENDING, APPROVED)
  
```

  完整流转规则：新建 → PENDING；PENDING → APPROVED / REJECTED（教师审核）；PENDING → CANCELED（本人取消）；APPROVED → RETURNED（归还）。

  审核接口只允许从 PENDING 出发（`lab_reserve/app/routers/reservations.py:107-115`）：
  

```python
      """审核流（简历承诺）：只允许 PENDING -> APPROVED / PENDING -> REJECTED。"""
      reservation = _get_reservation_or_404(db, reservation_id)
      if reservation.status != ReservationStatus.PENDING:
          # 状态流转约束：非 PENDING 一律拒绝（非法状态流转 -> 400）
          raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="当前状态不允许审核")
      reservation.status = payload.status
      db.commit()
      # 提交后按主键带关联重查一次，保证响应模型能完整序列化（与 create 保持同一模式）
      return _get_reservation_or_404(db, reservation_id)
  
```

  归还接口只允许 APPROVED → RETURNED（`reservations.py:130-135`）：
  

```python
      if reservation.status != ReservationStatus.APPROVED:
          # 只有"已通过"的预约才能归还，其余状态一律 400（简历承诺文案）
          raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="当前状态不允许归还")
      reservation.status = ReservationStatus.RETURNED
      db.commit()
      return _get_reservation_or_404(db, reservation_id)
  
```

  取消接口只允许 PENDING → CANCELED（`reservations.py:149-153`）。注意校验顺序很讲究：取消接口先查“是不是本人”（403 优先），再查状态（400）——测试 `test_cancel_by_other_403`（`test_reservations.py:288-295`）专门验证越权判断在前。

  非法流转返回 400（不是 403/404）：比如已通过的预约再审核，测试期望 400 + "当前状态不允许审核"（`test_reservations.py:217-226`）；已通过直接归还/取消都 400（`:256-261`、`:298-303`）。

**③ 底层逻辑 & 怎么用**

底层逻辑是**用前置条件守卫状态转换**：每次改状态前先 `if 当前状态 != 允许的起点: 报错`。这样非法路径被挡在门外，数据永远处于合法状态之一。
  **生活类比**：状态机像自动售货机的流程：商品状态从“在货架上(相当于 PENDING)”→ 你付钱后“已售出(APPROVED)”→ 你取货后“已完成(RETURNED)”。你不能在没付钱时就打开取货口（PENDING 不能直接归还），也不能对已经取完货的商品再付一次款（APPROVED 不能再审核）。每一步都卡住，机器才不会乱套。

**④ 项目里怎么用的**

在本项目里，状态常量集中在 `models.py:17-27`，流转逻辑散落在 `reservations.py` 的 review/return/cancel 三个接口里，测试 `test_reservations.py:198-303` 覆盖了全部合法和非法流转。它解决的是**业务规则显式化、杜绝非法跳步**。以后做新项目（订单、审批、工单都适用），把状态定义成常量类，在每个“改变状态”的接口开头用 `if 当前状态 != 期望状态: 报错`，并写测试覆盖每种非法流转；注意权限判断和状态判断的先后顺序。

---

## 10. 时段冲突校验（重叠判断的 SQL 条件）

**① 一句话看懂**

这是预约系统的核心：同一台设备在同一个时间段只能被一个人约。系统要能发现“你约的时间段和别人已有的撞车了”，撞车就返回 409 拒绝。

**② 详细阐述**

判断两个时间段是否重叠，有个经典公式。项目把预约看成“左闭右开区间” `[start, end)`，两个区间相交的充要条件是：对方的开始早于我的结束 **并且** 对方的结束晚于我的开始。

  核心查询在 `lab_reserve/app/routers/reservations.py:57-68`：
  

```python
      conflict = (
          db.query(Reservation)
          .filter(
              Reservation.device_id == payload.device_id,
              Reservation.status.in_(ReservationStatus.BLOCKING),
              Reservation.start_time < payload.end_time,
              Reservation.end_time > payload.start_time,
          )
          .first()
      )
      if conflict is not None:
          raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail="该时段已被预约")
  
```

  四个过滤条件缺一不可：①同一台设备；②状态是“有效”的（BLOCKING = PENDING/APPROVED，见 `models.py:27`——驳回/取消/归还的不算，不占时段）；③已有预约的开始 < 新预约的结束；④已有预约的结束 > 新预约的开始。查到任何一条就说明冲突，409。

  代码注释（`reservations.py:52-55`）解释得很清楚：这个条件一条 SQL 同时覆盖完全重叠、部分交叠、大区间包住小区间三种形态；而且相邻时段（前一单 end == 后一单 start）因为用的是严格 `<` 和 `>`，等号不成立，会被自然放行，不需要额外写边界判断。

  测试验证了完整的“冲突矩阵”（`tests/test_reservations.py:129-163`）：完全重叠 409、部分交叠头部/尾部 409、大区间包住 409、相邻时段（08-09、09-10、10-11）都 201 成功。还有“无效状态不占时段”：驳回后(`test_reservations.py:166-173`)、取消后(`:176-183`)、归还后(`:186-195`)同一时段都能重新约成功。

**③ 底层逻辑 & 怎么用**

底层逻辑是**区间相交的数学判定**。反过来想“两个区间不重叠”只有两种情况：新区间完全在旧区间左边（new.end ≤ old.start），或完全在右边（new.start ≥ old.end）。对它取反，就得到“重叠”= new.end > old.start 且 new.start < old.end，正是代码那两行（只是把 old/new 的主语换了一下）。

  **生活类比**：把设备想成一把椅子，每个预约是“占用时段牌”。判断新来的预约撞不撞车，就像看两块贴在时间轴上的胶带有没有重叠：只要“旧胶带的起点在新胶带结束之前”且“旧胶带的终点在新胶带开始之后”，两块胶带就一定叠上了。而如果一块的结尾正好接上另一块的开头（10:00 接 10:00），像两节无缝衔接的火车车厢，不算重叠，可以放行。

**④ 项目里怎么用的**

在本项目里，冲突校验逻辑在 `reservations.py:49-68`，配套数据库索引 `idx_res_device_time (device_id, start_time, end_time)`（`lab_reserve/schema.sql:48`）专门加速这类查询。它解决的是**同一资源时段互斥**。以后做任何“资源预约/会议室预订”系统，都可以套用 `existing.start < new.end AND existing.end > new.start` 这个公式，用左闭右开区间避免相邻边界误判，并记得只和“有效状态”的记录比较（无效的不占位）。

---

## 11. 分页查询与 SQL 聚合统计（含连续打卡天数算法）

**① 一句话看懂**

数据多了不能一次全给用户，要“分页”一页页给；排行榜这种要“数人头”的统计，交给数据库用聚合函数算更快。这里还有个有趣的“连续打卡天数”算法。

**② 详细阐述**

**（1）分页查询。** 几乎所有列表接口都带 `page`（第几页）和 `page_size`（每页几条）参数，用 `offset/limit` 实现（`lab_reserve/app/routers/devices.py:29-42`）：
  

```python
  @router.get("", response_model=DevicePage, summary="设备列表（分页 + 按名称搜索）")
  def list_devices(
      page: int = Query(1, ge=1, description="页码，从 1 开始"),
      page_size: int = Query(10, ge=1, le=100, description="每页条数，1-100"),
      name: str | None = Query(None, max_length=100, description="按名称模糊搜索"),
      db: Session = Depends(get_db),
  ) -> DevicePage:
      q = db.query(Device)
      if name:
          q = q.filter(Device.name.ilike(f"%{name}%"))
      total = q.count()
      items = q.order_by(Device.id).offset((page - 1) * page_size).limit(page_size).all()
      return DevicePage(total=total, page=page, page_size=page_size, items=items)
  
```

  `offset((page-1)*page_size)` 是跳过前面几页，`limit(page_size)` 是取这一页的条数。`total` 是总数，让前端知道有几页。`Query(ge=1, le=100)` 是 Pydantic 约束页码≥1、每页 1-100 条。`ilike` 是大小写不敏感的模糊搜索。

  **（2）SQL 聚合统计（排行榜）。** 排行榜要算“每人打卡总天数”，用 `GROUP BY + COUNT` 在数据库里算（`study_checkin/app/routers/stats.py:75-87`）：
  

```python
      totals = (
          db.query(Checkin.user_id.label("user_id"), func.count().label("total_days"))
          .group_by(Checkin.user_id)          # GROUP BY：按用户聚合
          .subquery()
      )

      q = (
          db.query(User.id, User.username, totals.c.total_days)
          .join(totals, totals.c.user_id == User.id)
          .order_by(totals.c.total_days.desc(), User.id.asc())  # ORDER BY：天数降序，同数按注册先后
      )
      total = q.count()
      rows = q.offset((page - 1) * page_size).limit(page_size).all()
  
```

  因为唯一约束保证一天最多一条，`COUNT(*)` 就是打卡天数。先按 `user_id` 分组数出每人天数做成子查询，再和用户表 JOIN，按天数降序排（同天数按注册先后 `User.id.asc()` 稳定排序），最后同样分页。名次 `rank` 在 Python 里用 `(page-1)*page_size + idx + 1` 算出（`stats.py:90`），保证跨页名次连续。

  **（3）连续打卡天数算法（streak）。** 这是纯 Python 算法（`study_checkin/app/routers/stats.py:39-59`）：
  

```python
      dates: list[date] = [
          row[0]
          for row in db.query(Checkin.checkin_date)
          .filter(Checkin.user_id == user.id)
          .order_by(Checkin.checkin_date.desc())
          .all()
      ]
      latest = dates[0] if dates else None

      streak = 0
      if latest is not None:
          today = date.today()
          if latest == today or latest == today - timedelta(days=1):
              # 按日期降序遍历，比较相邻日期差：相差 1 天视为连续，断档即止
              streak = 1
              for prev, cur in zip(dates, dates[1:]):
                  if (prev - cur).days == 1:
                      streak += 1
                  else:
                      break
      return StreakResponse(user_id=user.id, username=user.username, streak=streak, latest_date=latest)
  
```

  思路：①取出该用户所有打卡日期，按日期**降序**排；②最新一天必须是今天或昨天才可能算连续（宽容策略：昨天打了今天还没打，连续仍保留；若最新是更早的日子，直接返回 0）；③从最新一天开始，用 `zip(dates, dates[1:])` 两两比较相邻日期，差 1 天就 `streak+1`，一旦断档就 `break`。测试覆盖了各种情形：从未打卡 0（`test_checkin.py:56-61`）、连续 5 天（`:77-83`）、中间断档只算 1（`:86-91`）、最新太旧返回 0（`:94-99`）。

**③ 底层逻辑 & 怎么用**

底层逻辑：分页用 SQL 的 `OFFSET/LIMIT`（跳过 N 条取 M 条）；聚合用 `GROUP BY` 把相同 user_id 的行归成一组，`COUNT()` 数每组行数；连续天数则是在有序日期序列上找“相邻差为 1 的最长前缀”。
  **生活类比**：分页像看书——你不会一次撕下整本书，而是一页页翻（`offset` 是翻过多少页，`limit` 是这一页看多少行）。排行榜像统计班级出勤——把学生按名字分组（`GROUP BY`），数每个人来了几次（`COUNT`），按次数从多到少排队。连续打卡像数“连续签到链”——从今天往回一天天数，只要昨天也在就接上，哪天断了链条就到头了。

**④ 项目里怎么用的**

在本项目里，分页出现在 `devices.py:29-42`、`reservations.py:83-97`（我的预约降序）、`checkins.py:49-59`；聚合统计在 `stats.py:62-93`；连续天数在 `stats.py:23-59`。它解决的是**大数据量分批返回 + 排行/统计需求**。以后做新项目：列表接口一律带上 `page/page_size` + `total`；需要排名的统计尽量在数据库用 `GROUP BY/COUNT` 算好再分页；连续签到这类算法先把日期排序再相邻比较，注意“今天/昨天”的宽容边界。

---

## 12. pytest + requests 接口测试（conftest 启动真实子进程、数据隔离）与 Docker Compose 切数据库

**① 一句话看懂**

这个项目不搞“内存模拟”测试，而是真的把服务器跑起来、用 requests 发真 HTTP 请求去打；每个测试用独立的临时数据库，互不污染。部署时还能用 Docker 一键把 SQLite 换成 MySQL。

**② 详细阐述**

**（1）真·接口测试。** 测试夹具在 `tests/conftest.py`。每个测试用例（用 `lab` 或 `study` 夹具）都会启动一个真实的 uvicorn 子进程（`tests/conftest.py:62-83`）：
  

```python
  class Service:
      def __init__(self, app_module: str, preferred_port: int, tmp_dir: Path):
          port = _pick_port(preferred_port)
          self.base = f"http://127.0.0.1:{port}"
          self.db_path = tmp_dir / f"{app_module.replace('.', '_')}.db"

          env = os.environ.copy()
          env["DATABASE_URL"] = f"sqlite:///{self.db_path.as_posix()}"  # 每用例全新库
          env["PYTHONIOENCODING"] = "utf-8"
          parts = [str(PROJECT_DIR)]
          if VENDOR_DIR.is_dir():
              parts.append(str(VENDOR_DIR))
          env["PYTHONPATH"] = os.pathsep.join(parts)

          self._proc = subprocess.Popen(
              [sys.executable, "-m", "uvicorn", f"{app_module}.app.main:app",
               "--host", "127.0.0.1", "--port", str(port), "--log-level", "warning"],
              cwd=str(PROJECT_DIR), env=env,
              stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
          )
  
```

  `subprocess.Popen` 真的起了个 `python -m uvicorn ...` 进程；`_wait_health`（`conftest.py:48-59`）轮询 `/health` 直到 200，确认服务和建表都就绪。

  **（2）数据隔离。** 关键在 `env["DATABASE_URL"] = sqlite:///{self.db_path}`（`conftest.py:71`）——每个用例把环境变量指向一个 pytest 提供的 `tmp_path` 临时目录下的**全新 .db 文件**。夹具用 `yield`（`conftest.py:157-170`）：
  

```python
  @pytest.fixture()
  def lab(tmp_path: Path):
      """项目一：实验室设备预约系统后端（每用例全新 SQLite + 真实 uvicorn 子进程）。"""
      svc = Service("lab_reserve", 8010, tmp_path)
      yield svc
      svc.stop()
  
```

  测试跑完 `svc.stop()` 关掉子进程（`conftest.py:98-105` 先 terminate 再必要时 kill）。由于每个用例新建独立 db 文件、随 tmp_path 销毁，天然实现“每用例数据重置”，用例之间零干扰。端口策略（`conftest.py:36-45`）：优先用 8010/8011，被占用就退回随机空闲端口，避免和手工启动的服务冲突。

  测试通过 `Service` 封装的 HTTP 方法发请求，比如 `post`/`get`（`conftest.py:108-118`），业务快捷方法 `make_user`（注册+登录拿 token，`:135-138`）。用例本身就像 `test_reservations.py:52-57` 那样 `lab.post(...)` 然后断言状态码和返回内容。遇到“需要历史日期打卡”（接口只允许打当天），`seed_checkins`（`conftest.py:141-153`）直接连 SQLite 文件插入历史数据。

  **（3）Docker Compose 切数据库。** 应用默认 SQLite，靠环境变量 `DATABASE_URL` 一键切 MySQL（配置见 `lab_reserve/app/config.py:12-15`、`database.py:17` 的 SQLite 特判）。`docker-compose.yml:11-28` 起一个 MySQL 8 容器，并把两份建表 SQL 挂进初始化目录：
  

```yaml
  services:
    mysql:
      image: mysql:8.0
      container_name: resume-python-mysql
      restart: unless-stopped
      environment:
        MYSQL_ROOT_PASSWORD: root
        TZ: Asia/Shanghai
      ports:
        - "3306:3306"
      command:
        - --character-set-server=utf8mb4
        - --collation-server=utf8mb4_unicode_ci
      volumes:
        - mysql_data:/var/lib/mysql
        # docker-entrypoint-initdb.d 下的 SQL 仅在数据卷为空（首次启动）时自动执行
        - ./lab_reserve/schema.sql:/docker-entrypoint-initdb.d/01_lab_reserve.sql:ro
        - ./study_checkin/schema.sql:/docker-entrypoint-initdb.d/02_study_checkin.sql:ro
  
```

  `docker-entrypoint-initdb.d` 是 MySQL 官方镜像的约定：数据卷为空（首次启动）时会自动执行里面所有 `.sql`，于是两个库的表就建好了。`healthcheck`（`docker-compose.yml:29-33`）用 `mysqladmin ping` 探活。切库只需 `export DATABASE_URL="mysql+pymysql://root:root@127.0.0.1:3306/lab_reserve?charset=utf8mb4"`（README `:72`），驱动 `pymysql` 和 `cryptography` 都在 `requirements.txt:8-9`。

**③ 底层逻辑 & 怎么用**

底层逻辑：真接口测试比直接调函数更能发现“请求解析、路由、状态码、序列化”整条链路的问题；临时库 + 子进程 = 强隔离。Docker 的 `initdb.d` 机制实现“容器首次启动自动建库建表”，而应用侧 `DATABASE_URL` 环境变量实现了“同一套代码切不同数据库”（SQLAlchemy 负责方言差异）。
  **生活类比**：真接口测试像“让真实顾客来店里吃饭”，而不是让厨师自己在后厨尝一口——从点菜到上菜的完整流程都验证一遍。临时数据库像“每桌换一套全新干净的餐具”，上一桌的残渣绝不会混进下一桌。Docker Compose 像“一键开一家统一装修的连锁店”：MySQL 容器是标准化的厨房，两份 schema.sql 是统一的建店图纸，第一次开店自动按图纸摆好设备。

**④ 项目里怎么用的**

在本项目里，`tests/conftest.py` 是测试基础设施，`tests/test_reservations.py`、`tests/test_checkin.py` 是业务用例（另有 test_auth/test_openapi 等，共 56 例，见 README `:98`）；`docker-compose.yml` + 两份 `schema.sql` 负责 MySQL 部署。它解决的是**真实链路验证、测试互不污染、环境一键切换**。以后做新项目：接口测试尽量打真实服务（或至少用 TestClient 走完整路由），每个用例用临时库隔离；把数据库配置抽成环境变量，用 Docker 初始化脚本建库，做到“开发 SQLite、生产 MySQL”无缝切换。

---

> 本笔记共写了 12 个知识点：FastAPI 应用与路由、依赖注入、Pydantic 校验、SQLAlchemy 模型、get_db 会话、口令哈希、JWT、角色权限（401/403）、预约状态机、时段冲突校验、分页与聚合统计（连续天数）、pytest 真接口测试与 Docker 切库。

---

# 2. AI 应用 · Agent 智能体

> 让大模型从「只会聊天」变成「能动手办事」

## 1. ReAct 式 Agent 循环（Plan → Tool → Observe → Answer）与最大轮数停止

**① 一句话看懂**

普通聊天模型只负责“说”；Agent 多了一个循环：想下一步做什么 → 调工具 → 看结果 → 再决定，直到能给答案或达到轮数上限。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

想搭一个“能查、能算、能写”的助手时，不要把每一步硬编码成一条大 if，而是把“决定下一步”和“执行工具”拆开，循环调用。关键三件事：每步有结构化结果、失败也返回结果、循环有硬上限。类比：做事像“查资料 → 看笔记 → 再查 → 写结论”，老师规定最多翻 5 次书，翻完还没结论就坦白说问题太大。

**④ 项目里怎么用的**

主循环在 `app/agent/core.py:43-128`，抽象接口 `AgentRunner.run` 在 `core.py:36-40`，`get_runner` 在 `core.py:139-146`；API 只依赖这个接口（`app/main.py:27,72`），所以能换编排框架而不动接口层。新项目可抄这个“循环只依赖 planner + execute_tool 两个接缝”的骨架，把工具调用上限写进配置。注意本仓的 `MockPlanner.plan` 只接收 `state` 一个参数，而 `core.py` 里以关键字传给 `self.planner.plan(...)`；实际启用 mock 时以真实运行结果为准，笔记只拆源码。

---

## 2. 工具注册表（ToolSpec / REGISTRY + @tool 装饰器）

**① 一句话看懂**

工具就是“普通函数 + 一张说明书”。注册表把所有工具集中登记，其他地方不用记硬编码清单，就能查到有哪些工具、要什么参数、能不能执行写操作。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

先集中登记、再按名查表。类比：公司前台的总分机表——新员工入职登记一次，所有部门都能按编号找到他。一个工具同时服务提示词、文档和执行，说明这是单一事实来源。

**④ 项目里怎么用的**

本项目注册表在 `app/tools/base.py`，各业务工具用 `@tool` 声明（如 `assignment.py:55-61` 的 `create_task`、`knowledge.py:70-77` 的 `add_knowledge` 都标了 `confirm=True`）。新项目照抄这张表，再写一个和 `list_tools` 类似的导出函数，就能同步前端工具列表和模型提示词。

---

## 3. 工具参数校验（_coerce 宽松类型收敛、validate_args）

**① 一句话看懂**

参数校验是一道门：先检查必填和类型，再把模型常见的“数字写成字符串”等小毛病顺手修正；不合格就返回一句人话错误，交给 Agent 向用户澄清。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

模型输出不稳定，校验时先尽量宽容地格式化正确（宽松），再按声明拒绝不合法输入（严格）。类比：快递员把门牌号“101”写成“一零一”也还能送，但如果根本查不到这条街就直接打电话问清楚。错误信息返回给模型当观察，它才知道该补什么。

**④ 项目里怎么用的**

校验基础设施在 `app/tools/base.py`；业务层还会二次校验，例如 `create_task` 对空标题抛 `ValueError`（`app/tools/assignment.py:63-68`），`add_knowledge` 检查长度与重复（`app/tools/knowledge.py:80-89`），这些也会被 `execute_tool` 捕获成 `ok=False`。新项目可直接复用这张“必填/类型/默认值/错误文本”的迷你 schema；需要更复杂约束时再加业务校验。

---

## 4. 写操作确认门（confirm_required，首轮回显、确认轮原样重放）

**① 一句话看懂**

模型只能“提议”写入数据库；真正执行前，系统先拦住并把将要写入的内容给用户看。用户确认后，系统按首轮留存的内容原样执行，不接受模型第二轮重新编的参数。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

核心是两道锁：第一，写库工具默认不执行，要过一个“已确认”条件；第二，“已确认”不是一把万能钥匙，它只能打开服务端自己记下的那一张待办单。类比：办事窗口先打印一张单子给顾客核对，顾客说“就按这张办”后，窗口拿出预存底单办理，不会让顾客临场改单子。比直接问“确定吗”更可靠的地方是重放参数取服务端留存，不取模型当轮输出。

**④ 项目里怎么用的**

本项目里 `create_task`（`app/tools/assignment.py:55-61`）和 `add_knowledge`（`app/tools/knowledge.py:70-77`）是已接入确认门的写操作。答题演示台依据步骤里的 `needs_confirm` 字段渲染确认/取消按钮（`app/agent/core.py:106-107`）。新项目若有删除、发邮件、下单等副作用工具，给它的声明加 `confirm=True`，再复用“Pending 槽位 + 首轮参数重放”这套流程即可；跨轮待确认状态依赖 SQLite 槽位。

---

## 5. LLM JSON Action 协议与健壮解析（剥代码围栏、白名单校验）

**① 一句话看懂**

让大模型每轮只交一张“格式固定的便条”：要么说“调用某工具和参数”，要么说“给最终回答”。程序再把便条解析成 JSON，解析失败就重试一次，仍不行就礼貌拒答。

**② 详细阐述**

- `prompts.py` 的 v2 系统提示词把工具目录填进去，并要求每轮只输出一个 JSON 对象：`{"action":"tool","tool":"...","args":{...},"thought":"..."}` 或 `{"action":"answer","answer":"...","thought":"..."}`；还要求观察够了就回答、查不到就诚实说明。v1 只有角色设定，保留作对照。
  - `LLMPlanner.plan` 组装消息顺序为：系统提示词 → 槽位说明 → 历史消息 → 当前问题 → 已有的工具观察（作为 `user` 消息附上 JSON）。它最多尝试两次：解析失败时把模型原始输出和一句纠错提示追加到消息里再问一次。
  - `_parse` 做三件事：去掉 Markdown 代码围栏；截取首个 `{` 到最后一个 `}`；`json.loads` 后检查必须是字典，`action` 只能是 `tool` 或 `answer`，且 `tool` 的值必须在 `REGISTRY` 白名单里，防止模型幻觉出不存在的工具。合法就补默认的 `args/thought/answer`。注意 `discard_pending` 由规则型 MockPlanner 产生，LLM 解析白名单并不放行它。
  - 源码：`C:\UGit\portfolio\campus-study-agent\app\prompts.py:28-49`；`C:\UGit\portfolio\campus-study-agent\app\agent\planners.py:261-318`；解析用例在 `C:\UGit\portfolio\campus-study-agent\tests\test_llm.py:31-42`。
  

```python
  # app/agent/planners.py:296-318（节选）
  def _parse(self, raw: str) -> dict | None:
      text = (raw or "").strip()
      if text.startswith("
```

"):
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

**③ 底层逻辑 & 怎么用**

让自然语言变可靠的关键是“先约定格式，再容错解析，最后用白名单兜底”。类比：填表办理业务，表格有标准栏目（协议），填表人多画了花边也认（剥围栏），但业务编号必须在本单位目录里（白名单）。解析成功只说明“格式对”，工具名合法还要靠注册表；参数是否正确由上一节校验负责，二者是两道不同关卡。

**④ 项目里怎么用的**

新版提示词的生成与版本变量在 `app/prompts.py:48-50`；解析/重试在 `app/agent/planners.py:284-294`，白名单验证在 `planners.py:312-318`。新项目接入真实大模型时，可照抄“一个 JSON 动作 + 合法动作/工具白名单 + 一次纠错重试 + 兜底拒答”这条链；也可换成其它结构化输出机制，但记得在服务端仍做一次白名单检查。

---

## 6. 可插拔 LLM 后端（Protocol 接口、工厂、mock 与 OpenAI 兼容）

**① 一句话看懂**

决策层只关心“给我一段对话，还我一段文本”，不关心背后是规则模拟器还是真实大模型。换后端像换一个同型号的插头。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

先定接口，再按配置选实现，调用方依赖接口而不是具体类。类比：墙上有一个标准插座，插上台灯或风扇都行；房间电路不用管你插了什么。好处有两点：测试用 mock 稳定又零成本；换服务商只改配置或换一个实现了 `chat` 的类。

**④ 项目里怎么用的**

本项目装配链是 `main.py:27` 调 `get_runner()`，后者根据 `LLM_PROVIDER` 决定是否给 `ReActRunner` 配 `LLMPlanner(get_llm())`。新项目可照抄这层 Protocol 和工厂，先用 mock 把主链路跑通，再换成真实后端；`C:\UGit\portfolio\campus-study-agent\tests\test_llm.py:18-28` 验证工厂选择与缺密钥快速失败。

---

## 7. 多轮会话上下文（滑动窗口 HISTORY_TURNS=6、槽位 last_course_id 指代消解、SQLite 持久化）

**① 一句话看懂**

多轮对话要记住“刚才聊了哪门课”，又不能无限堆积历史。本项目的办法是：历史只留最近 6 条消息；另用一个小抽屉记“上一门课是谁”，这让“它的老师是谁”能接上上下文。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

两种信息分开存：对话原文用于理解语气和上文，只留最近一段；关键状态（上一门课、待确认操作）抽成键值槽位，需要跨重启就落盘。类比：聊天只回顾最近几页笔记本，但手边贴着一张便利贴写“当前讨论 C002”。在 LLM 模式下，槽位还会作为 system 消息注入提示词，模型和规则路由都能看到。

**④ 项目里怎么用的**

用 `app/agent/context.py` 的 `ContextStore` 作为模板：新系统可以按自己的业务定义槽位（例如 `pending` 也借同一套槽位持久化，见确认门小节）；如果以后多进程部署，要换共享存储，因为代码注释已标明 `CONTEXT` 是进程级单例。`HISTORY_TURNS=6` 数的是消息条数，不是对话轮数（一轮问答通常两条消息）。

---

## 8. SQLite 持久化与线程安全（Threading Lock、双检单例）

**① 一句话看懂**

轨迹、任务、会话槽位三样东西存进一个本地 SQLite 文件。多个请求同时来读写时，用一把锁排队，避免数据库连接被抢着用；全局数据库对象用“双检单例”保证只建一个。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

SQLite 适合“零部署、单文件”的个人项目或测试。连接跨线程共享有风险，所以用锁把“读/写一次数据库”变成互斥的小段。类比：家庭账本只有一支笔，谁记账就先拿笔，用完才放回。双检单例像办公室只配一台打印机：进门先看有没有，没有再去仓库领，领的时候还要再确认一次，免得两个人各领一台。注意：`reset_store` 本身没有显式拿 `_store_lock`，主要供测试在单线程夹具里换库。

**④ 项目里怎么用的**

本项目轨迹表 `traces` 同时服务 `/traces` 回放和 `only_fail` 过滤（`app/store.py:80-90`、`app/main.py:76-81`），是评测与排错的数据底；`tasks` 是学习任务落库之处；`sessions` 是槽位跨轮和重启后恢复的依据。新项目起步可照搬这种“一个类 + 一把锁 + 每方法自己提交”的写法；README 给的演进方向是换 SQLAlchemy + Postgres，让工具层和 Agent 层无感知。

---

## 9. FastAPI 接口层（/agent/chat、/agent/tools、/traces、/tasks）

**① 一句话看懂**

接口层像前台接待：检查来客填的表单，叫对应的业务员（Agent、存储层）办事，再把结果按约定的 JSON 格式回给对方。业务细节不写在前台里。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

接口层只负责入口校验和编排，业务逻辑都在 Agent、工具和存储层。请求先由模型校验（Pydantic），补上空白字符串这类额外检查。类比：前台签收快递，只核对收件信息，真正拆箱验货交给仓库。因此换一个前端，甚至换成命令行入口，业务层都不用重写。

**④ 项目里怎么用的**

`main.py` 把 `get_runner`、`execute_tool`、`get_store` 串成“聊天→工具→存储→查询”的可见闭环；`/traces` 是排错和回放的观察窗口，`/tasks` 可以直观验证写操作确认门有没有真的落库。新项目照搬“薄接口 + 厚业务”分层：请求模型、一句话路由函数、统一错误码；`tests/test_api.py:18-62` 覆盖了聊天返回轨迹、空白拒绝、按会话查轨迹和经确认后任务持久化。

## 二、怎么给 Agent 自动打分（agent-eval）

---

## 10. 自动化评测（Golden Dataset、五维度判定、失败分类、回归基线、A/B 对比）

**① 一句话看懂**

把一堆“标准题”交给 Agent 自动做，再用同一把尺子逐题判对错、把失败归类，下次改动再跑一遍和上次比有没有退步，还可做两组对照看改动到底影响什么。

**② 详细阐述**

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


**③ 底层逻辑 & 怎么用**

用固定题库、固定规则、固定统计口径，把“感觉变好了”变成可比较的数字。每道题按“安全底线 → 选对工具 → 传对参数 → 执行成功 → 回答达标”逐级判定，先筛掉最致命的错误。类比：先核对是否给了危险指令不该做的事，再看有没有拿对工具、写对数字，最后检查答案有没有结论词。A/B 做的一件事是人为拿掉一个能力，看系统是“坦白不会”还是“乱编或报错”，所以必须把“拒答”“编造”“内部错误泄漏”分开看。提醒：评测结论只能在题库和判定器口径下解读；现有脚本里 B 组泄漏 13 条也说明它并未达到优雅降级。

**④ 项目里怎么用的**

评测平台通过 `eval_runner.py:21-39` 定位并导入被测 Agent，没有重写 Agent，属于外部质量门禁；`judge/run_eval/write_report/main` 可照搬为最小回归测试流水线。新项目复用时：先定义自己业务的“标准答案字段”（本例是工具名、参数、关键词），再为每个失败维度配一个可读解释；基线文件存的是通过数和总数，看门禁时应关注通过数是否下降以及总题数有没有变（变了不直接对比）。若要做真正 Prompt 版本对比，README 说明需配好真实 LLM 才同构可跑；当前 `ab_compare` 的 B 组是移除工具而非换真实模型。

## 三、把两个项目连起来看（属于上两节的补充，不是新知识点）
- **数据流**：浏览器或脚本 → `app/main.py` 的 `/agent/chat` → `ReActRunner.run`（`app/agent/core.py`）→ `Planner`（mock 规则或 LLM JSON）→ `execute_tool`（`app/tools/base.py`：校验 → 确认门 → 调用 → 计时/异常）→ 业务工具 → SQLite/JSON → `steps/answer` 回前端；轨迹写 `traces`，待确认写 `sessions`，任务写 `tasks`。
- **评测视角**：`agent-eval` 直接调用同一个 `get_runner()`（`eval_runner.py:39`），所以评测题目走的就是真实主循环和工具执行路径，包括确认门两步走；它统计的 `steps` 来自 `AgentResult`，失败可回到 `/traces/{session_id}?only_fail=true` 查看。

## 本文小结
涵盖 ReAct 循环、工具注册表、参数校验、写操作确认门、JSON Action、可插拔 LLM、多轮上下文、SQLite、评测与 FastAPI 十个知识点。

---

# 3. AI 应用 · 知识库与工作流

> 让 AI 只回答有依据的内容，并把流程编排起来

## 1. RAG 是什么（检索增强生成）

**① 一句话看懂**

像“开卷考试”：先翻自己的讲义找出相关段落，再作答。本项目的实现是“找段落 → 拼出带出处的回答”，没有接入大模型。

**② 详细阐述**

仓库自称“课程资料知识库问答系统（RAG）”，流程是上传 Markdown → 切分 → 向量化 → 检索 → 带引用的回答或拒答；代码把 TF-IDF 用作“Embedding”。这里的“回答”其实是摘录文档，并没有调用生成模型。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L200–205
  

```python
  def answer(query: str, store: VectorStore, top_k: int = 3) -> dict:
      hits = store.search(query, top_k)
      if not hits or hits[0][1] < REFUSAL_THRESHOLD:
          return {"answer": "知识库中未找到相关内容，无法回答该问题。", "sources": [], "refused": True}
      best, score = hits[0]
      lines = [f"根据《{best.file}》·{best.section}：", best.text[:200] + ("…" if len(best.text) > 200 else "")]
  
```


**③ 底层逻辑 & 怎么用**

先检索、再给答案、同时给依据。类比：开卷答题写清“答案在第几页”。本实现搜不到可靠依据就拒答；只有找到才返回正文开头最多 200 字，不负责总结未被选中的内容。

**④ 项目里怎么用的**

`core.py` 的 `answer()` 串起“搜索 → 阈值判断 → 摘录与引用”；`app/main.py` L111–113 的 `/api/ask` 调用它。新项目可沿用“先找证据、带出处、允许说不知道”的骨架；若要真正的生成式 RAG，需要另接生成模型，不能把本项目写成已经接了大模型。

---

## 2. Markdown 切分（按标题切节 + 识别代码围栏 + 定长分块）

**① 一句话看懂**

切分就是把长讲义剪成小卡片，每张卡片标好“从哪份文件、哪节来”。切片越小越好找，但不能剪断关键结构。

**② 详细阐述**

`split_markdown()` 逐行读书；“#”到“##”开头行触发换节，标题也留在本节正文里。`in_fence` 记录是否在三个反引号围起来的代码块里，代码块里的 `#` 注释不换节。
  `C:\UGit\portfolio\course-kb-qa\app\core.py` L50–59
  

```python
  for line in text.splitlines():
      if line.lstrip().startswith("
```

"):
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
  
```

python
  def flush():
      text_body = "".join(buf).strip()
      if not text_body:
          return
      for i in range(0, len(text_body), max_len):
          chunks.append(Chunk(text_body[i:i + max_len], file, section, len(chunks)))
  ```

**③ 底层逻辑 & 怎么用**

类比：先按书的章节目录分，再把太长的小节按固定字数剪。注意源码实际是**互不重叠的固定长度切片**，不是前后重叠的滑动窗口；“滑窗”只是注释/简历里的说法。开头（还没遇到标题）归入“前言”；`file` 是调用方传入的；代码围栏只识别 ``` 行对自己的开关；`tests/test_robustness.py` L27–33 验证代码里的“#”不会被当章节名。

**④ 项目里怎么用的**

`scripts/build_index.py` L23–24、`eval/run_eval.py` L30–31 和 `app/main.py` L130 都先 `split_markdown()` 再入库。切块长度由 `Chunk` 带来的三段元数据服务于后面的引用。复用要点：把章节和块号随正文一起存；若需要重叠上下文，要自己改切片逻辑，不说已有重叠。

---

## 3. TF-IDF 向量化（固定 4096 维、crc32 定位、平滑 IDF）

**① 一句话看懂**

把一段文字变成一张“词频成绩单”，长 4096 格。常见的词给低权重，能区分主题的稀有词给高权重，方便比较。

**② 详细阐述**

中文按单个汉字、字母数字按连续串来切词并转小写，例如 `ε-δ` 这种符号会被正则忽略。`fit()` 对全库卡片统计：每个词通过 `zlib.crc32(utf-8字节) % 4096` 找到格子；同一块里重复词或哈希碰撞只让该格子的“文档频数”加一次。然后用平滑公式计算 IDF。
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


**③ 底层逻辑 & 怎么用**

类比：查食堂菜单时，每张讲义都爱写的“核心思想可以概括为”到处都有，不能代表主题；Dijkstra 这种只在一类题出现的词更值钱。源码注释说纯 TF 会被样板词淹没，平滑 IDF 能压低它们。**为什么不用 `hash()`**：源码注释说 Python 内置 `hash()` 会随进程改变，进程 A 保存的向量格位到进程 B 查询时对不上；`crc32` 是稳定校验和，同一字符串各进程都落到同一格。哈希法零密钥可离线，但会把不同的词撞到同格，也只是词面匹配。

**④ 项目里怎么用的**

`TfEmbedder.fit()` 与 `embed()` 分别在 `core.py` L93–110；`VectorStore.add()` L125–130 每次添卡片都重算全库 IDF 并重嵌入已有卡片；查询时 `search()` L136 用同一个 `embed()`。新项目要固定分词、维度、哈希和 IDF；若换成真实 Embedding API，要自己改实现，仓库明确说未内置切换。

---

## 4. 向量索引持久化（三件套、原子替换、一致性校验）

**① 一句话看懂**

把“所有卡片各自对应的向量”及配套信息写进磁盘，重启后能直接检索。三件套必须是一起生成、对得上号的一套。

**② 详细阐述**

保存会写三个文件：`meta.json` 存每块的文本、文件、章节、块号；`matrix.npy` 存行数等于块数的向量矩阵；`idf.npy` 存生成矩阵时用的权重。每个文件先写 `.tmp` 再 `os.replace()` 原子替换，避免写一半；但三个文件分别替换，仍不能看作跨三文件的整体事务，所以加载要检查。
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


**③ 底层逻辑 & 怎么用**

类比：书签贴错页，查到的分数会挂到别人的卡片上。源码注释记录曾有“新 meta + 旧 matrix”错位；真正加载时校验是为了“宁可报错，不要张冠李戴”。三项检查不等于证明内容来自同一次构建；没有保存哈希指纹。

**④ 项目里怎么用的**

`scripts/build_index.py` L19–26 遍历资料调用 `store.save(INDEX)`；`app/main.py` L24–25 启动时 `store.load(INDEX)`；`tests/test_robustness.py` L36–63 验证保存加载后检索一致、截短矩阵会被拒载。新项目至少记住：查询用的权重也属于索引；模型或维度一改，旧索引需重建。

---

## 5. 余弦相似度检索 Top-K 与拒答阈值（0.21 的来历）

**① 一句话看懂**

把用户问题和每张卡片都变成向量，算它们的方向有多接近，取最像的前 K 张；如果连最像的都低于门槛，就说“没找到”。

**② 详细阐述**

向量已经归一化，所以 `matrix @ q` 得到的点积就是余弦相似度；`argsort(-sims)` 从高分到低分排，`top_k` 至少取 1，避免 0 返回空或负数切片。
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


**③ 底层逻辑 & 怎么用**

类比：门卫按最高分放行：可答题最低 0.215 高于 0.21 所以能放行；超纲题 R20 的 0.206 被挡，但 R03 的 0.267 因问题与讲义字面重合而误放。0.21 是看评测得分分布（低风险漏放 vs 误拒）的调参选择，不是通用常数；提高会拦更多超纲也会误拒更多好题。这些是源码注释/报告给出的实测值，改语料可能变化。

**④ 项目里怎么用的**

`app/main.py` L31、L104 还限制 API 的 `top_k` 在 1–20。新项目先用带标注的正常问题和超纲问题看最高分分布，再选阈值；别把“拒答率高/低”当单一目标，要看漏放与误拒各多少。

---

## 6. 引用来源（file / section / score）与评测命中 / 引用覆盖的区别

**① 一句话看懂**

答题时别只说“我找到了”，要告诉用户是哪份讲义、哪一节、像到什么程度；这就是引用溯源。

**② 详细阐述**

有依据时 `answer()` 摘录最高分块的前 200 字，并列出所有 Top-K 来源：`file` 文件名、`section` 章节名、`score` 四舍五入四位小数；拒答时 `sources=[]`。`pos` 存在块里，但这三元素列表里不含它。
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


**③ 底层逻辑 & 怎么用**

类比：不仅抄答案，还拍下书页页码。有章节目录让读者能复核；文件级命中只证明“找对资料”，并不证明具体句子是正确答案。本系统引用的是排序靠前的检索结果，不是人类核验过的事实。

**④ 项目里怎么用的**

`core.py` L208–210 给引用字段；`main.py` L106–108 的 `/api/search` 也返回文件、章节、分数和前 120 字；报告里的 100% 引用覆盖是上述文件级判定。新项目可在元数据中保留更细位置，并把“找对文件”和“答案正确”分开评测。

---

## 7. 评测矩阵（切分长度 × Top-K，命中 / 引用 / 拒答）

**① 一句话看懂**

评测矩阵就是同一套“考卷”换几种切法、取前 3 或前 5 条来考，看怎么配置更稳。

**② 详细阐述**

`eval/run_eval.py` 让 `max_len` 取 300/500/800，每组再取 `top_k` 为 3、5，共 6 次测试。`evalset.json` 40 条，`type=answerable` 的 E01–E20 带 `gold_file`、`gold_section`，`refusal` 的 R01–R20 应拒答。指标分别计算：`hit/n_ans`、`cite/n_ans`、`refused_ok/n_ref`。耗时包括 `store.search` 与 `answer` 两次检索。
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


**③ 底层逻辑 & 怎么用**

类比：同一份试卷做六次模拟考。注意报告结论第 1 条写“最优 300+Top-5”、第 3 条称 Top-5 的引用覆盖“更稳”；六个实测格子却都同为 100%，不能把措辞当成已观察到的提升。Top-K 只影响取多少条候选，拒答只凭最高分，所以增大 K 不会自动修好 R03。同义改写问题仍是本 TF-IDF 方案的已知局限（报告 L19）。

**④ 项目里怎么用的**

评测脚本 `eval/run_eval.py` L75–80 生成六行并由 L95 挑出总分最高、耗时较低的一组；脚本在 L109 写报告，结论部分有实算也有固定文案（如 L102–105），阅读时分别看。新项目固定同一份题集测试每组改动，报告实测数值与失败样例，不要只抄最优结论。

---

## 8. 结构化抽取工作流（固定节点、字段类型校验、重试与转人工、指数退避）

**① 一句话看懂**

像一条流水线：先把招聘描述洗干净，再让模型抽出固定字段，然后用规则验收；没通过就再试，仍失败就交给人工。

**② 详细阐述**

`job_workflow/workflow.py` 的节点依次为 `input_clean`（合并空白）、`llm_extract`（调用 Provider 抽象）、`rule_validate`（校验）、未通过再走重试/最终转人工；成功产出 `done`。`get_llm()` 默认返回离线的规则抽取 `MockLLM`，只有 `LLM_PROVIDER=openai_compatible` 才用 OpenAI 兼容接口。真实调用指定 `response_format={"type":"json_object"}` 并把回复 `json.loads` 成字典。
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

**③ 底层逻辑 & 怎么用**

类比：收表时先按格式验表，涂改错交就退回；呼叫环节正好打不通，等半秒再试、再等一秒；三次仍不行就盖“请人工复核章”。注意规则：校验失败是立刻进入下一次，**不 sleep**，也没有把错误文本拼回提示词；退避只发生在异常分支。`manual_confirm` 是返回的状态值，代码里没人自动接手；它表示“该转人工”，不等于发通知或已办妥。数据集 `regress.py` 确认 20 份中 `jd_05`、`jd_15` 转人工，空输入也会走重试后转人工。

**④ 项目里怎么用的**

可在仓库根目录 `ai-workflow-toolkit` 用 `python job_workflow/workflow.py "岗位：Python后端。地点：成都。3 年经验，本科。熟悉 Python/MySQL。"` 跑样例（见 `README.md` L21–30；本次未执行）。`regress.py` L30–36 检查正常样本 `status=done` 且字段齐全，冒烟脚本没有把类型全部再验一遍，类型逻辑见 `node_rule_validate()`。新项目复用这套“校验器 + 有上限重试 + 可观察步骤”的结构；面对 429 等瞬时错误可保留退避，非瞬时错误要有转人工兜底。邮件示例（`email_classifier/classify.py` L22–41、L44–56）也是确定性规则分类→抽取→判重；同类邮件按“类别+截止时间”判重，`due=None` 不参与，防止把无日期待办误删。它是另一条示例流程，不是调用真实大模型。

---

## 9. Dify DSL 对应关系（Python 编排的图形化骨架）

**① 一句话看懂**

DSL 像“流程图说明书”，把开始、洗文本、找模型、验字段、分支、人工、结束这些方框及箭头写下来。

**② 详细阐述**

`ai-workflow-toolkit/job_workflow/dify/job_workflow_dsl.yml` 是手写骨架，顶部注释说明节点 ID/边与 Python 对应、版本不同需导入后微调。YAML 用 `app.mode: workflow` 声明工作流；开始节点的输入变量是 `jd_text`；`input_clean` 是 Python 代码节点；`llm_extract` 是 LLM 节点；`rule_validate` 是代码节点；随后 `if-else` 分流。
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


**③ 底层逻辑 & 怎么用**

类比：一份流程图草稿，方框是节点，线是下一步。**是骨架，不是逐行为一的等价实现**：Python 同一个循环最多重试，异常与校验失败都计入；DSL 的 `retry_extract` 只是配置项，图上网线上失败后前往人工，未画出失败后成功回流校验的路，也没有 Python 的 `steps` 耗时日志。DSL 校验片段对字符串和列表元素类型检查更少，结束节点值选择器也与 Python 汇总字段/格式不同；不能把封面式主链对应当作 DSL 已经过导入验收。`ai-workflow-toolkit/README.md` L53 明确说 Dify DSL 导入验收仍是未来计划，当前口径是显式 Python 编排。

**④ 项目里怎么用的**

先读 `job_workflow/workflow.py` L4–10 与 `dify/job_workflow_dsl.yml` L47–54 对照主链；复用思路是先固定节点输入/输出与分支条件，再做平台映射。若真要在 Dify 用：把 DSL 导入后按当前平台字段微调，单独验证重试（含异常）、严格类型校验、人工节点和导出变量，再上线。

---
**一句话总览**：讲了 RAG 骨架、Markdown 切分、TF-IDF、索引持久化、余弦检索与拒答、引用、评测矩阵、结构化工作流（校验/重试/人工/退避）和 Dify DSL 对照。

---

# 4. 前端 / Java / 测试

> 把界面、后端与自动化测试串起来

## 1. Vue 3 + Vite 工程结构与 pnpm Monorepo

**① 一句话看懂**

一个仓库里放一个主应用和一个后台组件库；Vue 写界面，Vite 负责启动和打包，pnpm 用 workspace 识别两个子工程。

**② 详细阐述**

主应用的入口 `campus-events/src/main.ts:15-26` 先 `createApp(App)`，再装 Pinia、Router、Element Plus，最后 `app.mount('#app')`；入口先注册全局图标、后加载主题样式。`campus-events/vite.config.ts:7-29` 配了 Vue 插件、`vite-plugin-mock`、`@` 路径别名、端口 5173、`base: './'` 与 `dist` 输出。根配置把两个目录列为 workspace 成员（下文 `pnpm-workspace.yaml:1-3` 原文），并列出允许运行构建脚本的依赖（同文件 11-14）。可复用库 `admin-components/package.json:2-15` 的包名是 `@campus/admin-components`，入口指向源码，Vue/Element Plus 声明为 peer。`admin-components/src/index.ts:2-5` 统一导出 `SearchForm`、`PagedTable`、`ConfirmDialog`、`StatusTag`。**注意实际接法**：主应用 `campus-events/package.json:13-21` 没有声明这个库依赖，主应用 `src` 里也搜不到该包的 import；它有独立演示工程 `admin-components/demo/DemoView.vue:3-11` 直接 `from '../src'`。所以当前是“同仓独立组件库 + 演示页”，不是主应用已使用它。

```ts
// C:\UGit\portfolio\campus-events-vue\pnpm-workspace.yaml:1-3
packages:
  - 'campus-events'
  - 'admin-components'
```


**③ 底层逻辑 & 怎么用**

根脚本 `pnpm --filter campus-events dev`（`package.json:11`）按包名挑一个子工程启动；`build` 对主应用先 `vue-tsc --noEmit` 再 `vite build`（`campus-events/package.json:9`）。类比：Monorepo 是一栋“共享仓库”楼，workspace 成员是独立住户，组件库像公共家具厂；**放在同一楼不等于已经搬进去用**。复用组件要显式声明依赖并 import，或从统一出口复制源码，且按 `admin-components/src/types.ts` 约束 props/emits。配置只说明工程怎么搭，不代表所有包已相互链接。

**④ 项目里怎么用的**

主应用的 `src/` 分 `views`（页面）、`api`（接口）、`stores`（状态）、`router`（导航）、`utils`（请求）、`layout`（外壳）、`mock`（假后端）。组件库里的 `PagedTable.vue:28-42` 把列渲染成 `el-table-column`，`custom: true` 的列由父页面用 `#col-{prop}` 接管；`demo/DemoView.vue:67-69,116-127` 展示本地切片和自定义状态列。新项目先划清入口、业务层、公共组件，再决定通过包依赖还是复制复用，不要把演示页能跑误认为业务页已集成。

---

## 2. Pinia 状态管理（setup store、响应式计算与权限菜单）

**① 一句话看懂**

Pinia 把“当前用户、登录令牌、菜单”放在一个共享小仓库里；任何页面不用来回传 props，也能知道“谁登录了、能看哪些菜单”。

**② 详细阐述**

`campus-events/src/stores/user.ts` 用 `defineStore('user', () => { ... })` 的 setup 写法（第 29 行）：`token` 和 `user` 是 `ref`，分别从 localStorage 的 `qinhe.token`、`qinhe.user` 恢复（第 8-9、29-41 行，坏 JSON 返回 `null`）；`isLoggedIn`、`displayName`、`role`、`menus` 是派生值（第 43-59 行）。全量菜单含 `dashboard`、`activity`、`enrollment`、`checkin`、`venue` 权限点，`/activities/new` 对运营人员隐藏且要求 `activity:create`（第 20-27 行）。菜单过滤规则见下方节选。这里的 `role/permissions` 来自登录响应并保存在客户端，只用于前端判断，不是向服务器鉴权；`utils/request.ts:13-16` 是另从 localStorage 读 token 注入请求。

```ts
// C:\UGit\portfolio\campus-events-vue\campus-events\src\stores\user.ts:48-59
const menus = computed<MenuItem[]>(() => {
  if (!user.value) return []
  // localStorage 数据可能被手动改坏：permissions 缺失时按空数组降级，避免页面崩溃
  const perms = user.value.permissions ?? []
  const isAdmin = user.value.role === 'admin'
  return ALL_MENUS.filter((m) => {
    if (m.hidden) return false
    if (isAdmin) return true
    if (!m.permission) return true
    return perms.includes(m.permission)
  })
})
```


**③ 底层逻辑 & 怎么用**

`main.ts:22-23` 先装 Pinia 再装 Router；页面/守卫通过 `useUserStore()` 访问同一个 store。`login()`（`stores/user.ts:67-74`）把接口返回的 `token/user` 写进响应式状态并持久化；`logout()`（76-81 行）同时清空内存与 localStorage；`hasPermission()`（61-65 行）供路由守卫等复用同一判断。computed 的结果由读取的 `ref` 决定何时重新计算；**只改 localStorage 不会改 Pinia 内存**。类比：大家共用一个记事本，只改贴在墙上的备份，记事本里写的内容不会跟着改；但**前端记事本也不是真正发通行证的保安**。`MainLayout.vue:23,63-72` 用 `v-for="m in menus"` 把过滤结果渲染成侧栏链接，`:is` 动态取图标名（主入口已全局注册图标）。

**④ 项目里怎么用的**

本项目 `user.ts:30-31,43-59,61-74` 用“token 看是否登录、role/permissions 看能看什么”服务 `router/index.ts:76-85` 和布局。复用先写最小状态（token、user、isLoggedIn），派生菜单别手写第二份；权限缺失用 `?? []` 降级。真实应用收紧安全时，前端菜单只负责好用、不当作后端授权，敏感接口须服务端重查身份和角色（`campus-events-vue/README.md:76-77` 也注明此边界）。不要把演示代码当成“已做到服务端权限”。

---

## 3. Axios 封装、统一错误归一化与 401 退出

**① 一句话看懂**

页面不直接碰 Axios，而调用 `api/index.ts` 的业务函数；请求出口统一盖章（带 token），回信入口统一拆信封（取 `data`、处理业务码和 HTTP 错误）。

**② 详细阐述**

`campus-events/src/utils/request.ts:18-21` 建一个带 `baseURL: '/api'`、`timeout: 10000` 的 `service`。请求拦截器（24-31 行）从 localStorage `qinhe.token` 取令牌，有值就设 `Authorization = Bearer <token>`，再返回 `config` 继续走。响应成功拦截器（34-43 行）把响应体按 `{ code, data, message }` 解读：**HTTP 2xx 只是送到了；`res.code !== 0` 仍被当业务失败**，`ElMessage.error` 后 reject；`code === 0` 才只返回 `res.data`。业务函数声明返回类型，下方原文声明接收 `DashboardStats`；前端这个 `0` 与 Java 后端的 `200` 是不同约定，别混读。

```ts
// C:\UGit\portfolio\campus-events-vue\campus-events\src\utils\request.ts:64-66
export function request<T>(config: AxiosRequestConfig): Promise<T> {
  return service.request(config) as Promise<T>
}

// C:\UGit\portfolio\campus-events-vue\campus-events\src\api\index.ts:59-61
export function getDashboard() {
  return request<DashboardStats>({ url: '/dashboard', method: 'get' })
}
```


**③ 底层逻辑 & 怎么用**

axios 的错误回调（`request.ts:44-60`）先读 `error?.response?.status`；**401** 走 `ElMessage.error('登录已过期，请重新登录')`、`useUserStore().logout()`，当前 hash 不在登录页时加 `redirect` 跳登录（48-54 行注释解释：只删缓存会留下内存里的“假登录态”）。其他情况（包括没有响应的网络异常）用 `error?.response?.data?.message || error?.message || 默认提示` 取消息，再 reject（55-59 行）；业务 code 非 0 的错误处理分支是第 37-39 行。类比：门卫先验通行证、前台统一查收件格式，收到“凭证失效”就让办公区同时清掉内存凭证和保存的副本。**实现细节**：获取 token 是读 localStorage 而非从 store 取；`as never`/`as Promise<T>` 是类型断言，不改变运行时对象。

**④ 项目里怎么用的**

新增接口照 `api/index.ts:21-26` 包装 `request<...>`；调用方如 `Dashboard.vue:88-99` 直接把结果赋给 `stats` 且只判断 Promise 是否抛错。新项目也应统一约定前后端信封与成功码，设计 401 入口时同时清状态和持久化。注意 `auth/login` 等无需 token 的入口在当前封装下**没有按请求跳过注入的开关**，要支持需改封装；响应处理依赖 `{ code: 0, data, message }` 格式，Java `api/user/login` 返回 `code: 200`，被直接调用时会走 `res.code !== 0` 并报“请求失败”。上线前还需确认：`vite.config.ts:11-15` 让 Mock 无条件启用，`README.md:86` 又说构建产物不包含 Mock，这里记录的是两处文字差距，未执行构建验证。

---

## 4. Vue Router 路由守卫与动态菜单

**① 一句话看懂**

地址栏敲哪条“门”，先经过导航守卫检查：公开页直接进，没登录的去登录，登录了但权限不足的去能去的第一页；菜单只展示有权限的入口。

**② 详细阐述**

`campus-events/src/router/index.ts:6-67` 用 `createWebHashHistory` 建路由，带 `#` 路径，`/:pathMatch(.*)*` 落到 404；子页面用 `meta: { permission: ... }`，登录和 404 带 `public: true`。守卫 `beforeEach` 位于第 69-88 行（下文原文），两条关键判断分别是 `isLoggedIn` 与 `hasPermission(perm)`。动态指**菜单项按用户数据计算得出**（`stores/user.ts:48-59` 的 computed），不是运行时向服务器下载新路由；路由记录仍写在 `routes` 配置里。

```ts
// C:\UGit\portfolio\campus-events-vue\campus-events\src\router\index.ts:69-85
router.beforeEach((to) => {
  const userStore = useUserStore()

  // 公开页面放行
  if (to.meta.public) return true

  // 未登录 → 登录页
  if (!userStore.isLoggedIn) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
  // 已登录但无权限 → 重定向到看板（或第一个可访问菜单）
  const perm = to.meta.permission as string | undefined
  if (perm && !userStore.hasPermission(perm)) {
    const first = userStore.menus[0]
    return first ? { path: first.path } : { name: 'not-found' }
  }
```


**③ 底层逻辑 & 怎么用**

`MainLayout.vue:23,63-72,95-105` 从 `userStore.menus` 生成桌面侧栏和移动端抽屉；`router/index.ts:90-93` 的 `afterEach` 用页面 `meta.title` 设置标题。守卫等候导航结果，像图书馆门口核对学生证并指路。`beforeEach` 的最后一行 `return true` 在原文第 87 行，节选截到第 85 行；若一个人没有菜单且无权限访问目标，会进 404；若重定向命中自己的第一条入口，仍要确保该入口的权限判断能匹配。登录页是否处理 `redirect` 由 `views/Login.vue` 负责，这段守卫只负责把它带上。

**④ 项目里怎么用的**

给新路由加 `meta.permission` 的同时，在 `ALL_MENUS` 增加入口，守卫、菜单、按钮都由同一 `hasPermission` 判断，避免“看得见进不去”。示例 `operator` 没有 `activity:create`（`README.md:51-54`）：隐藏发布入口不代表改一下 localStorage 便获正规角色；服务端/新后端要继续鉴权，CSS 隐藏不是安全边界。

---

## 5. ECharts 数据看板：异步取数后挂图

**① 一句话看懂**

进看板先调用接口拿统计数据和趋势数据，等对应 `div` 真出现在页面上，再用 ECharts “往画布里画”折线图和环形图；离开页面销毁图表。

**② 详细阐述**

`campus-events/src/views/Dashboard.vue:3-15` 导入 ECharts、`getDashboard` 与类型，保留 loading/error/stats 状态，两个 `ref` 指向 DOM，两个图表实例按 `let` 存放。`load()`（88-101 行）取数后 `await nextTick()` 等渲染，依次 `renderTrend()`、`renderCategory()`；失败置错，`template`（119-156 行）中 `v-loading`、`el-alert`、`v-else-if="stats"`、`el-empty` 给出加载、错误、内容、空状态。两个图容器分别 `ref="trendRef"`、`ref="catRef"`。数据不来自真实后端，而是 `vite.config.ts:11-15` 的 Mock，对应 `mock/index.ts:212-216` 返回 `DASHBOARD`。

```ts
// C:\UGit\portfolio\campus-events-vue\campus-events\src\views\Dashboard.vue:88-101
async function load() {
  loading.value = true
  error.value = false
  try {
    stats.value = await getDashboard()
    await nextTick() // 等待 DOM 渲染后再初始化图表
    renderTrend()
    renderCategory()
  } catch {
    error.value = true
  } finally {
    loading.value = false
  }
}
```


**③ 底层逻辑 & 怎么用**

`renderTrend()`（32-63 行）`echarts.init(trendRef.value)` 后 `setOption`，`xAxis.data` 是日期，两条 `type: 'line'` 的 series 分别是活动数/报名数；`renderCategory()`（65-86 行）用 `type: 'pie'` 和 `radius: ['45%','72%']` 画环形图和 `categoryDist` 分类数据。`onMounted` 加 `window.resize`，`onBeforeUnmount` 移监听、对两个实例 `dispose()`（103-116 行）。图表 DOM 必须有已知高度，`style` 中 `.chart { height: 300px }`（199-202 行）。为什么等 `nextTick`：数据没到就不渲染容器，容器没长度宽度，画图会找不到地方落笔。类比：先拿到报表、装好画框，再叫画师；**拿到同一份数据并不等于画一张折线图，再重画一张环形图**。当前代码在若重复 load 时未先 dispose 旧实例，也不监听 stats 触发重绘，复用时可补上清理。

**④ 项目里怎么用的**

数据带 `trend`（date/activities/enrollments）与 `categoryDist`，接口类型在 `campus-events/src/types/index.ts`（`DashboardStats`）；图表样式和数据转换都在 `Dashboard.vue:32-86`。新项目按“API → 数据形状 → 容器建立 → init/setOption → resize/dispose”做最小闭环，先验证 loading 和失败提示，再拆成通用组合式函数或图表组件。

## 二、Java：Spring Boot 二手交易 + 短链

---

## 6. Spring Boot 分层架构：Controller → Service → Mapper → 表

**① 一句话看懂**

接口入口只负责收请求、核实身份、把结果包起来；业务规则放 Service；Mapper 发出真正 SQL；entity 和 DTO 分别服务数据库与接口。

**② 详细阐述**

下面用 `marketplace 根` 代指 `C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\java\com\resume\marketplace`。`marketplace 根\controller\OrderController.java:30-41` 展示 `POST /api/order` 和 `/{orderId}/status` 两个入口；Controller 用构造注入 `OrderService`，校验请求并 `Result.success(...)`。`service\OrderService.java:10-25` 是接口，`service\impl\OrderServiceImpl.java:29-86,96-177` 是具体规则：读商品、查是否在售、拒绝自购、带条件更新商品状态，再建订单；状态变更查 `canTransitTo`、条件更新、取消后回补商品在售。**Mapper 约定**：`mapper\OrderMapper.java` 是接口，`marketplace\src\main\resources\mapper\OrderMapper.xml` 是 SQL，同一 namespace 把 Java 方法名和 SQL 的 `id` 串起来。

```java
// C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\java\com\resume\marketplace\controller\OrderController.java:30-34
@Operation(summary = "创建订单（买家下单）")
@PostMapping
public Result<OrderVO> create(@Valid @RequestBody OrderCreateRequest request) {
    return Result.success(orderService.create(requireLogin(), request.getProductId()));
}
```


**③ 底层逻辑 & 怎么用**

请求往下传像餐厅点单：Controller 前台登记、`requireLogin()`（`OrderController.java:61-67`）看是不是登录人；Service 后厨判断商品还能不能卖（`OrderServiceImpl.java:43-63`）。同一个 Service 后面有 `@Transactional` 包住多步数据库操作，业务失败抛 `BusinessException`，由全局异常转成合适 HTTP 状态。实体 `entity/Order.java:12-22` 是 `orders` 表字段的镜像（金额 `BigDecimal`、时间 `LocalDateTime`）；请求 DTO `dto/OrderCreateRequest.java:8-11` 只收 `productId`；响应 VO `dto/OrderVO.java:9-19` 是出去的字段；`dto/ProductRequest.java:15-28` 带 `@NotBlank`/`@DecimalMin` 等校验，`Controller` 参数加 `@Valid` 才会触发，`GlobalExceptionHandler` 收住校验异常。

**④ 项目里怎么用的**

二手交易要的是下单后更新订单、商品状态、取消后回补；Service 管这条规则链而 Controller 保持薄，这样测试下单规则可直接读 `OrderServiceImpl`。新项目先规定请求/响应 DTO 与数据库 entity，避免把密码等无关列发出去；DTO 写校验，Service 写流程，Mapper 写 SQL。跨表并发时注意是带条件 UPDATE 的业务/数据库保障（见 MyBatis 知识点），不是给方法加一个数据库事务注解就自动防超卖。短链是同一仓的独立 Spring Boot 应用 `C:\UGit\portfolio\campus-marketplace-java\shortlink`，用 `JdbcTemplate` 代替 MyBatis（`shortlink\src\main\java\com\resume\shortlink\repository\ShortUrlRepository.java:15-28`），两层工程各有自己的启动入口和端口，不是一次 `SpringApplication.run` 自动带上彼此。

---

## 7. JWT 签发、OncePerRequestFilter 与 ThreadLocal 请求上下文

**① 一句话看懂**

登录拿一张服务端签名的“电子通行证” JWT；之后每次 HTTP 请求带它，过滤器验章、取用户编号与角色放进当前线程的小抽屉，Controller/Service 不用每次从请求里翻。

**② 详细阐述**

JJWT 工具 `marketplace 根\security\JwtUtil.java:76-99` 的 `generateToken` 写入 subject=用户 ID、claims 的 role、签发/过期时间并 `signWith(key)`；`parseToken` 用同一 key 校验签名和过期。`marketplace 根\service\impl\UserServiceImpl.java:62-71` 用 `passwordEncoder.matches` 验密码后签 token。`marketplace\src\main\resources\application.yml:42-49` 规定 `JWT_SECRET` 从环境变量取、7 天有效期、`Authorization` 和 `Bearer ` 前缀；`JwtUtil.java:44-66` 没配置时用 `SecureRandom` 随机生成密钥并使旧 token 重启失效，显式值不足 32 字节直接启动报错。JWT 像带防伪章的票，服务端靠签名识别，不靠把 Session 放内存；但签名防伪不是保密，**不要把密钥和敏感明文直接放进 claims**。

```java
// C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\java\com\resume\marketplace\security\JwtAuthFilter.java:48-64（删空行）
if (StringUtils.hasText(token) && jwtUtil.validate(token)) {
    try {
        Claims claims = jwtUtil.parseToken(token);
        Long userId = Long.valueOf(claims.getSubject());
        String role = claims.get("role", String.class);
        UserContext.set(userId, role);
    } catch (Exception e) {
        // 解析异常按无效 token 处理
    }
}
try {
    chain.doFilter(request, response);
} finally {
    // 请求结束务必清理，避免 ThreadLocal 内存泄漏 / 数据串号
    UserContext.clear();
}
```


**③ 底层逻辑 & 怎么用**

`JwtAuthFilter.java:25,42-74` 继承 `OncePerRequestFilter`，从请求头提取并剥去 `Bearer ` 前缀（68-74 行），解析成功后 `UserContext.set`。过滤器不阻断无效 token 的请求，仍继续 `chain.doFilter`；后续接口自己查 `UserContext.getUserId()`、没有就抛 401（见 `ProductController.java:67-73`）。没带、篡改或过期 token 在这里不会得到用户身份；**过滤器不自动替所有接口回 401**。`security\UserContext.java:12-34` 是静态的 `ThreadLocal<Long> USER_ID` 与 `ThreadLocal<String> ROLE`，`clear()` 用 `remove()`，不是设空。由 `finally` 保证就算后续抛错也会清，因为线程可能被下一个请求复用，残留身份会让“下一位顾客拿到上一位的号码”。`config\WebSecurityConfig.java:60-67` 用 `FilterRegistrationBean` 适配 `/api/*`；注释提醒不能把 Spring 风格 `/api/**` 写进 Servlet URL pattern。**两个容易误解的点**：① `JwtAuthFilter:48-56` 先 `validate`（里面 parse 一次），成功又 parse 一次，两次解析之间不算原子；若要严格，一次解析即可。② ThreadLocal 只在线程内可用；新线程要用身份，需显式传递。

**④ 项目里怎么用的**

本项目用 `UserContext.getUserId()` 判“是否是本人”，用 `getRole()` 判“订单是否可看/可改/管理员”（见 `OrderServiceImpl.java:101-106,141-146`），类似前端的 `role/permissions`，但这里末端的 Service 自己也校验，不可只靠前端菜单。新项目必须按 `try/finally` 清线程数据；新增业务查询别依赖残留旧值。配置生产固定密钥，不在前端打印完整 token（过滤器第 46-47 行仅打印 `<present>`/`<none>`）。

---

## 8. RoleInterceptor + @RequireRole 注解角色校验

**① 一句话看懂**

接口若写 `@RequireRole(RoleEnum.ADMIN)`，就像门上贴“仅管理员”；一个统一拦截器查看门口和当前角色，不够资格返回 403，没登录返回 401。

**② 详细阐述**

`marketplace 根\annotation\RequireRole.java:15-20` 给注解设 `@Target({METHOD, TYPE})` 和 `@Retention(RUNTIME)`，运行时反射可读，值为一个 `RoleEnum`。`security\RoleInterceptor.java:15-46` 实现 `HandlerInterceptor.preHandle`：非 `HandlerMethod` 直接放行；有方法注解先读方法，没有读类注解（25-28 行），都没有不做角色校验；先依据 `UserContext.getUserId() == null` 给 401，再要求 `requireRole.value().value().equals(currentRole)`，不匹配给 403；`writeError`（48-53 行）直接设置 HTTP 状态和 JSON。**实际使用的只有 `marketplace 根\controller\ReportController.java:46,53` 的 `listAll`、`handle` 两条管理员接口**；注解可以标在类上，不代表项目所有 Controller 都标了。买卖双方/当事人是数据归属检查，不等于角色校验。

```java
// C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\java\com\resume\marketplace\security\RoleInterceptor.java:24-31,40-44（原文分段）
RequireRole requireRole = handlerMethod.getMethodAnnotation(RequireRole.class);
if (requireRole == null) {
    requireRole = handlerMethod.getBeanType().getAnnotation(RequireRole.class);
}
if (requireRole == null) {
    return true; // 无需角色校验，放行
}
String currentRole = UserContext.getRole();
if (!requireRole.value().value().equals(currentRole)) {
    writeError(response, 403, "无权限访问该资源");
    return false;
}
```


**③ 底层逻辑 & 怎么用**

注册位置在 `config\WebSecurityConfig.java:73-75`，`addInterceptor(new RoleInterceptor()).addPathPatterns("/api/**")`，且运行在 JWT 过滤器之后；比喻：门卫（过滤器）先盖章写身份，走廊再遇各房间贴着“仅管理员”的检查员（拦截器）。当前是**单角色精确匹配，不是 `hasAnyRole`**；管理员票不等于学生票，例如测试项目 `api_tests/test_permission.py:71-74` 断言管理员选课也 403（管理员不是 `student` 这个角色）。实际新增管理接口要在 `RoleInterceptor` 信任的 `UserContext` 填好后判断，并写正反路径测试（未登录 401、普通用户 403、目标角色 200）。

**④ 项目里怎么用的**

`ReportController.java:45-59` 用注解确保查看、处理全部举报仅 ADMIN；不加注解的 `report/mine` 走 `requireLogin()`。复用先设计“角色表 + 注解 + 运行时生效位置 + 异常状态码”，再看是否要按资源归属而不是单角色判断。当前短链项目没有这套 `RoleInterceptor`/`@RequireRole`，不要因为同仓就认为短链也有角色鉴权。

---

## 9. 统一响应 Result、BusinessException 与全局异常处理

**① 一句话看懂**

成功和失败都装成“编号、消息、数据”三格的相同信封；业务代码只管遇到错误就抛 `BusinessException`，由统一处理器决定 HTTP 状态码和回信内容。

**② 详细阐述**

`marketplace 根/common/Result.java:11-38` 定义 `int code`、`String message`、`T data` 与静态 `success`/`fail`。现状是成功 `code=200`、`message="success"`、`data` 为泛型内容；失败 `fail(code,message)` 的 `data=null`。`common/BusinessException.java:10-22` 自带 `code`，无参消息构造默认 400；是 `RuntimeException` 便于 `@Transactional` 的回滚流程。`common/GlobalExceptionHandler.java:33-48` 的 `handleBusiness` 用 `ResponseEntity.status(toHttpStatus(e.getCode())).body(Result.fail(...))` 保持 **HTTP 状态与业务 code 对齐**（分别 401、403、404、409，其余业务码回退 400；这里的简称见 `Result.java:9` 注释）。校验错误、非法 JSON、路径类型不匹配、无路由、未知异常（同一文件 50-96 行）各归各：可行情况给 400/404，真系统异常给 500，并记录错误日志，**不将堆栈直接放前端**。

```java
// C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\java\com\resume\marketplace\common\GlobalExceptionHandler.java:33-38
@ExceptionHandler(BusinessException.class)
public ResponseEntity<Result<Void>> handleBusiness(BusinessException e) {
    log.warn("业务异常: {}", e.getMessage());
    return ResponseEntity.status(toHttpStatus(e.getCode()))
            .body(Result.fail(e.getCode(), e.getMessage()));
}
```


**③ 底层逻辑 & 怎么用**

需要“已达上限/非法限制”等可预期失败时，`throw new BusinessException(409, ...)`（如 `OrderServiceImpl.java:60-63`）；需要参数先行筛选时，Controller 的 `@Valid` 配合 DTO 约束，如 `dto/OrderCreateRequest.java:10-11`。类比：所有回复都套同款信封，前端只需学会读 `code/message/data`。**常见误区**：异常处理器只接住到达 Controller/MVC 的异常。JWT 过滤器和 `RoleInterceptor` 是更早的 Servlet/拦截层，`JwtAuthFilter` 不直接返回 401，`RoleInterceptor.writeError` 自己写响应；若请求路径不存在，会和 Advice 的处理范围不同。统一返回结构 ≠ 所有场景必有 `data`，`Void` 成功时可为 `null`；HTTP 状态、业务码、页面 JSON 要逐层对照。

**④ 项目里怎么用的**

看错误价格怎么校验，可参考 `dto/ProductRequest.java:26-28` 的 `@DecimalMin("0.01")`；返回结构用 `ProductController.java:31-33` 的 Result 信封。测试测试项目时可参考 `course-api-testing/api_tests/utils/assertions.py:11-33`：HTTP 状态用 `status_code`，业务错误的是 `detail`。Java 项目的业务异常正文是 JSON `message`；两处不是同一协议，不应假设字段一样。新项目先读 `response.status_code` 再按预期解析 `response.json()`，别只看 HTTP，也别只截取前 500 个字符猜响应。

---

## 10. MyBatis 映射、实体与条件更新（订单防脏改）

**① 一句话看懂**

Java 方法描述“查订单/改状态”，XML 里写真正的 SQL；ResultMap 把表的 `created_at` 这类下划线列转成 Java 的 `createdAt`。更新状态时“WHERE 当前旧状态 = 预期旧状态”，防止两人同时操作把订单推错。

**② 详细阐述**

`marketplace\src\main\resources\application.yml:27-34` 配置 `mapper-locations: classpath:mapper/*.xml`、实体别名包、`map-underscore-to-camel-case: true`、日志用 SLF4J。`mapper\OrderMapper.java:14-25` 声明 `int insert`、`Order findById`、`int updateStatus`，多个参数用 `@Param` 命名。XML `marketplace\src\main\resources\mapper\OrderMapper.xml:6-16` 的 `resultMap` 把列与属性一一映射，`insert`（18-22 行）用 `#{orderNo}` 等占位符（预编译参数而非字符串拼 SQL）并 `useGeneratedKeys="true" keyProperty="id"` 回填主键。关系映射像“数据库表格 → Java 对象”的对照表；`entity\Order.java` 是这种对象形状，`dto\OrderVO.java` 是发回前端的形状。**实体不等于 API DTO**：`entity\User.java:13-18` 甚至有凭据字段，而 `dto\LoginResponse.java:6-12` 只发 token 和公开用户字段。

```xml
<!-- C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\resources\mapper\OrderMapper.xml:32-36 -->
<update id="updateStatus">
    UPDATE orders
    SET status = #{to}
    WHERE id = #{id} AND status = #{expectedFrom}
</update>
```


**③ 底层逻辑 & 怎么用**

`service/impl/OrderServiceImpl.java:118-127` 先用 `OrderStatus.canTransitTo(target)` 判断 **PENDING → PAID → COMPLETED**、**PENDING/PAID → CANCELED** 等合法流转（实现见 `enums/OrderStatus.java:39-55`，终态不再允许变更），再 `orderMapper.updateStatus(orderId, from.name(), target.name())`；返回受影响行数为 0 就抛“订单状态已变更”。**不是先查再盲改**：SQL 只认实际行仍是预期旧状态才改，接口体现的是乐观条件更新（把状态当版本条件，不是单独的 version 字段）。下单时 `ProductMapper.xml:92-95` 的 `UPDATE product SET status='SOLD' WHERE id=#{id} AND status='ON_SALE'` 也只让一位买家把在售改为已售，受影响零行就返回冲突；取消后 `ProductMapper.xml:97-100` 把 SOLD 回补 ON_SALE（调用 `OrderServiceImpl.java:129-132`），这些多步在 `@Transactional` 内协调。另见 `ProductMapper.xml:50-83` 以 `<where>`/`<if>` 拼接可选过滤，`LIMIT #{offset},#{size}` 分页。类比：只有票上还印着“待取”才允许把票撕给“已取”，两个人拿同一旧票，只有第一张在柜台有效。**应用注意**：该方法里有调用 `toVO(requireOrder(orderId))` 再取最新状态；并发还可有多线程或重放，需事务隔离、锁/再校验等生产设计来加强，不能把一条条件 UPDATE 说成解决一切并发。

**④ 项目里怎么用的**

先写 `OrderMapper.java` 方法及参数名，再在 `OrderMapper.xml` 写同 id 的 SQL；如果订单是历史，`OrderServiceImpl.java:65-70` 会在生成订单时将商品价格快照进 `amount`，商品改价不影响旧单。新项目特别小心金额（`BigDecimal`/数据库 `DECIMAL`，不要用浮点直接算）和唯一键（`OrderServiceImpl.java:71-85` 撞订单号最多重试三次，注释也说明换数据库重试处理复杂）。数据结构在 `marketplace\src\main\resources\schema.sql:52-68`，下单与状态约束可对照 `OrderMapper.xml:32-36` 和 `ProductMapper.xml:93-104`，用于理解为什么更新要带旧状态条件。

---

## 11. Base62 短码算法、冲突重试与“读时 + 定时”过期清理

**① 一句话看懂**

用适合放进网址的 62 个字母数字，把随机整数转成短码，并保存“短码 → 原网址、到期时间、访问数”；到期就不跳转，另每小时扫库删旧记录。

**② 详细阐述**

`campus-marketplace-java/shortlink/src/main/java/com/resume/shortlink/util/Base62.java:12-15,26-59` 的字母表是 `0-9A-Za-z`，基数 62。`encode` 取余选字符、除 62 缩小数字、逆序拼接；0 特判为 `"0"`，负数抛异常。下方官方自测 `Base62Test.java:18-23` 含 `Base62.decode(Base62.encode(n)) == n`，类比：换一种“62 进制数制”表达同一个编号；它不是加密/哈希不会保证唯一。`service/impl/ShortUrlServiceImpl.java:75-77,143-170` 才是生成入口：`SecureRandom.nextLong() & Long.MAX_VALUE` 得非负随机值，`Base62.encode` 后不足 6 位补前导 `'0'`，过长则 `substring(0,length)` 截断；**截断会损失信息量，不能据 encode/decode 可逆就以为随机出来的最终短码可解码回原随机数**。`shortlink/src/main/resources/application.yml:20-26` 规定长度 6、默认 30 天、域名前缀。

```java
// C:\UGit\portfolio\campus-marketplace-java\shortlink\src\main\java\com\resume\shortlink\util\Base62.java:34-39
while (num > 0) {
    int rem = (int) (num % BASE);
    sb.append(ALPHABET.charAt(rem));
    num = num / BASE;
}
return sb.reverse().toString();
```


**③ 底层逻辑 & 怎么用**

`Base62.decode`（45-58 行）用 `num = num * BASE + value` 还原，非法字符抛错，还做 `Long.MAX_VALUE` 上限的溢出校验（`Base62Test.java:31-38` 验证了非法输入）。短链创建 `ShortUrlServiceImpl.java:49-107` 只接受含主机的 `http/https` URL（52-62 行）；自定义短码用正则限定 1–16 位字母数字并排除 `error`/`api`（65-73 行），先 `existsByCode` 是给用户友好提示，真正保证并发唯一靠短码唯一索引和捕获 `DuplicateKeyException` 重试（88-101 行；字段约束见 `shortlink\src\main\resources\schema.sql:10-19`）。**过期有两层**：`resolve`（110-120 行）先查，不存在给 404；`expireAt.isBefore(now)` 时给 410 且不增长计数，否则递增计数并 `sendRedirect`（`controller\ShortUrlController.java:51-65`，302）。`service\impl\ShortUrlCleanupTask.java:17-34` 由 `@Scheduled(cron = "0 0 * * * *")` 每小时整点调 `deleteExpired(LocalDateTime.now())`，该启动入口 `shortlink\src\main\java\com\resume\shortlink\ShortlinkApplication.java:13-19` 有 `@EnableScheduling`。`repository\ShortUrlRepository.java:70-73,82-85` 用 `access_count = access_count + 1` 原子自增、`DELETE ... WHERE expire_at < ?` 清理。**访问时验过期保障安全性，定时清扫像每小时收走过期券、释放储物柜；即使还没扫走，到期的券访问时也会被拒。**本服务没有创建短链的登录或角色校验，不能直接用于生产。

**④ 项目里怎么用的**

逻辑链 `Base62Test` 纯工具单测 → `ShortUrlServiceImpl.create` 出码 → `ShortUrlRepository` 持久化 → `ShortUrlController` 生成/统计/跳转 → `ShortUrlCleanupTask` 定时删。复用先分“可预测发号器（顺序自增可还原，但需分配器/唯一索引）”与“随机短码（无顺序、需冲突处理）”；本项目明确用随机 + 唯一索引 + 重试。新项目用 MySQL 时注意时间与时区、唯一索引、到期时间索引与多实例部署下定时任务重复触发（当前单项目无分布式锁）。`ShortUrlController.java:41-46` 的 stats 还能查询已过期短链（只读统计，不重定向）；`resolve` 过期判定用 `expireAt.isBefore(now)`，只有严格早于当前时间才在该判断中过期，恰好等于由数据库时间精度和后续几毫秒的自然推进决定，清理 SQL 则用 `< now`。

## 三、自动化测试

---

## 12. pytest + requests 接口自动化：真后端子进程、数据隔离、自写 HTML 报告

**① 一句话看懂**

把“起一个真实的选课后端 → 发真 HTTP 请求 → 断言 → 收服务器、清数据 → 生成人类能读的报告”串成可重跑的套件，而不是开一个假客户端。

**② 详细阐述**

`course-api-testing/api_tests/conftest.py:40-46` 先读 `API_BASE_URL` 和 `USE_EXTERNAL`；`USE_EXTERNAL=1` 时 pytest 以 `UsageError` 拒绝运行，并说明“会重建表不对外部服务执行”。用 `tempfile.TemporaryDirectory` 建会话隔离 SQLite 文件，设置 `COURSE_DATABASE_URL` 环境变量，让子进程继承同库。`session` 级 `base_url` fixture（60-100 行）取空闲端口，通过 `subprocess.Popen([sys.executable, "-m", "uvicorn", "course_api.main:app", ...])` 启动后端，轮询 `GET /api/courses`，超时报错并指向 `reports/uvicorn.log`，yield 后终止与等待。它是**本机真实 HTTP，不是 FastAPI TestClient**。`http` fixture（103-109 行）提供每测试一个 `requests.Session`；`_reset_db_before_each`（112-122 行）在测试进程里对同一库 `drop_all/create_all/seed_data`；`student/teacher` 用 UUID 注册全新隔离用户，`admin` 用种子账号登录（128-157 行），这样数据不会互抢。

```python
# C:\UGit\portfolio\course-api-testing\api_tests\conftest.py:43-46
    raise pytest.UsageError("本套件会重建表，禁止对外部服务执行。请取消 USE_EXTERNAL；套件自动创建临时 SQLite 和本地服务。")
# 在任何测试模块 import course_api 前绑定隔离库；子进程继承同一地址。
_test_database = tempfile.TemporaryDirectory(prefix="course-api-tests-")
os.environ["COURSE_DATABASE_URL"] = "sqlite:///" + (Path(_test_database.name) / "course.db").as_posix()
```


**③ 底层逻辑 & 怎么用**

`api_tests/client.py:11-23,26-63` 的 `ApiClient` 统一拼 URL、加 `Authorization: Bearer …`，业务测试用 `enroll()` 等不直接重复写地址；`utils/assertions.py:11-33` 对比期望/实际并附响应正文，失败更容易诊断。负面测试要断言**状态码 + 业务关键词**；如 `api_tests/test_capacity.py:41-54` 容量满 409、“容量已满”；`test_conflict.py:35-41` 时间冲突 409；“相邻不重叠”在 59-69 行应成功。`test_auth.py:23-31` 用 `@pytest.mark.parametrize` 把同一测试展开成多组参数；`test_permission.py:26-59` 区分学生、教师、管理员可/不可调用，不只测成功接口。数据库级断言 `utils/db_check.py:13-36` 能检查 `enrollments` 的行数与课程 `enrolled` 数值；`test_capacity.py:75-105` 的线程池并发选 `capacity=1` 的课时，要恰好 1 个 200、7 个 409 且库中 `enrolled==1`。类比：给真餐厅打电话订餐（真服务）、每位客人新桌（会话数据），吃后再查小票和库房（API+DB）。`api_tests/test_auth.py:82-97` 的密码哈希断言直接读手工的 `course.db`，而测试默认使用隔离库；它自己的注释也提醒仅在本地子进程模式有效，复用时要确保断言指向实际被测库。

**④ 项目里怎么用的**

报告用 pytest hooks 而非第三方模板：`conftest.py:163-211` 的 `pytest_runtest_makereport` 按 call/setup/teardown 收集结果、断言详情，去重同一 nodeid，用 `ReportCollector` 保存；`214-224` 会话结束 `render_report()`，打印路径；`api_tests/report_builder.py:20-41` 汇总 total/passed/failed/skipped，**failed 包含 failed+error**，通过率分母含 skipped；`report_builder.py:48-99` 用 `html.escape` 把内容放单文件表格，输出默认 `reports/report.html`（本次未运行测试、未逐项核对生成报告的当前数字）。`run_tests.ps1:13,19` 传 `exit $LASTEXITCODE`，避免失败脚本假绿。新项目先复用“隔离/清理/可诊断失败”结构，再接入 CI；不要把“HTTP 调了成功”当作“数据真入库”，也不要把会 drop 表的重置逻辑指向外部服务。

---

## 13. Selenium Page Object Model（POM）冒烟测试与失败截图

**① 一句话看懂**

Selenium 让浏览器替人点击、输入；POM 把“登录页的输入框/登录动作”“博客页的发布/搜索/编辑/删除”做成页面类，测试只读业务步骤和结果，不把满屏 `find_element` 散落到每条用例。

**② 详细阐述**

`course-api-testing/web_smoke/pages/base_page.py:8-22` 的 `BasePage` 存 driver，提供 `open(path)`、`page_title`、`page_source`；`pages/login_page.py:11-37` 的 `LoginPage.login` 按 `name` 查用户名/密码输入框、按 xpath 点 `/login` 的提交按钮，不做结果断言，另有 `wait_logged_in`、`wait_login_failed`。`pages/blog_page.py:8-73` 的 `BlogPage` 封装 `publish/search/click_edit/edit_and_save/click_delete`，例如 `click_delete` 点到 `href` 含 `javascript:del` 的链接，等 alert 出现、接受、等原文章从页面消失。页面类负责操作，下方测试文件示例先调用页面方法，再断言页面结果。

```python
# C:\UGit\portfolio\course-api-testing\web_smoke\pages\login_page.py:12-19
    def login(self, username, password):
        """填写表单并提交（成功与失败路径都适用：本方法不做成功断言）。"""
        self.open("/")
        self.driver.find_element("name", "username").send_keys(username)
        self.driver.find_element("name", "password").send_keys(password)

        self.driver.find_element("xpath", "//form[@action='/login']//button").click()
        return self
```


**③ 底层逻辑 & 怎么用**

`web_smoke/conftest.py:29-56` 的 `blog_server` 是 **function 级**，每个测试新起 `blog_app.py` 子进程，轮询 `127.0.0.1:8001` 后 yield，结束 terminate/kill；`reset_server_state` 用 `/logout`（59-71 行）给状态隔离兜底。`browser` fixture（74-112 行）先找 Edge，失败再 Chrome，加 headless/no-sandbox/window-size 等参数，设置 5 秒隐式等待，yield 后 `quit()`；`selenium` 缺失就 skip，不假装通过。`pytest_runtest_makereport`（115-128 行）在** call 阶段失败**时 `driver.save_screenshot` 落盘到 `web_smoke/screenshots/<case>.png`。浏览器启动失败在 fixture setup 阶段，不等同 call 失败，按源码的钩子不会走这个 call 失败截图分支。**等待要显式**：`pages/blog_page.py:13-18` 发布后等新标题，24-29 行搜索后等 URL 含 `q=`，64-72 行删除前等 alert 且处理后等标题消失；`pages/login_page.py:21-34` 同理。没有这些等待会读到旧页面，像拍张“刚按完门铃门还没开”的照片。隐式等待是查元素时最多等多久，显式等待是某个业务条件真的出现；两者组合时具体等待上限以当前 Selenium 行为为准。`tests/test_blog_smoke.py:15-19` 的 `logged_in_browser` 先登录；22-65 行覆盖登录、错误密码登录、发布、搜索、编辑、删除，断言页中能看到“已登录”“登录失败”或文章标题出现/消失。类比：页面对象是标好按钮的遥控器，测试写的是“按流程办事”，换个样式只需改遥控器里的定位。

**④ 项目里怎么用的**

可只挑核心链路的冒烟（本项目的 `web_smoke/README.md:4-6,48-56` 列了路径与断言），不要把所有数据都塞到 UI 测；功能用接口回归更快更早暴露问题，Selenium 验证浏览器和用户真的能走通。复用 POM 时坚持页面类只操作、测试类负责断言，每次新起隔离或重置 SUT，关键跳转/异步操作显式等待，失败留截图；源代码中的 xpath 用了字面量标题，用户输入含引号等特殊字符时要先参数化/转义，不能直接复制到生产测试而忽视注入风险。

> 备注：上述代码块均摘自磁盘对应行号，若长代码复用时优先按路径再核对当前源码；特别注意 Vue 的本地 Mock 成功码是 `0`，Spring 的 Result 成功码是 `200`，同步到新项目要统一协议；测试项目是另一个 FastAPI 选课被测系统，业务码与界面操作别直接套二手交易。

**小结**：涵盖 Vue 状态路由请求图表、Spring 分层鉴权异常 MyBatis、Base62 短链清理、pytest/Selenium 自动化，共 13 个知识点。

---

# 5. 大型项目工程化

> 真实生产级项目里的架构与运维实践

## 1. Koa 洋葱模型中间件执行顺序

**① 一句话看懂**

Koa 的中间件像一根葱——请求从外往里一层层穿进去，再原路一层层穿出来。`app.use()` 写的顺序，就是"包饺子"的顺序。

**② 详细阐述**

Koa 不像 Express 那样"谁先响应谁结束"，它给每个中间件一个 `next` 函数。`await next()` 之前是"进葱"代码，之后是"出葱"代码。所以**越早注册的中间件越外层**，出栈时最后执行收尾逻辑。

  本项目 `server/app.js` 的注册顺序（这就是真实的洋葱层序）：

  

```js
  // -SGGFGW/server/app.js:51-60  ← 第 1 层（最外层）：全局异常捕获
  app.use(async (ctx, next) => {
    try {
      await next()
    } catch (err) {
      ctx.status = err.status || 500
      ctx.body = { status: 'error', msg: (err.status && err.status < 500) ? err.message : '服务器内部错误', data: null }
      await AuditService.writeErrorLog(err, ctx)
      ctx.app.emit('error', err, ctx)
    }
  })
  
```


```js
  // -SGGFGW/server/app.js:167-181  ← 静态资源 → 上传鉴权 → JWT → RBAC，一层比一层窄
  app.use(KStatic(path.join(__dirname, staticPath)))

  app.use(multipartAuthorization(varifyToken, ctx => EmployeeIdentityService.require(ctx)))
  app.use(koa_jwt({
    secret: jwtSecret
  }).unless({
    path: [
      /^\/api\/v1\/web/,
      /^\/api\/v1\/admin\/login\/?$/,
      /^\/static\/upload/,
      /^\/upload\//
    ] // 仅公开官网接口免登录；员工之家接口统一先验证 JWT
  }))
  // 验证
  app.use(authorization())
  
```

  注意 `app.js:183-184` 那行注释说得很清楚：**文件上传解析器放在鉴权之后**，理由是"避免未授权请求先写入临时文件"。这就是洋葱模型带来的真实好处——顺序可以拿来当安全措施。

**③ 底层逻辑 & 怎么用**

1. 想要"所有请求都经过它"，就注册在最前面（异常捕获、CORS、日志）。
  2. 想要"只在某些请求上生效"，就靠 `unless()` 或自己 `if (...) return next()` 提前放行。
  3. 收尾类逻辑（耗时统计、临时文件清理）写在 `await next()` 之后，天然是"后进先出"。本项目 `app.js:231-238` 就是靠这个特性在请求结束后清理官网接口上传的临时文件。
  生活类比：进大楼要过"安检门→刷工卡→登记"三道关，出去时按"登记→刷工卡→安检"倒着来。`next()` 就是那道门，穿过去再原路返回。

**④ 项目里怎么用的**

在 `-SGGFGW/server/app.js` 里，这 298 行基本就是一张"洋葱层序表"：异常→CORS→日志→静态资源保护→上传鉴权→JWT→RBAC→body 解析→临时文件清理→操作审计→路由。
  新项目复用套路：先定层序（错误在最外、业务在最内），把"跨所有接口"的横切逻辑全做成中间件，别在每个 controller 里抄一遍。**排查线上问题时，从上往下读 `app.use` 的顺序，基本就能定位"为什么这个请求被拦了"。

---

## 2. Sequelize 模型关联与事务

**① 一句话看懂**

模型关联就是告诉 ORM"这两张表怎么连"，事务就是"要么全成功，要么全回滚"。

**② 详细阐述**

Sequelize 的关联写在模型定义之后，通过 `hasMany / belongsTo / belongsToMany` 声明。本项目全部集中在 `server/models/index.js` 一处，**不在各模型文件里各写一遍**：

  

```js
  // -SGGFGW/server/models/index.js:53-59
  // 角色关联
  Role.hasMany(Account, { foreignKey: 'role_id' })
  Account.belongsTo(Role, { foreignKey: 'role_id' })
  // 多对多
  MenuList.belongsToMany(Role, { through: RoleMenuList })
  Role.belongsToMany(MenuList, { through: RoleMenuList })
  Role.belongsToMany(Permission, { through: RolePermission })
  Permission.belongsToMany(Role, { through: RolePermission })
  
```

  这就是整套 RBAC 的骨架：用户→角色（一对多），角色→菜单、角色→权限（多对多，靠中间表）。

  事务用的是"托管事务"写法（回调形式，异常自动回滚），比手动 `commit/rollback` 安全：

  

```js
  // -SGGFGW/server/services/admin/noticeService.js:25-32, 44-59
  async send (data, senderId) {
    return sequelize.transaction(async transaction => {
      const targetType = data.target_type === 'specific' ? 'specific' : 'all'
      const normalRole = await AccountService.getNormalRole()
      if (!normalRole) throw new Error('系统未配置有效的员工角色')
      const accountWhere = { role_id: normalRole.id, status: 1 }
      ...
      const notif = await Notification.create({
        sender_id: senderId || null,
        title: data.title,
        ...
      }, { transaction })
      const recipients = accounts.map(account => ({
        notification_id: notif.id,
        account_id: account.id,
        is_read: 0
      }))
      if (recipients.length) {
        await NotificationRead.bulkCreate(recipients, { transaction, ignoreDuplicates: true })
      }
      return notif
    })
  }
  
```

  关键细节：**事务里每一次查询/写入都必须把 `{ transaction }` 传进去**，否则那条语句会走另一条连接、在事务之外执行，回滚时白回滚。

  项目里也有手动事务的例子（因为要在事务外做文件清理）：
  

```js
  // -SGGFGW/server/services/accountService.js:117, 146-151
  const transaction = await sequelize.transaction()
  ...
  deleted = await Account.destroy({ where: { id }, transaction })
  await transaction.commit()
  } catch (err) {
    await transaction.rollback()
    throw err
  }
  
```

  注意这里 `:153-168` 的物理文件删除是**放在事务提交之后**的——因为文件系统不参与数据库事务，先删文件再回滚就等于数据没删、文件没了。

**③ 底层逻辑 & 怎么用**

- 一对多：`A.hasMany(B)` + `B.belongsTo(A)`，两边都要写，才能双向 `include`。
  - 多对多：`belongsToMany` + `through` 中间表。
  - 事务边界要"够短"：只包真正需要原子性的写操作，别把 HTTP 请求、OSS 上传、文件 IO 包进去（本项目正是这么做的）。
  生活类比：关联像户口本（一页户主、多页成员，靠户号连起来）；事务像转账——扣钱和加钱必须同时发生，中间断电就整体撤销。

**④ 项目里怎么用的**

`models/index.js` 是"关联总表"，`services/*.js` 是"事务发生地"。想新增业务，先在这里加关联，再在 service 里用 `sequelize.transaction` 包住多次写入。
  ⚠️ 顺带一个坑：`server/config/init-models.js` 还在 `require('../models/aw_dept')` 等**已不存在的文件**，是 sequelize-auto 生成的遗留物，当前代码路径没有引用它——照抄别照抄这个。

---

## 3. JWT 鉴权 + RBAC 权限校验

**① 一句话看懂**

JWT 回答"你是谁"，RBAC（角色-权限表）回答"你能不能干这件事"。两层缺一不可。

**② 详细阐述**

第一步：登录成功后签发 token，把用户信息塞进载荷里。

  

```js
  // -SGGFGW/server/utils/utils.js:8-19
  const createToken = (userInfo, timeout = '5h') => {
    const token_info = {
      userInfo,
      ctime: new Date().getTime(), //token创建时间戳
    }
    const token = jwt.sign(token_info, jwtSecret, { expiresIn: timeout }) // 生成token
    return token
  }
  
```

  登录接口把角色名放进 token（`auth.js:190-202`）：
  

```js
  // -SGGFGW/server/controllers/auth.js:190-202
  const userInfo = {
    id: account.id,
    roles: roleName,
    name: account.name || account.username,
    username: account.username,
    avatar: account.avatar,
  }
  const flag = await verifyPwd(password, encryPwd)
  if (flag) {
    await AccountService.updateLastLogin(account.id)
    const tokenExpires = await getTokenExpiresSeconds()
    const token = createToken(userInfo, tokenExpires)
  
```

  第二步：中间件 `authorization()` 做真正的 RBAC——**不是只看 token 里写的角色，而是回库核对**：

  

```js
  // -SGGFGW/server/middleware/authorization.js:63-81
  const result = await RolesService.getRolePermission(roleName)
  const permissionApi = []
  for (let i = 0; i < result.length; i++) {
    const tmp = {
      // 拼接api路径
      path: '/api/v1/admin' + result[i].path,
      method: result[i].method
    }
    permissionApi.push(tmp)
  }
  const res = permissionApi.filter(item => {
    return matchesPermissionPath(item.path, ctx.path) && item.method.toUpperCase() === ctx.request.method.toUpperCase()
  })
  if (res.length === 0) {
    rejectUnauthorized(ctx, '您的账户没有该访问权限！')
    return
  }
  
```

  路径匹配支持 `:id` 这种占位（`authorization.js:12-18`），所以 `/log/error/:id/resolve` 这种权限能匹配到真实的 `/log/error/12/resolve`。
  权限数据来源（`rolesService.js:82-119`）：角色表 `aw_role` → `aw_role_permissions`（中间表）→ `aw_permissions`（带 path + method）。

**③ 底层逻辑 & 怎么用**

- **JWT 只证明身份，不能当权限用**。本项目做对的地方：`authorization.js:51-62` 会回库查账户状态、角色状态，还比对"token 里的角色名"和"库里当前角色名"是否一致——角色被改了，旧 token 立刻失效。
  - 密码用 bcrypt（`utils.js:34-45`，`saltRounds = 10`），不可逆；比对用 `bcrypt.compare`。
  - 防爆破：`auth.js:69-104` 用内存 Map 记录 `[IP, 用户名]` 失败次数，超限锁定；管理员和普通用户用不同配置。
  生活类比：JWT 是"门禁卡"（证明你是这栋楼的人），RBAC 是"每个房间门口的门牌权限表"（证明你能进 302 但进不了财务室）。

**④ 项目里怎么用的**

`server/utils/utils.js` 签发/校验，`server/middleware/authorization.js` 做接口级鉴权，`server/controllers/admin/role/routesController.js` 做菜单级鉴权，`admin/src/permission.js` 做前端路由级鉴权——**四层同一份权限表**。
  新项目复用：权限表设计成 `(path, method, description, state)`，鉴权中间件统一"取角色→查权限→正则匹配"，前端只负责"藏起来"，后端必须真的拦。

---

## 4. 统一响应格式与全局错误处理

**① 一句话看懂**

所有接口吐出同一种"信封"，所有异常在一个地方兜底记录——前端只写一次解析逻辑，运维只去一个页面看错误。

**② 详细阐述**

全局异常处理放在洋葱最外层（`app.js:51-60`，见知识点 1），核心是"业务异常给原文、系统异常给兜底文案"，同时落库：

  

```js
  // -SGGFGW/server/services/auditService.js:106-119
  async writeErrorLog (err, ctx = null) {
    try {
      return await ErrorLog.create({
        message: String((err && err.message) || '未知错误').slice(0, 1000),
        stack: err && err.stack ? String(err.stack).slice(0, 10000) : null,
        url: ctx ? String(ctx.url || '').slice(0, 500) : '',
        method: ctx ? String(ctx.method || '') : '',
        ip: ctx ? getClientIp(ctx) : ''
      })
    } catch (writeErr) {
      console.error('writeErrorLog failed:', writeErr.message)
      return null
    }
  }
  
```

  注意 `writeErrorLog` 自己 catch 住自己——**记日志的函数绝不能因为记不下来而把原错误吞掉/顶掉**。

  操作日志也是中间件统一做（`app.js:255-285`），并且对敏感字段脱敏：
  

```js
  // -SGGFGW/server/app.js:241-254
  const SENSITIVE_FIELDS = ['password', 'oldPassword', 'newPassword', 'confirmPassword', 'initial_password', 'accessKeyId', 'accessKeySecret']
  // 配置键对应的值整体视为敏感（如 oss_config 内含 AccessKey Secret），不落操作日志
  const SENSITIVE_CONFIG_KEYS = ['oss_config']
  const sanitizeBody = (body) => {
    if (!body || typeof body !== 'object') return body
    const clone = { ...body }
    SENSITIVE_FIELDS.forEach(key => {
      if (key in clone) clone[key] = '***'
    })
    ...
  }
  
```

  ⚠️ **诚实提醒**：这个项目的响应格式并不完全统一。登录成功是 `{ status: 200, msg, data }`（`auth.js:205-214`），鉴权失败是 `{ code: 401, msg }`（`authorization.js:20-23`），全局异常是 `{ status: 'error', msg, data: null }`（`app.js:56`）。前端 `admin/src/utils/request.js:59` 得同时兼容 `status` 和 `code` 两套字段。这是历史演进留下的真实状况，学的时候要看清"理想"和"现状"的差距。

**③ 底层逻辑 & 怎么用**

一个好信封只需 4 个字段：`{ code, message, data, request_id }`。HTTP 状态码表达"大类"（401/403/500），业务 `code` 表达"具体原因"。
  生活类比：快递单。外层箱子（HTTP 状态码）告诉你"送到了/退回了"，里面那张单子（业务 code）才写着"为什么退回、找谁"。

**④ 项目里怎么用的**

`-SGGFGW` 用 `server/services/auditService.js` 统一写三类日志（登录日志/操作日志/异常日志），后台对应三个页面（`admin/src/views/system/errorLog.vue` 等），并且异常日志有"标记已处理"闭环（`auditService.js:139-148`）。
  新项目复用：建三张日志表 + 一个 `writeXxxLog` 服务 + 一个全局异常中间件，就能拥有"出问题能查、查到了能关"的能力。对照参考 `SQ_liaowang` 的 `app/core/errors.py`（知识点 9）——那套更规范。

---

## 5. 增量数据库迁移脚本的组织

**① 一句话看懂**

数据库改结构不能靠"我本地手动 ALTER 一下"，要写成一串**可重复执行**的 SQL 脚本，按固定顺序跑。

**② 详细阐述**

本项目把迁移拆成"基础数据 + 一串增量脚本"，由一个执行器按顺序喂给 `mysql` 客户端：

  

```js
  // -SGGFGW/server/init/init_all.js:33-34, 74-74
  const baseFiles = ['initial_data.sql']
  const extFiles = [
    'new_tables.sql',
    'alter_cert_account_nullable.sql',
    'permission_menu_seed.sql',
    ...
  ]
  const files = withBase ? [...baseFiles, ...extFiles] : extFiles
  
```

  顺序有讲究（`init_all.js:61-66` 的注释）：**用自增 id 登记权限的脚本必须排在所有"固定 id"脚本之后**，否则 id 互相占用。`init_all.js:88` 还会剥掉脚本里的 `USE` 语句，强制落到 `--db` 指定的库，避免"跑到了别的库"。

  每个增量脚本必须是幂等的。加列用 `information_schema` 判断 + `PREPARE` 动态执行：
  

```sql
  -- -SGGFGW/server/init/stage11_alert_handling.sql:3-14
  SET @handled_status_exists = (
    SELECT COUNT(*) FROM information_schema.COLUMNS
    WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'aw_error_logs' AND COLUMN_NAME = 'handled_status'
  );
  SET @handled_status_sql = IF(
    @handled_status_exists = 0,
    'ALTER TABLE `aw_error_logs` ADD COLUMN `handled_status` TINYINT NOT NULL DEFAULT 0 COMMENT ''0=未处理 / 1=已处理'' AFTER `ip`',
    'SELECT 1'
  );
  PREPARE handled_status_stmt FROM @handled_status_sql;
  EXECUTE handled_status_stmt;
  DEALLOCATE PREPARE handled_status_stmt;
  
```

  插权限用 `INSERT ... SELECT ... WHERE NOT EXISTS`（`:55-61`），保证重复跑不会插出重复权限。

  ⚠️ **为什么不能只靠 ORM 自动建表**：`server/init/README.md:79-80` 明说 —— 启动时 `models/index.js:93` 执行 `sequelize.sync()`（非 force），"能补缺表，但**不会补列/改列**，字段变更必须靠上面的 `alter_*.sql`"。这是很多小白最容易踩的坑。

**③ 底层逻辑 & 怎么用**

迁移脚本三条铁律：① 幂等（重复跑不报错、不重复）；② 只前进不改历史脚本（改了历史，别人的库状态就和你不一样了）；③ 顺序固定且有编号（本项目用 `stage6 / stage7 / stage13` 这种前缀）。
  生活类比：像装修的施工单——第 1 单砸墙、第 2 单改水电、第 3 单刷漆，每单都必须能在"已经砸过墙的房子"上重复执行而不出错。

**④ 项目里怎么用的**

`server/init/README.md` 是完整脚本清单（36 条）和顺序说明；`init_all.js` 是执行器；`stage11_*.sql` 是幂等写法范本。
  新项目复用：`db/init/` 下放 `001_base.sql`、`002_alter_xxx.sql`…，配一个 `migrate.js` 顺序执行；或者直接上 Alembic / Knex / Flyway。关键不在工具，而在"脚本必须可重复执行"。

---

## 6. Docker Compose + Nginx 同域部署

**① 一句话看懂**

三个容器（MySQL / Koa / Nginx 静态站）一键起；前端和 API 挂在同一个域名下，前端请求 `/api/...` 时不用跨域。

**② 详细阐述**

Compose 定义三个服务（`-SGGFGW/docker-compose.yml:1-39`）：`db`（mysql:5.7，数据目录挂出来，`server/init` 挂进 `docker-entrypoint-initdb.d` 自动初始化）、`backend`（`build: ./server`，读 `server/.env`）、`frontend`（`build: .`，暴露 8080/8081）。

  前端镜像是多阶段构建：先在 node 里把 admin + web 都 `npm run build`，再把产物拷进 nginx：
  

```dockerfile
  # -SGGFGW/Dockerfile:20-24
  FROM nginx

  COPY ./nginx.conf /etc/nginx/conf.d/default.conf
  COPY --from=build /app/admin/dist /usr/share/nginx/html/admin
  COPY --from=build /app/web/dist /usr/share/nginx/html/web
  
```

  ⚠️ **注意**：仓库里那个 `nginx.conf` 只管静态页，**没有 `/api` 反代**（`DEPLOY.md:298` 自己也承认了这个缺陷）。真正能跑通的同域配置在 `deploy/` 里：

  

```nginx
  # -SGGFGW/deploy/nginx-same-domain.example.conf:50-53, 66-73
  location ^~ /admin/ {
      alias /www/wwwroot/-SGGFGW/admin/dist/;          # 【占位】admin/dist 实际路径
      try_files $uri $uri/ /admin/index.html;
  }
  ...
  location ~ ^/(api|defaults|reference|upload|banner|gallery|partner)/ {
      proxy_pass http://127.0.0.1:3000;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      client_max_body_size 50m;          # 上传体积上限，按需调整
  }
  
```

  三个真踩过的坑（配置里都写了注释）：
  1. 后台必须用 `location ^~ /admin/`，因为 `^~` 优先于正则 location；写成普通 `location /admin/`，后台的 hash 静态资源会先被官网那条正则命中，去 `web/dist/admin/static/...` 找 → 404 → 白屏（`:46-53`）。
  2. `index.html` 必须 `no-cache`，带 hash 的 js/css 才能长缓存 30 天（`:28-36`）。
  3. 上传要放 `client_max_body_size`，否则大文件直接 413。
  还有 `TRUST_PROXY=1` 这个开关（`app.js:45-48` + `.env.example:4-5`）：只有后端端口不直接对公网、只被 Nginx 反代时才开，否则客户端能伪造 `X-Forwarded-For`。

**③ 底层逻辑 & 怎么用**

"同域部署"的收益：① 不产生跨域预检，省一次 RTT；② Cookie/凭证天然可用；③ 前端 `baseURL` 可以写相对路径 `/api`，换域名不用改代码。
  生活类比：同域 = 同一个商场里开两家店（隔壁门），跨域 = 隔着马路，每次进出都要"过安检（预检请求）+ 出示通行证（CORS 头）"。

**④ 项目里怎么用的**

`web/.env.production:3` 写 `VUE_APP_BASEURL = "/api/v1"`，`admin/.env.production:5` 写 `VUE_APP_BASE_API = '/api/v1'` —— 因为同域，所以都是相对路径。开发期靠 `admin/vue.config.js:40-69` 的 devServer proxy 模拟同样的效果。
  新项目复用：先定"同域还是分域"，同域就"Nginx 静态 + 反代 /api"，前端 baseURL 全写相对路径，环境变量里只留前缀不留域名。

---

## 7. Vue2 + Element UI 后台的权限菜单与路由守卫

**① 一句话看懂**

后台的菜单不是写死的，是登录后向后端要"你有哪些菜单"，前端再把路由动态拼出来——不同角色看到的后台长得不一样。

**② 详细阐述**

三步走。第一步，路由守卫拦住未登录用户，并检查"角色信息拿到了没"：

  

```js
  // -SGGFGW/admin/src/permission.js:20-50
  const hasToken = getToken()

  if (hasToken) {
    if (to.path === '/login') {
      next({ path: '/' })
      NProgress.done()
    } else {
      const hasRoles = store.getters.roles && store.getters.roles.length > 0
      if (hasRoles) {
        next()
      } else {
        try {
          const { roles } = await store.dispatch('user/getInfo')
          const newRoles = JSON.stringify(roles)
          const rolesArr = JSON.parse(newRoles)
          // 根据角色生成可访问的路由
          const accessRoutes = await store.dispatch('permission/generateRoutes', rolesArr)
          // 动态添加可访问的路由
          router.addRoutes(accessRoutes)
          next({ ...to, replace: true })
        } catch (error) {
          await store.dispatch('user/resetToken')
          Message.error({ message: error || 'Has Error' })
          next(`/login?redirect=${to.path}`)
  
```

  `next({ ...to, replace: true })` 是官方 hack：`addRoutes` 之后必须重新走一遍导航，否则当前这次会 404。

  第二步，`generateRoutes` 向后端要菜单，并和后端返回的 `meta.roles` 合并：
  

```js
  // -SGGFGW/admin/src/store/modules/permission.js:96-108
  let PermissionRouters = await getAsyncRoutes().then(res => {
    const data = res.data.data.asyncRoutes
    PermissionRouters = makePermissionRouters(
      data,
      cloneRoutesPreservingComponents(asyncRoutes)
    )
    return PermissionRouters
  })
  return new Promise(resolve => {
    const accessedRoutes = filterAsyncRoutes(PermissionRouters, roles)
    commit('SET_ROUTES', accessedRoutes)
    resolve(accessedRoutes)
  })
  
```

  第三步，后端按"角色→菜单"查出菜单列表（`server/controllers/admin/role/routesController.js:33-43`），拼成 `{path, name, meta:{title, icon, roles}}` 返回。前端 `filterAsyncRoutes`（`permission.js:63-80`）用 `meta.roles` 过滤，`hasPermission`（`:10-25`）的规则很细：**没有 `meta` 或没有 `meta.roles` → 放行；`meta.roles` 是非空数组 → 比对角色；`meta.roles` 是空数组 `[]` → 拒绝**（表示"这个路由没分配给你"）。

**③ 底层逻辑 & 怎么用**

- 菜单只负责"看不见"，**安全必须靠后端**。本项目的后端 `authorization.js` 就是那道真闸门——即使有人手动拼 URL，接口照样 401/403。
  - `admin/src/router/index.js` 里 `asyncRoutes` 的每条路由都带 `meta.roles`（如 `:456` `roles: ['管理员']`），这些值是**中文角色名**，必须和数据库 `aw_role.name` 一致（`permission.js:107` 的注释专门写了这个坑：以前硬编码 `'admin'`，但库里是中文"管理员"，永远不匹配）。
  - 退出登录要 `resetRouter()`（`store/modules/user.js:110-112`），否则上一个账号的动态路由会残留。
  生活类比：动态路由 = 进酒店时前台按你的房卡类型给你一把钥匙串，退房时收回；房间门本身还有一道电子锁（后端鉴权）。

**④ 项目里怎么用的**

前端 `admin/src/permission.js`（守卫）+ `store/modules/permission.js`（生成路由）+ `utils/request.js:15-31`（每个请求自动带 `Authorization: Bearer xxx`）；后端 `routesController.js`（发菜单）+ `authorization.js`（拦接口）。
  新项目复用：**同一份权限表同时喂前端菜单和后端接口**，绝不各维护一套；角色标识统一用英文 code，别用中文名当 key。

---

## 第二部分：`SQ_liaowang/backend` 双擎数智瞭望系统（FastAPI + SQLAlchemy 2.0）

---

## 8. FastAPI 分层架构（core / models / api / services 分离）

**① 一句话看懂**

一个请求从"路由"进来，只在路由里做参数校验和鉴权，真正的业务逻辑全在 `services/`，公共能力全在 `core/`——分层就是"每个人只干一件事"。

**② 详细阐述**

目录职责（`README.md:19-42` 有完整说明）：
  - `app/core/`：配置、错误码、统一响应、鉴权依赖、日志、request_id —— 全员共用，不许各建一套。
  - `app/models/`：只声明 ORM 字段，**不含业务逻辑**。
  - `app/schemas/`：请求/响应契约（Pydantic）。
  - `app/api/v1/endpoints/`：**只做路由声明和参数校验**。
  - `app/services/`：真正的业务。

  入口 `app/main.py` 用工厂函数创建应用，把所有路由挂上去：
  

```python
  # -SQ_liaowang/backend/app/main.py:22-29, 56-62
  def create_app(database_url=None, jwt_secret=None):
      signing_key = jwt_secret or settings.JWT_SECRET_KEY
      if not signing_key or len(signing_key) < 32:
          raise RuntimeError('请在backend/.env设置至少32字符的私有JWT_SECRET_KEY')
      if database_url is None:
          engine, session_factory = database.engine, database.SessionLocal
      else:
          engine, session_factory = database.create_database_engine(database_url)
      ...
      app = FastAPI(title=settings.APP_NAME, version='v1.0', docs_url=None,
                    lifespan=lifespan, default_response_class=JSONResponse)
      app.state.engine, app.state.session_factory = engine, session_factory
      app.state.jwt_secret = signing_key
      install_member1(app)
      # 注册与登录保持公开；其余认证接口在端点自身校验会话。
      app.include_router(auth.router, prefix=settings.API_V1_PREFIX)
  
```

  注意 `:71-73`：业务路由统一挂 `Depends(get_current_user)` 作为**路由级依赖**，等于"整个模块默认都要登录"，登录接口则单独挂在前面。这种"默认拒绝、显式开放"的写法比"每个接口记得加鉴权"安全得多。

  端点层的干净程度可以看 `track.py`：
  

```python
  # -SQ_liaowang/backend/app/api/v1/endpoints/track.py:21-25
  # ------------------------------------------------------------------ TRACK-01 入队 ★
  @router.post("/track/checkpoints/enqueue", summary="TRACK-01 检查点入队")
  def enqueue(user: UserDep, body: EnqueueIn, db: DbSession):
      owned_work(db, body.work_id, user.user_id)
      return ok(svc.enqueue(db, body))
  
```

  四行：声明路由 → 校验归属 → 调 service → 套统一信封。业务细节一行都没在这儿。

**③ 底层逻辑 & 怎么用**

分层的目的不是"好看"，是**改需求时只改一层**。改字段校验改 schema，改业务规则改 service，改错误码改 core，改路由改 endpoints。
  生活类比：餐厅。`endpoints` 是点菜员（记单、传话），`services` 是厨房（真做菜），`models` 是仓库（食材台账），`core` 是店规（营业时间、收款规则、出错了找谁）。

**④ 项目里怎么用的**

本项目还做了个值得学的事：`app/main.py:99-100` 在模块末尾 `setup_logging()` 再 `app = create_app()`，同时 `create_app` 支持传参（`database_url` / `jwt_secret`），所以**测试可以造一个独立的应用实例和 SQLite 库**，不用碰生产配置。
  新项目复用：入口写成 `create_app()` 工厂 + 模块级 `app`；`core` 先立起来（config/errors/response/deps 四件套），再往里长业务。

---

## 9. SQLAlchemy 2.0 会话与事务边界

**① 一句话看懂**

SQLAlchemy 里"会话（Session）"是数据库对话的窗口，"事务边界"决定哪些写操作捆在一起。**边界划错了，轻则数据不一致，重则锁表。

**② 详细阐述**

⚠️ **先纠正一个常见误解**：本项目用的是 **SQLAlchemy 2.0 的同步 API**，不是异步。全库搜 `create_async_engine` / `AsyncSession` **没有任何命中**，`db/session.py` 只有 `create_engine` 和 `sessionmaker`：

  

```python
  # -SQ_liaowang/backend/app/db/session.py:10-26
  def create_database_engine(url):
      if str(url).startswith('sqlite'):
          engine = create_engine(url, connect_args={'check_same_thread': False}, poolclass=StaticPool)
      else:
          engine = create_engine(url, pool_pre_ping=True)
      return engine, sessionmaker(bind=engine, expire_on_commit=False)

  engine, _session_factory = create_database_engine(settings.DATABASE_URL)

  def SessionLocal():
      return _session_factory()

  def get_db(request: Request):
      with request.app.state.session_factory() as db:
          yield db
  
```

  这里有两个很值得学的细节：
  - `pool_pre_ping=True`：每次从池里取连接先 ping 一下，解决"MySQL 8 小时超时把连接断了，程序拿到死连接"的经典问题。
  - `expire_on_commit=False`：commit 之后对象属性不过期，接口返回时不会因为会话关闭而触发"DetachedInstanceError"。

  会话从依赖注入进来，生命周期由 FastAPI 管；**事务边界则由 service 里的 `commit()` 决定**：

  

```python
  # -SQ_liaowang/backend/app/services/work_track_service.py:313-325, 349-354
  def register_work(db: Session, body) -> Dict[str, Any]:
      """BV 非法 → 6001；重复登记 → 合并回带已有 work_id，不新建（M-11）。"""
      if not BV_RE.match(body.bv_id or ""):
          raise fail(BizCode.BV_INVALID, "BV 号格式非法：%s" % body.bv_id)
      if body.work_source not in ("MANUAL", "AUTO_DISCOVERED"):
          raise fail(BizCode.PARAM_INVALID, "work_source 取值非法：%s" % body.work_source)

      ex = db.query(OwnWork).filter(OwnWork.bvid == body.bv_id,
                                    OwnWork.registered_by == body.owner_id).first()
      if ex:
          out = _work_out(ex, db)
          out["is_merged"] = True
          return out
      ...
      db.add(w)
      db.commit()
  
```

  这就是本项目的主流事务模式：**"一个 service 函数 = 一个事务"，函数内 `commit()`，抛异常则由依赖注入的 `with ... as db` 退出时自动回滚**。多表写入（如 `attach_topic` 里 `db.flush()` 拿到 id 再写关联）靠 `flush` 而非 `commit` 分段，`:301` 就是 `db.flush()`。

  公共列与时间口径统一在基类里：
  

```python
  # -SQ_liaowang/backend/app/db/base.py:30-46
  class CommonMixin:
      """主键与时间戳公共列。

      时间统一按 1.7：全库存 UTC（DB_STORE_TZ=UTC），接口输出转 +08:00。
      """
      id: Mapped[int] = mapped_column(
          BigInteger().with_variant(Integer, "sqlite"), primary_key=True, autoincrement=True
      )
      created_at: Mapped[datetime] = mapped_column(
          DateTime(timezone=True), default=lambda: datetime.now(timezone.utc), nullable=False
      )
      updated_at: Mapped[datetime] = mapped_column(
          DateTime(timezone=True),
          default=lambda: datetime.now(timezone.utc),
          onupdate=lambda: datetime.now(timezone.utc),
          nullable=False,
      )
  
```

  `with_variant(Integer, "sqlite")` 让同一套模型能跑 MySQL（BigInteger）和 SQLite（只能用 INTEGER 做自增主键）——这是"本地冒烟用 SQLite"能成立的关键。

**③ 底层逻辑 & 怎么用**

- **事务边界尽量短**：只在"必须原子"的几次写之间开事务；不要跨 HTTP 调用、跨文件 IO。
  - **同步还是异步**：本项目全是同步 `def` 端点，FastAPI 会把它们丢到线程池跑，性能足够；真正需要高并发 IO 时才换 `AsyncSession`（那就得改 `create_async_engine`、`async def get_db`、`await db.execute`）。**别为了"看起来先进"把同步代码硬改成异步，那是最常见的性能事故来源。**
  - `flush()` vs `commit()`：`flush` 只把 SQL 发出去拿回自增 id，事务还没提交；`commit` 才是真正落盘。
  生活类比：`Session` 是购物车，`flush` 是"先把东西扫进袋子拿到小票号"，`commit` 是"结账走人"。中途反悔（异常）就整车退回去（rollback）。

**④ 项目里怎么用的**

`app/db/session.py` 给引擎和会话，`app/db/base.py` 给公共列，`app/core/deps.py:29` 的 `DbSession = Annotated[Session, Depends(get_db)]` 把会话注入到每个端点。
  新项目复用：照这个三段式（engine → sessionmaker → get_db 依赖），加 `pool_pre_ping` + `expire_on_commit=False`；service 层自己 `commit`，端点层不碰事务。

---

## 10. 定时任务与数据采集管道（采集 → 清洗 → 入库 → 告警）

**① 一句话看懂**

一条"采集 B 站数据 → 清洗去重 → 入 MySQL → 算质量 → 判预警"的流水线，由命令行脚本分步执行。

**② 详细阐述**

⚠️ **必须说清楚的事实**：`requirements.txt:16` 写着 `APScheduler>=3.10`，但**全代码库没有任何 `add_job` / `BackgroundScheduler` 调用**。真实调度方式是：**手动一天跑一次的命令行脚本** + 两个 CLI 工具。`app/tasks/scheduler.py:3-9` 的 docstring 自己就写明了：

  

```
  """检查点调度挂载点（成员2 / TRACK）。
  框架 README：`app/tasks/scheduler.py` 是「2/6/24h 检查点调度挂载点」。
  本系统采集为**手动一天一次**（pipeline/scripts/run_daily.bat），所以这里不是常驻定时器，
  而是给调度/运维用的三件事：
    1. sync_from_snapshots()：把已采到的快照回填到检查点（PLANNED → EXECUTED）；
    2. mark_missed()：计划时间已过且没有快照的，标记 MISSED —— **错过检查点不得当作跑输**；
    3. due_list()：列出下一次手动执行该采哪些检查点（给 run_daily.bat 用）。
  
```

  （文件 `-SQ_liaowang/backend/app/tasks/scheduler.py:1-9`）

  **管道第 1 步：决定今天采谁**（`pipeline/scheduler/track_scheduler.py`）：
  

```python
  # -SQ_liaowang/backend/pipeline/scheduler/track_scheduler.py:36-53
  def due_tasks(session, now=None):
      """今天该采的任务：活跃、没追完、距上次快照 >= 20 小时。

      门槛取 20 小时而不是 24：每天手跑的时间会差十几分钟，写死 24h 容易错过；
      20h 保证一天一次必然命中，同一天手滑跑两次也不会重复采。
      """
      now = now or time.time()
      gap = config.TRACK_MIN_GAP_H * 3600
      out = []
      tasks = session.query(TrackTask).filter(
          TrackTask.status == "active",
          TrackTask.stage < TrackTask.max_stage).all()
      for t in tasks:
          last = t.last_snap_ts or t.found_ts
          if now - last < gap:
              continue
          out.append((t, config.TRACK_STAGES[t.stage]))
      return out
  
```

  **管道第 2 步：入库**（`pipeline/etl/importer.py`）。核心是"按天覆盖，重跑幂等"：
  

```python
  # -SQ_liaowang/backend/pipeline/etl/importer.py:59-69
  def clear_day(session, day):
      """清掉某一天已入库的数据，保证重跑幂等。"""
      tables = {
          SearchResult: "collect_date", VideoStat: "collect_date",
          VideoTag: "collect_date", Comment: "collect_date",
          UpStat: "collect_date", NewlistRaw: "collect_date",
          TrackSnapshot: "collect_date", DqIssue: "collect_date",
      }
      for model, col in tables.items():
          session.query(model).filter(getattr(model, col) == day).delete()
      session.commit()
  
```

  **管道第 3 步：清洗**（`pipeline/etl/dedup.py`）——真实踩过的三条规则：
  

```python
  # -SQ_liaowang/backend/pipeline/etl/dedup.py:16-22
  def clean_title(t):
      """剥 HTML 标签、反转义、压空白。B站搜索结果自带 <em class="keyword">。"""
      if not t:
          return ""
      s = _EM.sub("", t)
      s = html.unescape(s)
      return _SPACE.sub(" ", s).strip()
  
```

  **管道第 4 步：质量判定**（`pipeline/etl/quality.py:23-40`）——**"采不到就写 NULL，绝不填 0"**，这是全项目反复强调的口径：
  

```python
  # -SQ_liaowang/backend/pipeline/etl/quality.py:23-40
  def judge(stat):
      """判定一条统计记录的质量。
      ...
        complete : 七个字段全在
        partial  : 核心字段（播放/点赞/评论）在，其余有缺
        failed   : 核心字段全缺，等于这条没采到
      """
      if not stat:
          return "failed", ",".join(config.STAT_FIELDS)
      missing = [k for k in config.STAT_FIELDS if stat.get(k) is None]
      if not missing:
          return "complete", ""
      core_missing = [k for k in config.CORE_FIELDS if stat.get(k) is None]
      if len(core_missing) == len(config.CORE_FIELDS):
          return "failed", ",".join(missing)
      return "partial", ",".join(missing)
  
```

  **管道第 5 步：告警**（`pipeline/scheduler/alerts.py`）。最值得学的是它的"判据分层"：
  

```python
  # -SQ_liaowang/backend/pipeline/scheduler/alerts.py:79-98
  # 1) 采集失败 —— 不算跑输
  if snap.quality_status == "failed" or snap.view is None:
      return Alert(aid=aid, alert_type="underperform", stage=snap.stage,
                   reason_code="COLLECT_FAILED", status="ignored",
                   ...
                   message="该观测点采集失败，未产生判定（故障不等于跑输）",
                   created_at=datetime.datetime.now())

  # 2) 错过检查点 —— 真实年龄偏离目标太多，数据不可比，不算跑输
  if snap.target_stage_h and snap.age_h is not None:
      dev = abs(snap.age_h - (snap.target_stage_h + (t.pubdate and 0 or 0)))
      if snap.stage > 0 and dev > MISS_TOLERANCE_H:
          return Alert(aid=aid, alert_type="underperform", stage=snap.stage,
                       reason_code="MISSED_CHECKPOINT", status="ignored",
                       ...
                       message="实际采集年龄 %.1fh 偏离目标 %dh 超过 %dh，数据不可比，未判定"
  
```

  文件头（`:4-6`）写得很硬："**样本不足 / 采集失败 / 错过检查点 都不算跑输。** 把这三种情况判成'跑输'，等于用系统故障去冤枉编辑。" 只有 `TRUE_UNDERPERFORM` 才 `status="open"`（`:118-125`）。

**③ 底层逻辑 & 怎么用**

管道设计的三条通用经验：
  1. **分步可重跑**：每一步都能单独执行、单独重跑（`plan / sync / status / eval` 各自独立），出问题只重跑一段。
  2. **先写原始数据再算**：采集器落 JSONL（`data/raw/<date>/*.jsonl`），入库脚本再读 JSONL。采集挂了不影响已有数据，入库重跑也不重采。
  3. **"判不出来"必须能表达**：宁可输出 `SAMPLE_INSUFFICIENT`，也不能硬给一个数字。
  生活类比：像工厂质检线——先照单收货（采集）、再挑次品（清洗）、再入库贴码（入库）、最后按合格率决定要不要报警（告警）。**机器坏了就写"设备故障"，绝不能记成"产品不合格"。

**④ 项目里怎么用的**

`pipeline/` 是完整实现（`collectors/` 采集、`etl/` 清洗入库、`scheduler/` 计划与告警），`app/tasks/scheduler.py` 是"检查点状态机"（PLANNED / EXECUTED / MISSED / RETRYING）。
  新项目复用：照 `pipeline/config.py:47-49` 那样把"观测点、最小间隔、最大天数"做成常量集中管理；真要上定时器，再装 APScheduler 写 `BackgroundScheduler().add_job(..., 'cron', hour=8)`，**别把"装了库"当成"用了库"**。

---

## 11. 日志与请求上下文（request_id 全链路追踪）

**① 一句话看懂**

给每个请求发一个唯一编号 `request_id`，让这一请求打出的所有日志、返回给前端的错误、数据库里的记录都能对上号。

**② 详细阐述**

用 `contextvars` 存 request_id，好处是**不用一层层传参**，任何地方都能取到：
  

```python
  # -SQ_liaowang/backend/app/core/request_context.py:1-20
  """请求上下文：request_id 全链路透传（1.3 / 1.10）。"""

  from contextvars import ContextVar
  from uuid import uuid4
  from app.member1.responses import request_id as _request_id

  _user_id: ContextVar[int] = ContextVar("user_id", default=0)

  def new_request_id() -> str:
      return str(uuid4())

  def set_request_id(value: str) -> None:
      _request_id.set(value)

  def get_request_id() -> str:
      return _request_id.get() or new_request_id()
  
```

  中间件负责生成、回写响应头、统计耗时：
  

```python
  # -SQ_liaowang/backend/app/core/middleware.py:17-30
  async def dispatch(self, request: Request, call_next):
      rid = request.headers.get("X-Request-Id") or new_request_id()
      set_request_id(rid)
      start = time.perf_counter()
      try:
          response = await call_next(request)
      except Exception:
          logger.exception("unhandled error")
          raise
      cost_ms = int((time.perf_counter() - start) * 1000)
      response.headers["X-Request-Id"] = rid
      response.headers["X-Response-Time"] = f"{cost_ms}ms"
      logger.info("%s %s -> %s (%dms)", request.method, request.url.path, response.status_code, cost_ms)
      return response
  
```

  日志格式器自动把 request_id 塞进每条日志，**业务代码一行都不用写**：
  

```python
  # -SQ_liaowang/backend/app/core/logging.py:38-43
  class _RequestIdFormatter(logging.Formatter):
      def format(self, record: logging.LogRecord) -> str:
          from app.core.request_context import get_request_id
          if not hasattr(record, "request_id"):
              record.request_id = get_request_id()
          return super().format(record)
  
```

  还有一条安全细节：**日志必须脱敏**（`logging.py:28-35`），因为 uvicorn 的 WebSocket 握手日志会把 `?token=xxx` 打进日志：
  

```python
  # -SQ_liaowang/backend/app/core/logging.py:29-35
  def filter(self, record):
      # Uvicorn's WebSocket acceptance log includes the token query parameter.
      message = record.getMessage()
      message = re.sub(r'(?i)([?&](?:token|access_token)=)[^&\s\x22\x27]+', r'\1[REDACTED]', message)
      message = re.sub(r'(?i)(Bearer\s+)[A-Za-z0-9._~-]+', r'\1[REDACTED]', message)
      record.msg, record.args = message, ()
      return True
  
```

  并且统一信封里也带 `request_id`（`app/core/response.py:120-128`），所以用户报错时截个图，你就能凭这个 id 在日志里精准捞到那一条。

**③ 底层逻辑 & 怎么用**

- 前端/网关传 `X-Request-Id` 就沿用（本项目 `middleware.py:18` 就是这么做的），没传才自己生成 —— 这样跨服务调用能串成一条链。
  - `contextvars` 是异步/多线程安全的"隐式全局变量"，比传参优雅，比真全局变量安全。
  生活类比：像快递单号。你不需要知道包裹在哪个中转站，只要报单号，客服就能把全程轨迹调出来。

**④ 项目里怎么用的**

`core/request_context.py`（存）+ `core/middleware.py`（生成/回写）+ `core/logging.py`（格式化/脱敏）+ `core/response.py`（响应里带上）。
  新项目复用：四件套照抄即可；再加一条铁律——**日志里绝不出现密码、token、API Key**，用 filter 兜底而不是靠人自觉。

---

## 12. 配置管理（多环境、敏感信息加密）

**① 一句话看懂**

配置分两处放——"启动前就知道的"放 `.env`（如数据库地址、JWT 密钥），"运行时才定、还要在后台改的"放数据库；敏感值一律加密存储、接口不回明文。

**② 详细阐述**

第一部分：`pydantic-settings` 统一收口，类型和默认值都写在代码里，值从 `.env` 来：
  

```python
  # -SQ_liaowang/backend/app/core/config.py:12-19, 32-35
  class Settings(BaseSettings):
      model_config = SettingsConfigDict(env_file=Path(__file__).resolve().parents[2] / '.env',
                                       env_file_encoding="utf-8", extra="ignore")

      APP_ENV: str = "dev"
      APP_NAME: str = "双擎数智瞭望系统"
      API_V1_PREFIX: str = "/api/v1"
      DEBUG: bool = True
      ...
      # 鉴权（1.2）
      JWT_SECRET_KEY: str = Field('', validation_alias=AliasChoices('JWT_SECRET_KEY', 'JWT_SECRET'), repr=False)
      JWT_ALGORITHM: str = "HS256"
      ACCESS_TOKEN_EXPIRE_MINUTES: int = 120   # [建议值·待评审]
  
```

  两个细节值得学：
  - `repr=False`：打印 `settings` 时密钥字段显示成 `SecretStr('')` 之类的占位，**不会在日志里泄露**。
  - `AliasChoices('JWT_SECRET_KEY', 'JWT_SECRET')`：兼容新旧环境变量名，老部署不用改 `.env`。
  - `@lru_cache` 的 `get_settings()`（`:103-105`）保证全进程只解析一次 `.env`。

  `DATABASE_URL` 留空时会自动用 `DB_*` 拼出来（`:86-92`），所以本地可以只填 host/user/password，生产直接给整串 URL。

  第二部分（本项目最有价值的）：**敏感凭据加密存储**。`-SGGFGW` 用 AES-256-GCM，密钥从 JWT_SECRET 派生：
  

```js
  // -SGGFGW/server/utils/aliyunOss.js:53-61, 66-74
  const ENC_PREFIX = 'enc:v1:'

  // 由 .env 的 JWT_SECRET（启动时已强制 ≥32 字符）派生独立加密密钥
  const deriveSecretKey = () => {
    const { jwtSecret } = require('../config/security')
    return crypto.createHash('sha256').update(`oss-access-key-secret:${jwtSecret}`).digest()
  }

  const isEncryptedSecret = value => String(value || '').startsWith(ENC_PREFIX)

  const encryptSecret = plain => {
    if (!plain) return plain
    const key = deriveSecretKey()
    const iv = crypto.randomBytes(12)
    const cipher = crypto.createCipheriv('aes-256-gcm', key, iv)
    const encrypted = Buffer.concat([cipher.update(String(plain), 'utf8'), cipher.final()])
    const tag = cipher.getAuthTag()
    return `${ENC_PREFIX}${iv.toString('base64')}.${tag.toString('base64')}.${encrypted.toString('base64')}`
  }
  
```

  后台接口**不回传明文**，只告诉你"已配置"：
  

```js
  // -SGGFGW/server/utils/aliyunOss.js:325-334
  const maskOssConfigForAdmin = raw => {
    ...
    const secretConfigured = !!oss.accessKeySecret
    return { ...oss, accessKeySecret: '', secretConfigured }
  }
  
```

  操作日志里也整体屏蔽（`app.js:243` 的 `SENSITIVE_CONFIG_KEYS = ['oss_config']`）。

  `SQ_liaowang` 用的是 Fernet（对称加密），并且 `.env.example:36-40` 有一条血泪注释：
  

```ini
  # 独立密钥，**不要留空、不要从 JWT_SECRET_KEY 派生**：留空时代码会从 JWT 密钥派生，
  # 导致更换 JWT 密钥后已存凭据全部解不开（症状是「凭据无效」，根因却在这里）。
  MODEL_CREDENTIAL_FERNET_KEY=
  
```


**③ 底层逻辑 & 怎么用**

配置分三层，别混：
  1. **`.env`**：数据库连接、JWT 密钥、加密密钥 —— 跟环境绑定，不进 Git（`README.md:29` 明确要求）。
  2. **代码默认值**：`Settings` 里的默认值，保证"不配也能本地跑起来"。
  3. **数据库配置表**：业务上要随时改的（token 有效期、密码策略、OSS 参数）—— 改了立即生效，不用重启。
  敏感信息的铁律：**加密落库、掩码返回、日志屏蔽、密钥独立**。
  生活类比：`.env` 是家门钥匙（丢了换一把，进屋的全换锁）；数据库里的加密凭据是保险箱里的存折——保险箱钥匙丢了，里面的东西就全废了，所以 Fernet 密钥必须单独备份。

**④ 项目里怎么用的**

`-SGGFGW`：`server/config/security.js`（启动即校验 JWT_SECRET ≥32 字符，不合格直接 crash，避免"带病上线"）+ `utils/aliyunOss.js`（AES-256-GCM 加密）+ `controllers/admin/systemConfigController.js`（保存时加密、读取时掩码）。
  `SQ_liaowang`：`app/core/config.py`（pydantic-settings）+ `.env.example`（每项都写了为什么要这么配）。
  新项目复用：**启动时强校验密钥强度并直接抛错**（宁可起不来，也别用弱密钥跑起来），密钥从密码管理器/部署平台注入，`.env` 只留 `.env.example` 进 Git。

---

> 12 个知识点：洋葱模型、Sequelize 事务、JWT+RBAC、统一响应、增量迁移、同域部署、路由守卫、分层架构、会话事务、采集管道、日志追踪、配置加密。

---

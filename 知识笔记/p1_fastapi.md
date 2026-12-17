# campus-lab-reserve 小白友好技术知识点笔记

> 本文所有代码节选都来自磁盘上的真实源码，均标注 `文件路径:行号`。项目根目录为 `C:\UGit\portfolio\campus-lab-reserve`，下文路径都相对它。
> 项目包含两个独立的小应用：`lab_reserve/`（实验室设备预约，端口 8010）和 `study_checkin/`（自习打卡统计，端口 8011）。

---

### 知识点：1. FastAPI 应用与路由注册

- **概述**：FastAPI 就是一个“接电话总机”——用户发来一个网址请求，它负责找到对应的人（函数）来处理，再把结果回给用户。路由注册就是“告诉总机哪个网址归谁管”。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  现实中你访问一个网址，后台要做的第一步就是“路由匹配”——拿请求的路径和方法（GET/POST）去和注册好的路由表比对，命中就调用对应函数。FastAPI 在你写 `@router.get(...)` 装饰器时，就把这条规则登记进表里了。

  “启动 lifespan”（`main.py:29-33`）则是在应用真正启动时跑一次 `Base.metadata.create_all(bind=engine)` 自动建表——相当于总机开工前先把台账本准备好。

  **生活类比**：把 FastAPI 应用想成一家医院。`create_app()` 是“建医院并挂牌”，`include_router` 是“挂科室牌子”：内科、外科、儿科各管各的病人。病人（请求）来了先到导诊台（路由匹配），导诊台看你要挂哪个科，就把你领到对应医生（处理函数）面前。

- **拆解项目后如何运用**：
  在本项目里，`lab_reserve/app/main.py:74-76` 挂载了 users/devices/reservations 三个模块，`study_checkin/app/main.py:62-64` 挂载了 users/checkins/stats 三个模块，两边结构完全一样。它解决的问题是：**接口多了不混乱，按业务模块分文件管理**。以后做新项目，你可以照抄这个套路：每个业务一个 `routers/xxx.py`，里面建自己的 `APIRouter(prefix=...)`，最后在 `main.py` 里统一 `include_router`，还能顺手享受自动生成的 `/docs` 接口文档。

---

### 知识点：2. 依赖注入（Depends）到底解决了什么

- **概述**：依赖注入就是“你别自己找东西，框架会主动把你需要的东西送到你手边”。在函数参数里写 `Depends(...)`，FastAPI 就会先跑一遍那个依赖函数，把它的返回值当参数传给你。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑是**控制反转**：本来是“函数主动去 new 一个对象”，现在变成“框架根据声明，替函数准备好再递进去”。FastAPI 在收到请求时，会先分析路由函数的所有参数，凡是带了 `Depends` 的，就递归地先把这些依赖算出来，缓存起来（默认同一个请求内同一依赖只算一次），再调用你的函数。

  **生活类比**：这就像点外卖。你（接口函数）只管“吃”，不用亲自去菜市场买菜、洗菜、切菜。`Depends(get_db)` 就好比“外卖平台自动配好餐具”，`Depends(get_current_user)` 就好比“骑手先核对了你的身份才把餐给你”。你只声明“我需要餐具和身份核验”，平台安排一切。

- **拆解项目后如何运用**：
  在本项目里，依赖注入贯穿全部接口：所有需要登录的接口都写 `Depends(get_current_user)`（如 `checkins.py:20`、`users.py:48`），所有碰数据库的接口都写 `Depends(get_db)`；角色控制则用 `Depends(require_roles(...))`（`devices.py:19`）。它解决的是**鉴权、数据库连接、重复逻辑的统一复用**。以后做新项目，凡是“每个接口都要先做的动作”（登录校验、租户识别、限流、日志上下文），都该抽成一个依赖函数，用 `Depends` 注入，而不是复制粘贴。

---
### 知识点：3. Pydantic 请求/响应模型与参数校验（model_validator）

- **概述**：Pydantic 就是门口的“安检机”——请求数据进来先过一遍安检：类型对不对、长度够不够、数字大不大。不合格的直接拦下来返回 422，合格了才放行给业务代码。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑是**声明式校验**：你把规则写在模型定义上，框架在反序列化请求体时自动执行。校验失败时 FastAPI 抛 `RequestValidationError`，状态码 422；本项目在 `main.py:55-65` 还重写了异常处理器，把错误信息整理成 `{"detail": [{"loc":..., "msg":...}]}` 的可读格式。

  测试里也验证了这条链路（`tests/test_reservations.py:121-126`）：传 `start_time` 和 `end_time` 都是 9 点，期望 422；传 `capacity: 0`（`test_reservations.py:72-75`）也期望 422，因为设备模型写的是 `capacity: int = Field(gt=0)`（`schemas.py:53`，`gt=0` 即大于 0）。

  **生活类比**：Pydantic 像自动售货机的验钞口。你塞进来的“钱”（请求数据）必须是真钞、面额对、没破损，机器才吐货；一张假币或皱巴巴的残钞，机器立刻吐出来并亮红灯（422），后面的出货流程根本不会启动。

- **拆解项目后如何运用**：
  在本项目里，请求模型集中在 `lab_reserve/app/schemas.py` 和 `study_checkin/app/schemas.py`，被各路由的 `payload: XxxRequest` 参数引用（如 `users.py:20`、`checkins.py:20`）；响应模型通过 `response_model=...` 声明（如 `reservations.py:32`）。它解决的是**参数合法性统一把关、对外返回字段可控**。以后做新项目，凡是外部输入都要先定义 Pydantic 模型，简单约束用 `Field`，多字段联动用 `@model_validator(mode="after")`，配合 `response_model` 防止把数据库里的敏感字段（如 `password_hash`）泄露出去。

---
### 知识点：4. SQLAlchemy 2.0 模型定义与关联

- **概述**：SQLAlchemy 的模型（ORM）就是一张数据库表的“Python 化身”——你操作一个 Python 对象，它就帮你翻译成一条条 SQL 去增删改查表里的行，不用手写 SQL。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑是**对象-关系映射**：类对应表，对象对应行，属性对应列。你 `db.add(reservation)` 再 `db.commit()`，SQLAlchemy 就帮你拼出 `INSERT INTO reservations (...) VALUES (...)`。
  **生活类比**：把数据库表想成一个 Excel 表格，ORM 模型就是“表格的模板表头”。有了模板，你不用自己拿笔在格子里写（手写 SQL），只要在模板上填对象属性（像填电子表单），系统自动帮你落到表格对应单元格里。外键就像表格里写的“员工编号”，凭它能查到另一张“员工信息表”里的姓名。

- **拆解项目后如何运用**：
  在本项目里，三个模型定义在 `lab_reserve/app/models.py`，两个模型在 `study_checkin/app/models.py`；`main.py` 里的 `Base.metadata.create_all(bind=engine)` 会根据这些模型自动建表。外键 + `relationship(lazy="joined")` 让预约列表接口能一次性带出设备详情（`reservations.py:90-94`）。它解决的是**用面向对象方式操作数据库、表关系清晰表达**。以后做新项目，每张表写一个模型类，多对一用外键 + relationship，需要“每天只能一条”这类业务唯一性就用 `__table_args__` 加 `UniqueConstraint`。

---
### 知识点：5. 数据库会话管理（get_db）

- **概述**：数据库会话（Session）就是你和数据库之间的一次“对话窗口”。`get_db` 保证每个请求都拿到一个全新的窗口，请求结束自动关掉，不会一个窗口被好几个人抢着用。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑是**生成器依赖的生命周期**：FastAPI 看到依赖是个生成器，会在调用路由前推进到 `yield` 拿到值，等响应发完（哪怕抛异常）再继续推进生成器，执行 `finally` 的清理。这就实现了“请求开始开会话、请求结束关会话”的自动化。
  **生活类比**：`get_db` 像图书馆的“借书台”。每个人（请求）进来都领一个专属的阅览座位（会话），看完书走人时座位自动被收回、桌面被清空（`db.close()`），下一个人进来拿到的是干净的座位。绝不会出现两个人共用一座、桌上堆着上一个人的草稿。

- **拆解项目后如何运用**：
  在本项目里，`lab_reserve/app/database.py` 和 `study_checkin/app/database.py` 各自有一份几乎一样的 `get_db`，因为两个应用连的是不同数据库（各连各的 `.db` 文件）。它解决的是**会话隔离与资源回收**。以后做新项目，把这套 `create_engine + sessionmaker + 生成器 get_db` 直接复制即可；SQLite 场景记得像 `database.py:17` 那样加 `check_same_thread=False`（因为 FastAPI 会在线程池里跑同步路由）。

---
### 知识点：6. 口令哈希（PBKDF2 + 随机盐 + 恒定时间比较）

- **概述**：数据库里绝不能直接存用户密码明文。口令哈希就是把密码“搅”成一串看不懂的乱码存起来，登录时用同样方法再搅一遍比对，对上就说明密码正确。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  为什么用 `hmac.compare_digest` 而不是 `==`？因为普通字符串比较一旦发现第一个字符不同就立即返回，耗时会随“猜对多少字符”而变化。攻击者可以靠测量响应时间一点点猜出正确哈希（时序攻击）。`compare_digest` 无论对错都花同样时间，堵住这个漏洞。

  **生活类比**：这像保险箱的密码锁。随机盐相当于每个保险箱出厂时内置一块独一无二的“扰频芯片”，即使两个人设了同样的密码，锁芯里的构造也完全不同（所以破解一个不能破解一片）；10 万次迭代相当于每次开锁都要故意空转很久，让试图逐个试密码的贼慢到放弃；恒定时间比较则像“无论你按对按错，锁都‘咔哒’响一声再弹开”，不给小偷任何“刚才猜对几位”的线索。

- **拆解项目后如何运用**：
  在本项目里，`lab_reserve/app/security.py` 和 `study_checkin/app/security.py` 是同一套实现（都在 `hash_password` / `verify_password`）。它解决的是**密码存储和校验的安全问题**。以后做新项目，口令哈希务必用 PBKDF2/bcrypt/argon2 这类“慢哈希”，每个密码配独立随机盐，比较用恒定时间函数。代码注释（`security.py:8`）也点明：生产环境建议换成 BCrypt 或 argon2，而且只需替换这两个函数，其余代码不用动——这就是把安全逻辑集中在一个模块的好处。

---
### 知识点：7. JWT 签发与校验（PyJWT）

- **概述**：JWT（JSON Web Token）就是一张“加密的通行证”。登录成功后服务器发给你一张，以后你每次办事出示它，服务器不用重新查密码就知道你是谁。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑是**对称密钥签名**：服务器用 `SECRET_KEY` 签名，也用它验签。令牌内容本身只是 Base64 编码（不是加密，别人能看见），但签名保证“内容没被改过——改一个字节签名就对不上”。所以密钥必须保密（生产要从环境变量注入，见 `config.py:17-18`）。
  **生活类比**：JWT 像游乐园的“手环”。入园时（登录）工作人员核对你的票，给你戴上盖了钢印的手环（签名令牌）。里面写着你的身份和“当天有效”（exp）。之后你玩每个项目只需亮手环，工作人员看钢印是真的、没过期就放行，不用每次都重新验票。钢印（签名）是防伪关键——你自己照做一个假手环，钢印对不上就会被识破。

- **拆解项目后如何运用**：
  在本项目里，两个应用各有自己的 `security.py`（`study_checkin/app/security.py:40-65` 与 lab_reserve 版本一致）和 `config.py`（各自的密钥不同）。它解决的是**无状态鉴权、登录态跨请求传递**。以后做新项目：payload 只放必要声明（别放密码等敏感信息），务必设置 `exp` 过期时间，密钥走环境变量，校验失败统一抛 401。角色信息也放进去，方便权限判断（衔接知识点 8）。

---
### 知识点：8. 角色权限控制（require_roles 依赖工厂，401/403 区别）

- **概述**：光登录还不够，还得看“你是谁”——学生不能建设备、不能审核。角色权限控制就是按身份发通行证：身份不够就拒绝。这里要先分清 401 和 403。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑是**闭包 + 依赖工厂**：`require_roles` 接收参数（允许的角色列表），返回一个记住了这些参数的内部函数 `checker`，把它交给 `Depends` 使用。这样不同接口调用工厂时传入不同角色，就能复用同一套校验逻辑。
  **生活类比**：把系统想成一栋大楼。`get_current_user`（401）是门口保安：没工牌的人根本进不了大楼。`require_roles`（403）是各楼层的刷卡门：你能进大楼，但刷不开“教师办公室”那道门，因为你的工牌级别不够。后者（403）能进楼是前提，所以一定先过保安再刷卡门。

- **拆解项目后如何运用**：
  在本项目里，`deps.py` 的 `require_roles` 被 `devices.py:19`、`reservations.py:104` 等用于“建设备/审核只允许教师管理员”；本人操作用内联判断（`reservations.py:126-129, 146-148`）。它解决的是**按角色精细化控制接口访问**。以后做新项目，把“认证”和“授权”分层：认证抽成 `get_current_user` 统一发 401，授权用工厂函数按需生成发 403，判断顺序别颠倒（没登录的人不该得到 403 而应是 401）。

---
### 知识点：9. 预约状态机（PENDING→APPROVED→RETURNED 等流转规则）

- **概述**：状态机就是给一张预约单规定好“人生轨迹”：刚建好是待审核，审核后变通过或被驳回，通过后才能归还……不能随便跳步，也不能倒退。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑是**用前置条件守卫状态转换**：每次改状态前先 `if 当前状态 != 允许的起点: 报错`。这样非法路径被挡在门外，数据永远处于合法状态之一。
  **生活类比**：状态机像自动售货机的流程：商品状态从“在货架上(相当于 PENDING)”→ 你付钱后“已售出(APPROVED)”→ 你取货后“已完成(RETURNED)”。你不能在没付钱时就打开取货口（PENDING 不能直接归还），也不能对已经取完货的商品再付一次款（APPROVED 不能再审核）。每一步都卡住，机器才不会乱套。

- **拆解项目后如何运用**：
  在本项目里，状态常量集中在 `models.py:17-27`，流转逻辑散落在 `reservations.py` 的 review/return/cancel 三个接口里，测试 `test_reservations.py:198-303` 覆盖了全部合法和非法流转。它解决的是**业务规则显式化、杜绝非法跳步**。以后做新项目（订单、审批、工单都适用），把状态定义成常量类，在每个“改变状态”的接口开头用 `if 当前状态 != 期望状态: 报错`，并写测试覆盖每种非法流转；注意权限判断和状态判断的先后顺序。

---
### 知识点：10. 时段冲突校验（重叠判断的 SQL 条件）

- **概述**：这是预约系统的核心：同一台设备在同一个时间段只能被一个人约。系统要能发现“你约的时间段和别人已有的撞车了”，撞车就返回 409 拒绝。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑是**区间相交的数学判定**。反过来想“两个区间不重叠”只有两种情况：新区间完全在旧区间左边（new.end ≤ old.start），或完全在右边（new.start ≥ old.end）。对它取反，就得到“重叠”= new.end > old.start 且 new.start < old.end，正是代码那两行（只是把 old/new 的主语换了一下）。

  **生活类比**：把设备想成一把椅子，每个预约是“占用时段牌”。判断新来的预约撞不撞车，就像看两块贴在时间轴上的胶带有没有重叠：只要“旧胶带的起点在新胶带结束之前”且“旧胶带的终点在新胶带开始之后”，两块胶带就一定叠上了。而如果一块的结尾正好接上另一块的开头（10:00 接 10:00），像两节无缝衔接的火车车厢，不算重叠，可以放行。

- **拆解项目后如何运用**：
  在本项目里，冲突校验逻辑在 `reservations.py:49-68`，配套数据库索引 `idx_res_device_time (device_id, start_time, end_time)`（`lab_reserve/schema.sql:48`）专门加速这类查询。它解决的是**同一资源时段互斥**。以后做任何“资源预约/会议室预订”系统，都可以套用 `existing.start < new.end AND existing.end > new.start` 这个公式，用左闭右开区间避免相邻边界误判，并记得只和“有效状态”的记录比较（无效的不占位）。

---
### 知识点：11. 分页查询与 SQL 聚合统计（含连续打卡天数算法）

- **概述**：数据多了不能一次全给用户，要“分页”一页页给；排行榜这种要“数人头”的统计，交给数据库用聚合函数算更快。这里还有个有趣的“连续打卡天数”算法。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑：分页用 SQL 的 `OFFSET/LIMIT`（跳过 N 条取 M 条）；聚合用 `GROUP BY` 把相同 user_id 的行归成一组，`COUNT()` 数每组行数；连续天数则是在有序日期序列上找“相邻差为 1 的最长前缀”。
  **生活类比**：分页像看书——你不会一次撕下整本书，而是一页页翻（`offset` 是翻过多少页，`limit` 是这一页看多少行）。排行榜像统计班级出勤——把学生按名字分组（`GROUP BY`），数每个人来了几次（`COUNT`），按次数从多到少排队。连续打卡像数“连续签到链”——从今天往回一天天数，只要昨天也在就接上，哪天断了链条就到头了。

- **拆解项目后如何运用**：
  在本项目里，分页出现在 `devices.py:29-42`、`reservations.py:83-97`（我的预约降序）、`checkins.py:49-59`；聚合统计在 `stats.py:62-93`；连续天数在 `stats.py:23-59`。它解决的是**大数据量分批返回 + 排行/统计需求**。以后做新项目：列表接口一律带上 `page/page_size` + `total`；需要排名的统计尽量在数据库用 `GROUP BY/COUNT` 算好再分页；连续签到这类算法先把日期排序再相邻比较，注意“今天/昨天”的宽容边界。

---
### 知识点：12. pytest + requests 接口测试（conftest 启动真实子进程、数据隔离）与 Docker Compose 切数据库

- **概述**：这个项目不搞“内存模拟”测试，而是真的把服务器跑起来、用 requests 发真 HTTP 请求去打；每个测试用独立的临时数据库，互不污染。部署时还能用 Docker 一键把 SQLite 换成 MySQL。

- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  底层逻辑：真接口测试比直接调函数更能发现“请求解析、路由、状态码、序列化”整条链路的问题；临时库 + 子进程 = 强隔离。Docker 的 `initdb.d` 机制实现“容器首次启动自动建库建表”，而应用侧 `DATABASE_URL` 环境变量实现了“同一套代码切不同数据库”（SQLAlchemy 负责方言差异）。
  **生活类比**：真接口测试像“让真实顾客来店里吃饭”，而不是让厨师自己在后厨尝一口——从点菜到上菜的完整流程都验证一遍。临时数据库像“每桌换一套全新干净的餐具”，上一桌的残渣绝不会混进下一桌。Docker Compose 像“一键开一家统一装修的连锁店”：MySQL 容器是标准化的厨房，两份 schema.sql 是统一的建店图纸，第一次开店自动按图纸摆好设备。

- **拆解项目后如何运用**：
  在本项目里，`tests/conftest.py` 是测试基础设施，`tests/test_reservations.py`、`tests/test_checkin.py` 是业务用例（另有 test_auth/test_openapi 等，共 56 例，见 README `:98`）；`docker-compose.yml` + 两份 `schema.sql` 负责 MySQL 部署。它解决的是**真实链路验证、测试互不污染、环境一键切换**。以后做新项目：接口测试尽量打真实服务（或至少用 TestClient 走完整路由），每个用例用临时库隔离；把数据库配置抽成环境变量，用 Docker 初始化脚本建库，做到“开发 SQLite、生产 MySQL”无缝切换。

---

> 本笔记共写了 12 个知识点：FastAPI 应用与路由、依赖注入、Pydantic 校验、SQLAlchemy 模型、get_db 会话、口令哈希、JWT、角色权限（401/403）、预约状态机、时段冲突校验、分页与聚合统计（连续天数）、pytest 真接口测试与 Docker 切库。

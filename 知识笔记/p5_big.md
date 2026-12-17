# p5 · 两个大型项目的重点技术知识点（小白友好版）

> 读前须知（都是核对过源码后的事实，不是猜的）：
> - `C:\UGit\-SGGFGW` 三个子项目：`server/`（Koa2 + Sequelize + MySQL）、`admin/`（**Vue 2 + Element UI**）、`web/`（**Vue 3 + TypeScript + Element Plus**，不是 Vue 2 —— `web/package.json` 里 `"vue": "^3.0.0"`，`README.md:3` 也写的是 Vue 3）。
> - `C:\UGit\SQ_liaowang\backend`：FastAPI + SQLAlchemy **2.0（全同步）** + MySQL/SQLite + JWT + 自研会话表；采集是**手动一天一次的命令行脚本**，不是常驻定时器（详见知识点 10，这条和常见说法不一样，必须按源码讲）。
> - 文中所有代码节选都摘自磁盘真实文件，行号按当前文件内容标注。

---

## 第一部分：`-SGGFGW` 企业官网全栈（Koa2 + Sequelize + MySQL + JWT）

---

### 知识点：Koa 洋葱模型中间件执行顺序
- **概述**：Koa 的中间件像一根葱——请求从外往里一层层穿进去，再原路一层层穿出来。`app.use()` 写的顺序，就是"包饺子"的顺序。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  1. 想要"所有请求都经过它"，就注册在最前面（异常捕获、CORS、日志）。
  2. 想要"只在某些请求上生效"，就靠 `unless()` 或自己 `if (...) return next()` 提前放行。
  3. 收尾类逻辑（耗时统计、临时文件清理）写在 `await next()` 之后，天然是"后进先出"。本项目 `app.js:231-238` 就是靠这个特性在请求结束后清理官网接口上传的临时文件。
  生活类比：进大楼要过"安检门→刷工卡→登记"三道关，出去时按"登记→刷工卡→安检"倒着来。`next()` 就是那道门，穿过去再原路返回。

- **拆解项目后如何运用**：
  在 `-SGGFGW/server/app.js` 里，这 298 行基本就是一张"洋葱层序表"：异常→CORS→日志→静态资源保护→上传鉴权→JWT→RBAC→body 解析→临时文件清理→操作审计→路由。
  新项目复用套路：先定层序（错误在最外、业务在最内），把"跨所有接口"的横切逻辑全做成中间件，别在每个 controller 里抄一遍。**排查线上问题时，从上往下读 `app.use` 的顺序，基本就能定位"为什么这个请求被拦了"。**

---

### 知识点：Sequelize 模型关联与事务
- **概述**：模型关联就是告诉 ORM"这两张表怎么连"，事务就是"要么全成功，要么全回滚"。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  - 一对多：`A.hasMany(B)` + `B.belongsTo(A)`，两边都要写，才能双向 `include`。
  - 多对多：`belongsToMany` + `through` 中间表。
  - 事务边界要"够短"：只包真正需要原子性的写操作，别把 HTTP 请求、OSS 上传、文件 IO 包进去（本项目正是这么做的）。
  生活类比：关联像户口本（一页户主、多页成员，靠户号连起来）；事务像转账——扣钱和加钱必须同时发生，中间断电就整体撤销。

- **拆解项目后如何运用**：
  `models/index.js` 是"关联总表"，`services/*.js` 是"事务发生地"。想新增业务，先在这里加关联，再在 service 里用 `sequelize.transaction` 包住多次写入。
  ⚠️ 顺带一个坑：`server/config/init-models.js` 还在 `require('../models/aw_dept')` 等**已不存在的文件**，是 sequelize-auto 生成的遗留物，当前代码路径没有引用它——照抄别照抄这个。

---

### 知识点：JWT 鉴权 + RBAC 权限校验
- **概述**：JWT 回答"你是谁"，RBAC（角色-权限表）回答"你能不能干这件事"。两层缺一不可。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  - **JWT 只证明身份，不能当权限用**。本项目做对的地方：`authorization.js:51-62` 会回库查账户状态、角色状态，还比对"token 里的角色名"和"库里当前角色名"是否一致——角色被改了，旧 token 立刻失效。
  - 密码用 bcrypt（`utils.js:34-45`，`saltRounds = 10`），不可逆；比对用 `bcrypt.compare`。
  - 防爆破：`auth.js:69-104` 用内存 Map 记录 `[IP, 用户名]` 失败次数，超限锁定；管理员和普通用户用不同配置。
  生活类比：JWT 是"门禁卡"（证明你是这栋楼的人），RBAC 是"每个房间门口的门牌权限表"（证明你能进 302 但进不了财务室）。

- **拆解项目后如何运用**：
  `server/utils/utils.js` 签发/校验，`server/middleware/authorization.js` 做接口级鉴权，`server/controllers/admin/role/routesController.js` 做菜单级鉴权，`admin/src/permission.js` 做前端路由级鉴权——**四层同一份权限表**。
  新项目复用：权限表设计成 `(path, method, description, state)`，鉴权中间件统一"取角色→查权限→正则匹配"，前端只负责"藏起来"，后端必须真的拦。

---

### 知识点：统一响应格式与全局错误处理
- **概述**：所有接口吐出同一种"信封"，所有异常在一个地方兜底记录——前端只写一次解析逻辑，运维只去一个页面看错误。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  一个好信封只需 4 个字段：`{ code, message, data, request_id }`。HTTP 状态码表达"大类"（401/403/500），业务 `code` 表达"具体原因"。
  生活类比：快递单。外层箱子（HTTP 状态码）告诉你"送到了/退回了"，里面那张单子（业务 code）才写着"为什么退回、找谁"。

- **拆解项目后如何运用**：
  `-SGGFGW` 用 `server/services/auditService.js` 统一写三类日志（登录日志/操作日志/异常日志），后台对应三个页面（`admin/src/views/system/errorLog.vue` 等），并且异常日志有"标记已处理"闭环（`auditService.js:139-148`）。
  新项目复用：建三张日志表 + 一个 `writeXxxLog` 服务 + 一个全局异常中间件，就能拥有"出问题能查、查到了能关"的能力。对照参考 `SQ_liaowang` 的 `app/core/errors.py`（知识点 9）——那套更规范。

---

### 知识点：增量数据库迁移脚本的组织
- **概述**：数据库改结构不能靠"我本地手动 ALTER 一下"，要写成一串**可重复执行**的 SQL 脚本，按固定顺序跑。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  迁移脚本三条铁律：① 幂等（重复跑不报错、不重复）；② 只前进不改历史脚本（改了历史，别人的库状态就和你不一样了）；③ 顺序固定且有编号（本项目用 `stage6 / stage7 / stage13` 这种前缀）。
  生活类比：像装修的施工单——第 1 单砸墙、第 2 单改水电、第 3 单刷漆，每单都必须能在"已经砸过墙的房子"上重复执行而不出错。

- **拆解项目后如何运用**：
  `server/init/README.md` 是完整脚本清单（36 条）和顺序说明；`init_all.js` 是执行器；`stage11_*.sql` 是幂等写法范本。
  新项目复用：`db/init/` 下放 `001_base.sql`、`002_alter_xxx.sql`…，配一个 `migrate.js` 顺序执行；或者直接上 Alembic / Knex / Flyway。关键不在工具，而在"脚本必须可重复执行"。

---

### 知识点：Docker Compose + Nginx 同域部署
- **概述**：三个容器（MySQL / Koa / Nginx 静态站）一键起；前端和 API 挂在同一个域名下，前端请求 `/api/...` 时不用跨域。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  "同域部署"的收益：① 不产生跨域预检，省一次 RTT；② Cookie/凭证天然可用；③ 前端 `baseURL` 可以写相对路径 `/api`，换域名不用改代码。
  生活类比：同域 = 同一个商场里开两家店（隔壁门），跨域 = 隔着马路，每次进出都要"过安检（预检请求）+ 出示通行证（CORS 头）"。

- **拆解项目后如何运用**：
  `web/.env.production:3` 写 `VUE_APP_BASEURL = "/api/v1"`，`admin/.env.production:5` 写 `VUE_APP_BASE_API = '/api/v1'` —— 因为同域，所以都是相对路径。开发期靠 `admin/vue.config.js:40-69` 的 devServer proxy 模拟同样的效果。
  新项目复用：先定"同域还是分域"，同域就"Nginx 静态 + 反代 /api"，前端 baseURL 全写相对路径，环境变量里只留前缀不留域名。

---

### 知识点：Vue2 + Element UI 后台的权限菜单与路由守卫
- **概述**：后台的菜单不是写死的，是登录后向后端要"你有哪些菜单"，前端再把路由动态拼出来——不同角色看到的后台长得不一样。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  - 菜单只负责"看不见"，**安全必须靠后端**。本项目的后端 `authorization.js` 就是那道真闸门——即使有人手动拼 URL，接口照样 401/403。
  - `admin/src/router/index.js` 里 `asyncRoutes` 的每条路由都带 `meta.roles`（如 `:456` `roles: ['管理员']`），这些值是**中文角色名**，必须和数据库 `aw_role.name` 一致（`permission.js:107` 的注释专门写了这个坑：以前硬编码 `'admin'`，但库里是中文"管理员"，永远不匹配）。
  - 退出登录要 `resetRouter()`（`store/modules/user.js:110-112`），否则上一个账号的动态路由会残留。
  生活类比：动态路由 = 进酒店时前台按你的房卡类型给你一把钥匙串，退房时收回；房间门本身还有一道电子锁（后端鉴权）。

- **拆解项目后如何运用**：
  前端 `admin/src/permission.js`（守卫）+ `store/modules/permission.js`（生成路由）+ `utils/request.js:15-31`（每个请求自动带 `Authorization: Bearer xxx`）；后端 `routesController.js`（发菜单）+ `authorization.js`（拦接口）。
  新项目复用：**同一份权限表同时喂前端菜单和后端接口**，绝不各维护一套；角色标识统一用英文 code，别用中文名当 key。

---

## 第二部分：`SQ_liaowang/backend` 双擎数智瞭望系统（FastAPI + SQLAlchemy 2.0）

---

### 知识点：FastAPI 分层架构（core / models / api / services 分离）
- **概述**：一个请求从"路由"进来，只在路由里做参数校验和鉴权，真正的业务逻辑全在 `services/`，公共能力全在 `core/`——分层就是"每个人只干一件事"。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  分层的目的不是"好看"，是**改需求时只改一层**。改字段校验改 schema，改业务规则改 service，改错误码改 core，改路由改 endpoints。
  生活类比：餐厅。`endpoints` 是点菜员（记单、传话），`services` 是厨房（真做菜），`models` 是仓库（食材台账），`core` 是店规（营业时间、收款规则、出错了找谁）。

- **拆解项目后如何运用**：
  本项目还做了个值得学的事：`app/main.py:99-100` 在模块末尾 `setup_logging()` 再 `app = create_app()`，同时 `create_app` 支持传参（`database_url` / `jwt_secret`），所以**测试可以造一个独立的应用实例和 SQLite 库**，不用碰生产配置。
  新项目复用：入口写成 `create_app()` 工厂 + 模块级 `app`；`core` 先立起来（config/errors/response/deps 四件套），再往里长业务。

---

### 知识点：SQLAlchemy 2.0 会话与事务边界
- **概述**：SQLAlchemy 里"会话（Session）"是数据库对话的窗口，"事务边界"决定哪些写操作捆在一起。**边界划错了，轻则数据不一致，重则锁表。**
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  - **事务边界尽量短**：只在"必须原子"的几次写之间开事务；不要跨 HTTP 调用、跨文件 IO。
  - **同步还是异步**：本项目全是同步 `def` 端点，FastAPI 会把它们丢到线程池跑，性能足够；真正需要高并发 IO 时才换 `AsyncSession`（那就得改 `create_async_engine`、`async def get_db`、`await db.execute`）。**别为了"看起来先进"把同步代码硬改成异步，那是最常见的性能事故来源。**
  - `flush()` vs `commit()`：`flush` 只把 SQL 发出去拿回自增 id，事务还没提交；`commit` 才是真正落盘。
  生活类比：`Session` 是购物车，`flush` 是"先把东西扫进袋子拿到小票号"，`commit` 是"结账走人"。中途反悔（异常）就整车退回去（rollback）。

- **拆解项目后如何运用**：
  `app/db/session.py` 给引擎和会话，`app/db/base.py` 给公共列，`app/core/deps.py:29` 的 `DbSession = Annotated[Session, Depends(get_db)]` 把会话注入到每个端点。
  新项目复用：照这个三段式（engine → sessionmaker → get_db 依赖），加 `pool_pre_ping` + `expire_on_commit=False`；service 层自己 `commit`，端点层不碰事务。

---

### 知识点：定时任务与数据采集管道（采集 → 清洗 → 入库 → 告警）
- **概述**：一条"采集 B 站数据 → 清洗去重 → 入 MySQL → 算质量 → 判预警"的流水线，由命令行脚本分步执行。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  管道设计的三条通用经验：
  1. **分步可重跑**：每一步都能单独执行、单独重跑（`plan / sync / status / eval` 各自独立），出问题只重跑一段。
  2. **先写原始数据再算**：采集器落 JSONL（`data/raw/<date>/*.jsonl`），入库脚本再读 JSONL。采集挂了不影响已有数据，入库重跑也不重采。
  3. **"判不出来"必须能表达**：宁可输出 `SAMPLE_INSUFFICIENT`，也不能硬给一个数字。
  生活类比：像工厂质检线——先照单收货（采集）、再挑次品（清洗）、再入库贴码（入库）、最后按合格率决定要不要报警（告警）。**机器坏了就写"设备故障"，绝不能记成"产品不合格"。**

- **拆解项目后如何运用**：
  `pipeline/` 是完整实现（`collectors/` 采集、`etl/` 清洗入库、`scheduler/` 计划与告警），`app/tasks/scheduler.py` 是"检查点状态机"（PLANNED / EXECUTED / MISSED / RETRYING）。
  新项目复用：照 `pipeline/config.py:47-49` 那样把"观测点、最小间隔、最大天数"做成常量集中管理；真要上定时器，再装 APScheduler 写 `BackgroundScheduler().add_job(..., 'cron', hour=8)`，**别把"装了库"当成"用了库"**。

---

### 知识点：日志与请求上下文（request_id 全链路追踪）
- **概述**：给每个请求发一个唯一编号 `request_id`，让这一请求打出的所有日志、返回给前端的错误、数据库里的记录都能对上号。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  - 前端/网关传 `X-Request-Id` 就沿用（本项目 `middleware.py:18` 就是这么做的），没传才自己生成 —— 这样跨服务调用能串成一条链。
  - `contextvars` 是异步/多线程安全的"隐式全局变量"，比传参优雅，比真全局变量安全。
  生活类比：像快递单号。你不需要知道包裹在哪个中转站，只要报单号，客服就能把全程轨迹调出来。

- **拆解项目后如何运用**：
  `core/request_context.py`（存）+ `core/middleware.py`（生成/回写）+ `core/logging.py`（格式化/脱敏）+ `core/response.py`（响应里带上）。
  新项目复用：四件套照抄即可；再加一条铁律——**日志里绝不出现密码、token、API Key**，用 filter 兜底而不是靠人自觉。

---

### 知识点：配置管理（多环境、敏感信息加密）
- **概述**：配置分两处放——"启动前就知道的"放 `.env`（如数据库地址、JWT 密钥），"运行时才定、还要在后台改的"放数据库；敏感值一律加密存储、接口不回明文。
- **详细阐述**：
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

- **如何运用 & 底层逻辑**：
  配置分三层，别混：
  1. **`.env`**：数据库连接、JWT 密钥、加密密钥 —— 跟环境绑定，不进 Git（`README.md:29` 明确要求）。
  2. **代码默认值**：`Settings` 里的默认值，保证"不配也能本地跑起来"。
  3. **数据库配置表**：业务上要随时改的（token 有效期、密码策略、OSS 参数）—— 改了立即生效，不用重启。
  敏感信息的铁律：**加密落库、掩码返回、日志屏蔽、密钥独立**。
  生活类比：`.env` 是家门钥匙（丢了换一把，进屋的全换锁）；数据库里的加密凭据是保险箱里的存折——保险箱钥匙丢了，里面的东西就全废了，所以 Fernet 密钥必须单独备份。

- **拆解项目后如何运用**：
  `-SGGFGW`：`server/config/security.js`（启动即校验 JWT_SECRET ≥32 字符，不合格直接 crash，避免"带病上线"）+ `utils/aliyunOss.js`（AES-256-GCM 加密）+ `controllers/admin/systemConfigController.js`（保存时加密、读取时掩码）。
  `SQ_liaowang`：`app/core/config.py`（pydantic-settings）+ `.env.example`（每项都写了为什么要这么配）。
  新项目复用：**启动时强校验密钥强度并直接抛错**（宁可起不来，也别用弱密钥跑起来），密钥从密码管理器/部署平台注入，`.env` 只留 `.env.example` 进 Git。

---

> 12 个知识点：洋葱模型、Sequelize 事务、JWT+RBAC、统一响应、增量迁移、同域部署、路由守卫、分层架构、会话事务、采集管道、日志追踪、配置加密。

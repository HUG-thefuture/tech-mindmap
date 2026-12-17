# Vue + Java 后端 + 自动化测试：读真实源码的初学者笔记

> 读盘基线：三个项目位于本地 `C:\UGit\portfolio\`；行号对应本次读到的版本（Vue `108a6d2`、Java `e7c4442`、测试 `846a11a`）。行号用“文件路径:L行号”标注；节选为原文，注释说明与代码分开写。本文是**源码知识笔记**，不是运行验证报告。

## 一、Vue 前端

### 知识点：Vue 3 + Vite 工程结构与 pnpm Monorepo
- **概述**：一个仓库里放一个主应用和一个后台组件库；Vue 写界面，Vite 负责启动和打包，pnpm 用 workspace 识别两个子工程。
- **详细阐述**：主应用的入口 `campus-events/src/main.ts:15-26` 先 `createApp(App)`，再装 Pinia、Router、Element Plus，最后 `app.mount('#app')`；入口先注册全局图标、后加载主题样式。`campus-events/vite.config.ts:7-29` 配了 Vue 插件、`vite-plugin-mock`、`@` 路径别名、端口 5173、`base: './'` 与 `dist` 输出。根配置把两个目录列为 workspace 成员（下文 `pnpm-workspace.yaml:1-3` 原文），并列出允许运行构建脚本的依赖（同文件 11-14）。可复用库 `admin-components/package.json:2-15` 的包名是 `@campus/admin-components`，入口指向源码，Vue/Element Plus 声明为 peer。`admin-components/src/index.ts:2-5` 统一导出 `SearchForm`、`PagedTable`、`ConfirmDialog`、`StatusTag`。**注意实际接法**：主应用 `campus-events/package.json:13-21` 没有声明这个库依赖，主应用 `src` 里也搜不到该包的 import；它有独立演示工程 `admin-components/demo/DemoView.vue:3-11` 直接 `from '../src'`。所以当前是“同仓独立组件库 + 演示页”，不是主应用已使用它。
```ts
// C:\UGit\portfolio\campus-events-vue\pnpm-workspace.yaml:1-3
packages:
  - 'campus-events'
  - 'admin-components'
```
- **如何运用 & 底层逻辑**：根脚本 `pnpm --filter campus-events dev`（`package.json:11`）按包名挑一个子工程启动；`build` 对主应用先 `vue-tsc --noEmit` 再 `vite build`（`campus-events/package.json:9`）。类比：Monorepo 是一栋“共享仓库”楼，workspace 成员是独立住户，组件库像公共家具厂；**放在同一楼不等于已经搬进去用**。复用组件要显式声明依赖并 import，或从统一出口复制源码，且按 `admin-components/src/types.ts` 约束 props/emits。配置只说明工程怎么搭，不代表所有包已相互链接。
- **拆解项目后如何运用**：主应用的 `src/` 分 `views`（页面）、`api`（接口）、`stores`（状态）、`router`（导航）、`utils`（请求）、`layout`（外壳）、`mock`（假后端）。组件库里的 `PagedTable.vue:28-42` 把列渲染成 `el-table-column`，`custom: true` 的列由父页面用 `#col-{prop}` 接管；`demo/DemoView.vue:67-69,116-127` 展示本地切片和自定义状态列。新项目先划清入口、业务层、公共组件，再决定通过包依赖还是复制复用，不要把演示页能跑误认为业务页已集成。

### 知识点：Pinia 状态管理（setup store、响应式计算与权限菜单）
- **概述**：Pinia 把“当前用户、登录令牌、菜单”放在一个共享小仓库里；任何页面不用来回传 props，也能知道“谁登录了、能看哪些菜单”。
- **详细阐述**：`campus-events/src/stores/user.ts` 用 `defineStore('user', () => { ... })` 的 setup 写法（第 29 行）：`token` 和 `user` 是 `ref`，分别从 localStorage 的 `qinhe.token`、`qinhe.user` 恢复（第 8-9、29-41 行，坏 JSON 返回 `null`）；`isLoggedIn`、`displayName`、`role`、`menus` 是派生值（第 43-59 行）。全量菜单含 `dashboard`、`activity`、`enrollment`、`checkin`、`venue` 权限点，`/activities/new` 对运营人员隐藏且要求 `activity:create`（第 20-27 行）。菜单过滤规则见下方节选。这里的 `role/permissions` 来自登录响应并保存在客户端，只用于前端判断，不是向服务器鉴权；`utils/request.ts:13-16` 是另从 localStorage 读 token 注入请求。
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
- **如何运用 & 底层逻辑**：`main.ts:22-23` 先装 Pinia 再装 Router；页面/守卫通过 `useUserStore()` 访问同一个 store。`login()`（`stores/user.ts:67-74`）把接口返回的 `token/user` 写进响应式状态并持久化；`logout()`（76-81 行）同时清空内存与 localStorage；`hasPermission()`（61-65 行）供路由守卫等复用同一判断。computed 的结果由读取的 `ref` 决定何时重新计算；**只改 localStorage 不会改 Pinia 内存**。类比：大家共用一个记事本，只改贴在墙上的备份，记事本里写的内容不会跟着改；但**前端记事本也不是真正发通行证的保安**。`MainLayout.vue:23,63-72` 用 `v-for="m in menus"` 把过滤结果渲染成侧栏链接，`:is` 动态取图标名（主入口已全局注册图标）。
- **拆解项目后如何运用**：本项目 `user.ts:30-31,43-59,61-74` 用“token 看是否登录、role/permissions 看能看什么”服务 `router/index.ts:76-85` 和布局。复用先写最小状态（token、user、isLoggedIn），派生菜单别手写第二份；权限缺失用 `?? []` 降级。真实应用收紧安全时，前端菜单只负责好用、不当作后端授权，敏感接口须服务端重查身份和角色（`campus-events-vue/README.md:76-77` 也注明此边界）。不要把演示代码当成“已做到服务端权限”。

### 知识点：Axios 封装、统一错误归一化与 401 退出
- **概述**：页面不直接碰 Axios，而调用 `api/index.ts` 的业务函数；请求出口统一盖章（带 token），回信入口统一拆信封（取 `data`、处理业务码和 HTTP 错误）。
- **详细阐述**：`campus-events/src/utils/request.ts:18-21` 建一个带 `baseURL: '/api'`、`timeout: 10000` 的 `service`。请求拦截器（24-31 行）从 localStorage `qinhe.token` 取令牌，有值就设 `Authorization = Bearer <token>`，再返回 `config` 继续走。响应成功拦截器（34-43 行）把响应体按 `{ code, data, message }` 解读：**HTTP 2xx 只是送到了；`res.code !== 0` 仍被当业务失败**，`ElMessage.error` 后 reject；`code === 0` 才只返回 `res.data`。业务函数声明返回类型，下方原文声明接收 `DashboardStats`；前端这个 `0` 与 Java 后端的 `200` 是不同约定，别混读。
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
- **如何运用 & 底层逻辑**：axios 的错误回调（`request.ts:44-60`）先读 `error?.response?.status`；**401** 走 `ElMessage.error('登录已过期，请重新登录')`、`useUserStore().logout()`，当前 hash 不在登录页时加 `redirect` 跳登录（48-54 行注释解释：只删缓存会留下内存里的“假登录态”）。其他情况（包括没有响应的网络异常）用 `error?.response?.data?.message || error?.message || 默认提示` 取消息，再 reject（55-59 行）；业务 code 非 0 的错误处理分支是第 37-39 行。类比：门卫先验通行证、前台统一查收件格式，收到“凭证失效”就让办公区同时清掉内存凭证和保存的副本。**实现细节**：获取 token 是读 localStorage 而非从 store 取；`as never`/`as Promise<T>` 是类型断言，不改变运行时对象。
- **拆解项目后如何运用**：新增接口照 `api/index.ts:21-26` 包装 `request<...>`；调用方如 `Dashboard.vue:88-99` 直接把结果赋给 `stats` 且只判断 Promise 是否抛错。新项目也应统一约定前后端信封与成功码，设计 401 入口时同时清状态和持久化。注意 `auth/login` 等无需 token 的入口在当前封装下**没有按请求跳过注入的开关**，要支持需改封装；响应处理依赖 `{ code: 0, data, message }` 格式，Java `api/user/login` 返回 `code: 200`，被直接调用时会走 `res.code !== 0` 并报“请求失败”。上线前还需确认：`vite.config.ts:11-15` 让 Mock 无条件启用，`README.md:86` 又说构建产物不包含 Mock，这里记录的是两处文字差距，未执行构建验证。

### 知识点：Vue Router 路由守卫与动态菜单
- **概述**：地址栏敲哪条“门”，先经过导航守卫检查：公开页直接进，没登录的去登录，登录了但权限不足的去能去的第一页；菜单只展示有权限的入口。
- **详细阐述**：`campus-events/src/router/index.ts:6-67` 用 `createWebHashHistory` 建路由，带 `#` 路径，`/:pathMatch(.*)*` 落到 404；子页面用 `meta: { permission: ... }`，登录和 404 带 `public: true`。守卫 `beforeEach` 位于第 69-88 行（下文原文），两条关键判断分别是 `isLoggedIn` 与 `hasPermission(perm)`。动态指**菜单项按用户数据计算得出**（`stores/user.ts:48-59` 的 computed），不是运行时向服务器下载新路由；路由记录仍写在 `routes` 配置里。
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
- **如何运用 & 底层逻辑**：`MainLayout.vue:23,63-72,95-105` 从 `userStore.menus` 生成桌面侧栏和移动端抽屉；`router/index.ts:90-93` 的 `afterEach` 用页面 `meta.title` 设置标题。守卫等候导航结果，像图书馆门口核对学生证并指路。`beforeEach` 的最后一行 `return true` 在原文第 87 行，节选截到第 85 行；若一个人没有菜单且无权限访问目标，会进 404；若重定向命中自己的第一条入口，仍要确保该入口的权限判断能匹配。登录页是否处理 `redirect` 由 `views/Login.vue` 负责，这段守卫只负责把它带上。
- **拆解项目后如何运用**：给新路由加 `meta.permission` 的同时，在 `ALL_MENUS` 增加入口，守卫、菜单、按钮都由同一 `hasPermission` 判断，避免“看得见进不去”。示例 `operator` 没有 `activity:create`（`README.md:51-54`）：隐藏发布入口不代表改一下 localStorage 便获正规角色；服务端/新后端要继续鉴权，CSS 隐藏不是安全边界。

### 知识点：ECharts 数据看板：异步取数后挂图
- **概述**：进看板先调用接口拿统计数据和趋势数据，等对应 `div` 真出现在页面上，再用 ECharts “往画布里画”折线图和环形图；离开页面销毁图表。
- **详细阐述**：`campus-events/src/views/Dashboard.vue:3-15` 导入 ECharts、`getDashboard` 与类型，保留 loading/error/stats 状态，两个 `ref` 指向 DOM，两个图表实例按 `let` 存放。`load()`（88-101 行）取数后 `await nextTick()` 等渲染，依次 `renderTrend()`、`renderCategory()`；失败置错，`template`（119-156 行）中 `v-loading`、`el-alert`、`v-else-if="stats"`、`el-empty` 给出加载、错误、内容、空状态。两个图容器分别 `ref="trendRef"`、`ref="catRef"`。数据不来自真实后端，而是 `vite.config.ts:11-15` 的 Mock，对应 `mock/index.ts:212-216` 返回 `DASHBOARD`。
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
- **如何运用 & 底层逻辑**：`renderTrend()`（32-63 行）`echarts.init(trendRef.value)` 后 `setOption`，`xAxis.data` 是日期，两条 `type: 'line'` 的 series 分别是活动数/报名数；`renderCategory()`（65-86 行）用 `type: 'pie'` 和 `radius: ['45%','72%']` 画环形图和 `categoryDist` 分类数据。`onMounted` 加 `window.resize`，`onBeforeUnmount` 移监听、对两个实例 `dispose()`（103-116 行）。图表 DOM 必须有已知高度，`style` 中 `.chart { height: 300px }`（199-202 行）。为什么等 `nextTick`：数据没到就不渲染容器，容器没长度宽度，画图会找不到地方落笔。类比：先拿到报表、装好画框，再叫画师；**拿到同一份数据并不等于画一张折线图，再重画一张环形图**。当前代码在若重复 load 时未先 dispose 旧实例，也不监听 stats 触发重绘，复用时可补上清理。
- **拆解项目后如何运用**：数据带 `trend`（date/activities/enrollments）与 `categoryDist`，接口类型在 `campus-events/src/types/index.ts`（`DashboardStats`）；图表样式和数据转换都在 `Dashboard.vue:32-86`。新项目按“API → 数据形状 → 容器建立 → init/setOption → resize/dispose”做最小闭环，先验证 loading 和失败提示，再拆成通用组合式函数或图表组件。

## 二、Java：Spring Boot 二手交易 + 短链

### 知识点：Spring Boot 分层架构：Controller → Service → Mapper → 表
- **概述**：接口入口只负责收请求、核实身份、把结果包起来；业务规则放 Service；Mapper 发出真正 SQL；entity 和 DTO 分别服务数据库与接口。
- **详细阐述**：下面用 `marketplace 根` 代指 `C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\java\com\resume\marketplace`。`marketplace 根\controller\OrderController.java:30-41` 展示 `POST /api/order` 和 `/{orderId}/status` 两个入口；Controller 用构造注入 `OrderService`，校验请求并 `Result.success(...)`。`service\OrderService.java:10-25` 是接口，`service\impl\OrderServiceImpl.java:29-86,96-177` 是具体规则：读商品、查是否在售、拒绝自购、带条件更新商品状态，再建订单；状态变更查 `canTransitTo`、条件更新、取消后回补商品在售。**Mapper 约定**：`mapper\OrderMapper.java` 是接口，`marketplace\src\main\resources\mapper\OrderMapper.xml` 是 SQL，同一 namespace 把 Java 方法名和 SQL 的 `id` 串起来。
```java
// C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\java\com\resume\marketplace\controller\OrderController.java:30-34
@Operation(summary = "创建订单（买家下单）")
@PostMapping
public Result<OrderVO> create(@Valid @RequestBody OrderCreateRequest request) {
    return Result.success(orderService.create(requireLogin(), request.getProductId()));
}
```
- **如何运用 & 底层逻辑**：请求往下传像餐厅点单：Controller 前台登记、`requireLogin()`（`OrderController.java:61-67`）看是不是登录人；Service 后厨判断商品还能不能卖（`OrderServiceImpl.java:43-63`）。同一个 Service 后面有 `@Transactional` 包住多步数据库操作，业务失败抛 `BusinessException`，由全局异常转成合适 HTTP 状态。实体 `entity/Order.java:12-22` 是 `orders` 表字段的镜像（金额 `BigDecimal`、时间 `LocalDateTime`）；请求 DTO `dto/OrderCreateRequest.java:8-11` 只收 `productId`；响应 VO `dto/OrderVO.java:9-19` 是出去的字段；`dto/ProductRequest.java:15-28` 带 `@NotBlank`/`@DecimalMin` 等校验，`Controller` 参数加 `@Valid` 才会触发，`GlobalExceptionHandler` 收住校验异常。
- **拆解项目后如何运用**：二手交易要的是下单后更新订单、商品状态、取消后回补；Service 管这条规则链而 Controller 保持薄，这样测试下单规则可直接读 `OrderServiceImpl`。新项目先规定请求/响应 DTO 与数据库 entity，避免把密码等无关列发出去；DTO 写校验，Service 写流程，Mapper 写 SQL。跨表并发时注意是带条件 UPDATE 的业务/数据库保障（见 MyBatis 知识点），不是给方法加一个数据库事务注解就自动防超卖。短链是同一仓的独立 Spring Boot 应用 `C:\UGit\portfolio\campus-marketplace-java\shortlink`，用 `JdbcTemplate` 代替 MyBatis（`shortlink\src\main\java\com\resume\shortlink\repository\ShortUrlRepository.java:15-28`），两层工程各有自己的启动入口和端口，不是一次 `SpringApplication.run` 自动带上彼此。

### 知识点：JWT 签发、OncePerRequestFilter 与 ThreadLocal 请求上下文
- **概述**：登录拿一张服务端签名的“电子通行证” JWT；之后每次 HTTP 请求带它，过滤器验章、取用户编号与角色放进当前线程的小抽屉，Controller/Service 不用每次从请求里翻。
- **详细阐述**：JJWT 工具 `marketplace 根\security\JwtUtil.java:76-99` 的 `generateToken` 写入 subject=用户 ID、claims 的 role、签发/过期时间并 `signWith(key)`；`parseToken` 用同一 key 校验签名和过期。`marketplace 根\service\impl\UserServiceImpl.java:62-71` 用 `passwordEncoder.matches` 验密码后签 token。`marketplace\src\main\resources\application.yml:42-49` 规定 `JWT_SECRET` 从环境变量取、7 天有效期、`Authorization` 和 `Bearer ` 前缀；`JwtUtil.java:44-66` 没配置时用 `SecureRandom` 随机生成密钥并使旧 token 重启失效，显式值不足 32 字节直接启动报错。JWT 像带防伪章的票，服务端靠签名识别，不靠把 Session 放内存；但签名防伪不是保密，**不要把密钥和敏感明文直接放进 claims**。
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
- **如何运用 & 底层逻辑**：`JwtAuthFilter.java:25,42-74` 继承 `OncePerRequestFilter`，从请求头提取并剥去 `Bearer ` 前缀（68-74 行），解析成功后 `UserContext.set`。过滤器不阻断无效 token 的请求，仍继续 `chain.doFilter`；后续接口自己查 `UserContext.getUserId()`、没有就抛 401（见 `ProductController.java:67-73`）。没带、篡改或过期 token 在这里不会得到用户身份；**过滤器不自动替所有接口回 401**。`security\UserContext.java:12-34` 是静态的 `ThreadLocal<Long> USER_ID` 与 `ThreadLocal<String> ROLE`，`clear()` 用 `remove()`，不是设空。由 `finally` 保证就算后续抛错也会清，因为线程可能被下一个请求复用，残留身份会让“下一位顾客拿到上一位的号码”。`config\WebSecurityConfig.java:60-67` 用 `FilterRegistrationBean` 适配 `/api/*`；注释提醒不能把 Spring 风格 `/api/**` 写进 Servlet URL pattern。**两个容易误解的点**：① `JwtAuthFilter:48-56` 先 `validate`（里面 parse 一次），成功又 parse 一次，两次解析之间不算原子；若要严格，一次解析即可。② ThreadLocal 只在线程内可用；新线程要用身份，需显式传递。
- **拆解项目后如何运用**：本项目用 `UserContext.getUserId()` 判“是否是本人”，用 `getRole()` 判“订单是否可看/可改/管理员”（见 `OrderServiceImpl.java:101-106,141-146`），类似前端的 `role/permissions`，但这里末端的 Service 自己也校验，不可只靠前端菜单。新项目必须按 `try/finally` 清线程数据；新增业务查询别依赖残留旧值。配置生产固定密钥，不在前端打印完整 token（过滤器第 46-47 行仅打印 `<present>`/`<none>`）。

### 知识点：RoleInterceptor + @RequireRole 注解角色校验
- **概述**：接口若写 `@RequireRole(RoleEnum.ADMIN)`，就像门上贴“仅管理员”；一个统一拦截器查看门口和当前角色，不够资格返回 403，没登录返回 401。
- **详细阐述**：`marketplace 根\annotation\RequireRole.java:15-20` 给注解设 `@Target({METHOD, TYPE})` 和 `@Retention(RUNTIME)`，运行时反射可读，值为一个 `RoleEnum`。`security\RoleInterceptor.java:15-46` 实现 `HandlerInterceptor.preHandle`：非 `HandlerMethod` 直接放行；有方法注解先读方法，没有读类注解（25-28 行），都没有不做角色校验；先依据 `UserContext.getUserId() == null` 给 401，再要求 `requireRole.value().value().equals(currentRole)`，不匹配给 403；`writeError`（48-53 行）直接设置 HTTP 状态和 JSON。**实际使用的只有 `marketplace 根\controller\ReportController.java:46,53` 的 `listAll`、`handle` 两条管理员接口**；注解可以标在类上，不代表项目所有 Controller 都标了。买卖双方/当事人是数据归属检查，不等于角色校验。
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
- **如何运用 & 底层逻辑**：注册位置在 `config\WebSecurityConfig.java:73-75`，`addInterceptor(new RoleInterceptor()).addPathPatterns("/api/**")`，且运行在 JWT 过滤器之后；比喻：门卫（过滤器）先盖章写身份，走廊再遇各房间贴着“仅管理员”的检查员（拦截器）。当前是**单角色精确匹配，不是 `hasAnyRole`**；管理员票不等于学生票，例如测试项目 `api_tests/test_permission.py:71-74` 断言管理员选课也 403（管理员不是 `student` 这个角色）。实际新增管理接口要在 `RoleInterceptor` 信任的 `UserContext` 填好后判断，并写正反路径测试（未登录 401、普通用户 403、目标角色 200）。
- **拆解项目后如何运用**：`ReportController.java:45-59` 用注解确保查看、处理全部举报仅 ADMIN；不加注解的 `report/mine` 走 `requireLogin()`。复用先设计“角色表 + 注解 + 运行时生效位置 + 异常状态码”，再看是否要按资源归属而不是单角色判断。当前短链项目没有这套 `RoleInterceptor`/`@RequireRole`，不要因为同仓就认为短链也有角色鉴权。

### 知识点：统一响应 Result、BusinessException 与全局异常处理
- **概述**：成功和失败都装成“编号、消息、数据”三格的相同信封；业务代码只管遇到错误就抛 `BusinessException`，由统一处理器决定 HTTP 状态码和回信内容。
- **详细阐述**：`marketplace 根/common/Result.java:11-38` 定义 `int code`、`String message`、`T data` 与静态 `success`/`fail`。现状是成功 `code=200`、`message="success"`、`data` 为泛型内容；失败 `fail(code,message)` 的 `data=null`。`common/BusinessException.java:10-22` 自带 `code`，无参消息构造默认 400；是 `RuntimeException` 便于 `@Transactional` 的回滚流程。`common/GlobalExceptionHandler.java:33-48` 的 `handleBusiness` 用 `ResponseEntity.status(toHttpStatus(e.getCode())).body(Result.fail(...))` 保持 **HTTP 状态与业务 code 对齐**（分别 401、403、404、409，其余业务码回退 400；这里的简称见 `Result.java:9` 注释）。校验错误、非法 JSON、路径类型不匹配、无路由、未知异常（同一文件 50-96 行）各归各：可行情况给 400/404，真系统异常给 500，并记录错误日志，**不将堆栈直接放前端**。
```java
// C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\java\com\resume\marketplace\common\GlobalExceptionHandler.java:33-38
@ExceptionHandler(BusinessException.class)
public ResponseEntity<Result<Void>> handleBusiness(BusinessException e) {
    log.warn("业务异常: {}", e.getMessage());
    return ResponseEntity.status(toHttpStatus(e.getCode()))
            .body(Result.fail(e.getCode(), e.getMessage()));
}
```
- **如何运用 & 底层逻辑**：需要“已达上限/非法限制”等可预期失败时，`throw new BusinessException(409, ...)`（如 `OrderServiceImpl.java:60-63`）；需要参数先行筛选时，Controller 的 `@Valid` 配合 DTO 约束，如 `dto/OrderCreateRequest.java:10-11`。类比：所有回复都套同款信封，前端只需学会读 `code/message/data`。**常见误区**：异常处理器只接住到达 Controller/MVC 的异常。JWT 过滤器和 `RoleInterceptor` 是更早的 Servlet/拦截层，`JwtAuthFilter` 不直接返回 401，`RoleInterceptor.writeError` 自己写响应；若请求路径不存在，会和 Advice 的处理范围不同。统一返回结构 ≠ 所有场景必有 `data`，`Void` 成功时可为 `null`；HTTP 状态、业务码、页面 JSON 要逐层对照。
- **拆解项目后如何运用**：看错误价格怎么校验，可参考 `dto/ProductRequest.java:26-28` 的 `@DecimalMin("0.01")`；返回结构用 `ProductController.java:31-33` 的 Result 信封。测试测试项目时可参考 `course-api-testing/api_tests/utils/assertions.py:11-33`：HTTP 状态用 `status_code`，业务错误的是 `detail`。Java 项目的业务异常正文是 JSON `message`；两处不是同一协议，不应假设字段一样。新项目先读 `response.status_code` 再按预期解析 `response.json()`，别只看 HTTP，也别只截取前 500 个字符猜响应。

### 知识点：MyBatis 映射、实体与条件更新（订单防脏改）
- **概述**：Java 方法描述“查订单/改状态”，XML 里写真正的 SQL；ResultMap 把表的 `created_at` 这类下划线列转成 Java 的 `createdAt`。更新状态时“WHERE 当前旧状态 = 预期旧状态”，防止两人同时操作把订单推错。
- **详细阐述**：`marketplace\src\main\resources\application.yml:27-34` 配置 `mapper-locations: classpath:mapper/*.xml`、实体别名包、`map-underscore-to-camel-case: true`、日志用 SLF4J。`mapper\OrderMapper.java:14-25` 声明 `int insert`、`Order findById`、`int updateStatus`，多个参数用 `@Param` 命名。XML `marketplace\src\main\resources\mapper\OrderMapper.xml:6-16` 的 `resultMap` 把列与属性一一映射，`insert`（18-22 行）用 `#{orderNo}` 等占位符（预编译参数而非字符串拼 SQL）并 `useGeneratedKeys="true" keyProperty="id"` 回填主键。关系映射像“数据库表格 → Java 对象”的对照表；`entity\Order.java` 是这种对象形状，`dto\OrderVO.java` 是发回前端的形状。**实体不等于 API DTO**：`entity\User.java:13-18` 甚至有凭据字段，而 `dto\LoginResponse.java:6-12` 只发 token 和公开用户字段。
```xml
<!-- C:\UGit\portfolio\campus-marketplace-java\marketplace\src\main\resources\mapper\OrderMapper.xml:32-36 -->
<update id="updateStatus">
    UPDATE orders
    SET status = #{to}
    WHERE id = #{id} AND status = #{expectedFrom}
</update>
```
- **如何运用 & 底层逻辑**：`service/impl/OrderServiceImpl.java:118-127` 先用 `OrderStatus.canTransitTo(target)` 判断 **PENDING → PAID → COMPLETED**、**PENDING/PAID → CANCELED** 等合法流转（实现见 `enums/OrderStatus.java:39-55`，终态不再允许变更），再 `orderMapper.updateStatus(orderId, from.name(), target.name())`；返回受影响行数为 0 就抛“订单状态已变更”。**不是先查再盲改**：SQL 只认实际行仍是预期旧状态才改，接口体现的是乐观条件更新（把状态当版本条件，不是单独的 version 字段）。下单时 `ProductMapper.xml:92-95` 的 `UPDATE product SET status='SOLD' WHERE id=#{id} AND status='ON_SALE'` 也只让一位买家把在售改为已售，受影响零行就返回冲突；取消后 `ProductMapper.xml:97-100` 把 SOLD 回补 ON_SALE（调用 `OrderServiceImpl.java:129-132`），这些多步在 `@Transactional` 内协调。另见 `ProductMapper.xml:50-83` 以 `<where>`/`<if>` 拼接可选过滤，`LIMIT #{offset},#{size}` 分页。类比：只有票上还印着“待取”才允许把票撕给“已取”，两个人拿同一旧票，只有第一张在柜台有效。**应用注意**：该方法里有调用 `toVO(requireOrder(orderId))` 再取最新状态；并发还可有多线程或重放，需事务隔离、锁/再校验等生产设计来加强，不能把一条条件 UPDATE 说成解决一切并发。
- **拆解项目后如何运用**：先写 `OrderMapper.java` 方法及参数名，再在 `OrderMapper.xml` 写同 id 的 SQL；如果订单是历史，`OrderServiceImpl.java:65-70` 会在生成订单时将商品价格快照进 `amount`，商品改价不影响旧单。新项目特别小心金额（`BigDecimal`/数据库 `DECIMAL`，不要用浮点直接算）和唯一键（`OrderServiceImpl.java:71-85` 撞订单号最多重试三次，注释也说明换数据库重试处理复杂）。数据结构在 `marketplace\src\main\resources\schema.sql:52-68`，下单与状态约束可对照 `OrderMapper.xml:32-36` 和 `ProductMapper.xml:93-104`，用于理解为什么更新要带旧状态条件。

### 知识点：Base62 短码算法、冲突重试与“读时 + 定时”过期清理
- **概述**：用适合放进网址的 62 个字母数字，把随机整数转成短码，并保存“短码 → 原网址、到期时间、访问数”；到期就不跳转，另每小时扫库删旧记录。
- **详细阐述**：`campus-marketplace-java/shortlink/src/main/java/com/resume/shortlink/util/Base62.java:12-15,26-59` 的字母表是 `0-9A-Za-z`，基数 62。`encode` 取余选字符、除 62 缩小数字、逆序拼接；0 特判为 `"0"`，负数抛异常。下方官方自测 `Base62Test.java:18-23` 含 `Base62.decode(Base62.encode(n)) == n`，类比：换一种“62 进制数制”表达同一个编号；它不是加密/哈希不会保证唯一。`service/impl/ShortUrlServiceImpl.java:75-77,143-170` 才是生成入口：`SecureRandom.nextLong() & Long.MAX_VALUE` 得非负随机值，`Base62.encode` 后不足 6 位补前导 `'0'`，过长则 `substring(0,length)` 截断；**截断会损失信息量，不能据 encode/decode 可逆就以为随机出来的最终短码可解码回原随机数**。`shortlink/src/main/resources/application.yml:20-26` 规定长度 6、默认 30 天、域名前缀。
```java
// C:\UGit\portfolio\campus-marketplace-java\shortlink\src\main\java\com\resume\shortlink\util\Base62.java:34-39
while (num > 0) {
    int rem = (int) (num % BASE);
    sb.append(ALPHABET.charAt(rem));
    num = num / BASE;
}
return sb.reverse().toString();
```
- **如何运用 & 底层逻辑**：`Base62.decode`（45-58 行）用 `num = num * BASE + value` 还原，非法字符抛错，还做 `Long.MAX_VALUE` 上限的溢出校验（`Base62Test.java:31-38` 验证了非法输入）。短链创建 `ShortUrlServiceImpl.java:49-107` 只接受含主机的 `http/https` URL（52-62 行）；自定义短码用正则限定 1–16 位字母数字并排除 `error`/`api`（65-73 行），先 `existsByCode` 是给用户友好提示，真正保证并发唯一靠短码唯一索引和捕获 `DuplicateKeyException` 重试（88-101 行；字段约束见 `shortlink\src\main\resources\schema.sql:10-19`）。**过期有两层**：`resolve`（110-120 行）先查，不存在给 404；`expireAt.isBefore(now)` 时给 410 且不增长计数，否则递增计数并 `sendRedirect`（`controller\ShortUrlController.java:51-65`，302）。`service\impl\ShortUrlCleanupTask.java:17-34` 由 `@Scheduled(cron = "0 0 * * * *")` 每小时整点调 `deleteExpired(LocalDateTime.now())`，该启动入口 `shortlink\src\main\java\com\resume\shortlink\ShortlinkApplication.java:13-19` 有 `@EnableScheduling`。`repository\ShortUrlRepository.java:70-73,82-85` 用 `access_count = access_count + 1` 原子自增、`DELETE ... WHERE expire_at < ?` 清理。**访问时验过期保障安全性，定时清扫像每小时收走过期券、释放储物柜；即使还没扫走，到期的券访问时也会被拒。**本服务没有创建短链的登录或角色校验，不能直接用于生产。
- **拆解项目后如何运用**：逻辑链 `Base62Test` 纯工具单测 → `ShortUrlServiceImpl.create` 出码 → `ShortUrlRepository` 持久化 → `ShortUrlController` 生成/统计/跳转 → `ShortUrlCleanupTask` 定时删。复用先分“可预测发号器（顺序自增可还原，但需分配器/唯一索引）”与“随机短码（无顺序、需冲突处理）”；本项目明确用随机 + 唯一索引 + 重试。新项目用 MySQL 时注意时间与时区、唯一索引、到期时间索引与多实例部署下定时任务重复触发（当前单项目无分布式锁）。`ShortUrlController.java:41-46` 的 stats 还能查询已过期短链（只读统计，不重定向）；`resolve` 过期判定用 `expireAt.isBefore(now)`，只有严格早于当前时间才在该判断中过期，恰好等于由数据库时间精度和后续几毫秒的自然推进决定，清理 SQL 则用 `< now`。

## 三、自动化测试

### 知识点：pytest + requests 接口自动化：真后端子进程、数据隔离、自写 HTML 报告
- **概述**：把“起一个真实的选课后端 → 发真 HTTP 请求 → 断言 → 收服务器、清数据 → 生成人类能读的报告”串成可重跑的套件，而不是开一个假客户端。
- **详细阐述**：`course-api-testing/api_tests/conftest.py:40-46` 先读 `API_BASE_URL` 和 `USE_EXTERNAL`；`USE_EXTERNAL=1` 时 pytest 以 `UsageError` 拒绝运行，并说明“会重建表不对外部服务执行”。用 `tempfile.TemporaryDirectory` 建会话隔离 SQLite 文件，设置 `COURSE_DATABASE_URL` 环境变量，让子进程继承同库。`session` 级 `base_url` fixture（60-100 行）取空闲端口，通过 `subprocess.Popen([sys.executable, "-m", "uvicorn", "course_api.main:app", ...])` 启动后端，轮询 `GET /api/courses`，超时报错并指向 `reports/uvicorn.log`，yield 后终止与等待。它是**本机真实 HTTP，不是 FastAPI TestClient**。`http` fixture（103-109 行）提供每测试一个 `requests.Session`；`_reset_db_before_each`（112-122 行）在测试进程里对同一库 `drop_all/create_all/seed_data`；`student/teacher` 用 UUID 注册全新隔离用户，`admin` 用种子账号登录（128-157 行），这样数据不会互抢。
```python
# C:\UGit\portfolio\course-api-testing\api_tests\conftest.py:43-46
    raise pytest.UsageError("本套件会重建表，禁止对外部服务执行。请取消 USE_EXTERNAL；套件自动创建临时 SQLite 和本地服务。")
# 在任何测试模块 import course_api 前绑定隔离库；子进程继承同一地址。
_test_database = tempfile.TemporaryDirectory(prefix="course-api-tests-")
os.environ["COURSE_DATABASE_URL"] = "sqlite:///" + (Path(_test_database.name) / "course.db").as_posix()
```
- **如何运用 & 底层逻辑**：`api_tests/client.py:11-23,26-63` 的 `ApiClient` 统一拼 URL、加 `Authorization: Bearer …`，业务测试用 `enroll()` 等不直接重复写地址；`utils/assertions.py:11-33` 对比期望/实际并附响应正文，失败更容易诊断。负面测试要断言**状态码 + 业务关键词**；如 `api_tests/test_capacity.py:41-54` 容量满 409、“容量已满”；`test_conflict.py:35-41` 时间冲突 409；“相邻不重叠”在 59-69 行应成功。`test_auth.py:23-31` 用 `@pytest.mark.parametrize` 把同一测试展开成多组参数；`test_permission.py:26-59` 区分学生、教师、管理员可/不可调用，不只测成功接口。数据库级断言 `utils/db_check.py:13-36` 能检查 `enrollments` 的行数与课程 `enrolled` 数值；`test_capacity.py:75-105` 的线程池并发选 `capacity=1` 的课时，要恰好 1 个 200、7 个 409 且库中 `enrolled==1`。类比：给真餐厅打电话订餐（真服务）、每位客人新桌（会话数据），吃后再查小票和库房（API+DB）。`api_tests/test_auth.py:82-97` 的密码哈希断言直接读手工的 `course.db`，而测试默认使用隔离库；它自己的注释也提醒仅在本地子进程模式有效，复用时要确保断言指向实际被测库。
- **拆解项目后如何运用**：报告用 pytest hooks 而非第三方模板：`conftest.py:163-211` 的 `pytest_runtest_makereport` 按 call/setup/teardown 收集结果、断言详情，去重同一 nodeid，用 `ReportCollector` 保存；`214-224` 会话结束 `render_report()`，打印路径；`api_tests/report_builder.py:20-41` 汇总 total/passed/failed/skipped，**failed 包含 failed+error**，通过率分母含 skipped；`report_builder.py:48-99` 用 `html.escape` 把内容放单文件表格，输出默认 `reports/report.html`（本次未运行测试、未逐项核对生成报告的当前数字）。`run_tests.ps1:13,19` 传 `exit $LASTEXITCODE`，避免失败脚本假绿。新项目先复用“隔离/清理/可诊断失败”结构，再接入 CI；不要把“HTTP 调了成功”当作“数据真入库”，也不要把会 drop 表的重置逻辑指向外部服务。

### 知识点：Selenium Page Object Model（POM）冒烟测试与失败截图
- **概述**：Selenium 让浏览器替人点击、输入；POM 把“登录页的输入框/登录动作”“博客页的发布/搜索/编辑/删除”做成页面类，测试只读业务步骤和结果，不把满屏 `find_element` 散落到每条用例。
- **详细阐述**：`course-api-testing/web_smoke/pages/base_page.py:8-22` 的 `BasePage` 存 driver，提供 `open(path)`、`page_title`、`page_source`；`pages/login_page.py:11-37` 的 `LoginPage.login` 按 `name` 查用户名/密码输入框、按 xpath 点 `/login` 的提交按钮，不做结果断言，另有 `wait_logged_in`、`wait_login_failed`。`pages/blog_page.py:8-73` 的 `BlogPage` 封装 `publish/search/click_edit/edit_and_save/click_delete`，例如 `click_delete` 点到 `href` 含 `javascript:del` 的链接，等 alert 出现、接受、等原文章从页面消失。页面类负责操作，下方测试文件示例先调用页面方法，再断言页面结果。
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
- **如何运用 & 底层逻辑**：`web_smoke/conftest.py:29-56` 的 `blog_server` 是 **function 级**，每个测试新起 `blog_app.py` 子进程，轮询 `127.0.0.1:8001` 后 yield，结束 terminate/kill；`reset_server_state` 用 `/logout`（59-71 行）给状态隔离兜底。`browser` fixture（74-112 行）先找 Edge，失败再 Chrome，加 headless/no-sandbox/window-size 等参数，设置 5 秒隐式等待，yield 后 `quit()`；`selenium` 缺失就 skip，不假装通过。`pytest_runtest_makereport`（115-128 行）在** call 阶段失败**时 `driver.save_screenshot` 落盘到 `web_smoke/screenshots/<case>.png`。浏览器启动失败在 fixture setup 阶段，不等同 call 失败，按源码的钩子不会走这个 call 失败截图分支。**等待要显式**：`pages/blog_page.py:13-18` 发布后等新标题，24-29 行搜索后等 URL 含 `q=`，64-72 行删除前等 alert 且处理后等标题消失；`pages/login_page.py:21-34` 同理。没有这些等待会读到旧页面，像拍张“刚按完门铃门还没开”的照片。隐式等待是查元素时最多等多久，显式等待是某个业务条件真的出现；两者组合时具体等待上限以当前 Selenium 行为为准。`tests/test_blog_smoke.py:15-19` 的 `logged_in_browser` 先登录；22-65 行覆盖登录、错误密码登录、发布、搜索、编辑、删除，断言页中能看到“已登录”“登录失败”或文章标题出现/消失。类比：页面对象是标好按钮的遥控器，测试写的是“按流程办事”，换个样式只需改遥控器里的定位。
- **拆解项目后如何运用**：可只挑核心链路的冒烟（本项目的 `web_smoke/README.md:4-6,48-56` 列了路径与断言），不要把所有数据都塞到 UI 测；功能用接口回归更快更早暴露问题，Selenium 验证浏览器和用户真的能走通。复用 POM 时坚持页面类只操作、测试类负责断言，每次新起隔离或重置 SUT，关键跳转/异步操作显式等待，失败留截图；源代码中的 xpath 用了字面量标题，用户输入含引号等特殊字符时要先参数化/转义，不能直接复制到生产测试而忽视注入风险。

> 备注：上述代码块均摘自磁盘对应行号，若长代码复用时优先按路径再核对当前源码；特别注意 Vue 的本地 Mock 成功码是 `0`，Spring 的 Result 成功码是 `200`，同步到新项目要统一协议；测试项目是另一个 FastAPI 选课被测系统，业务码与界面操作别直接套二手交易。

**小结**：涵盖 Vue 状态路由请求图表、Spring 分层鉴权异常 MyBatis、Base62 短链清理、pytest/Selenium 自动化，共 13 个知识点。

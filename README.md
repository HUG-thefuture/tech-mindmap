# 🧠 小白技术思维导图 · 知识图谱

> 从磁盘上真实项目的源码里提炼出的技术知识图谱，**小白也能看懂**。
> 按「领域 → 子类 → 知识点 → 四步讲解」递归组织，覆盖 5 大领域、56 个知识点、306 个树节点。

## ✨ 在线看

- **交互版（推荐）** 👉 https://hug-thefuture.github.io/tech-mindmap/mindmap.html
- **仓库主页**：https://github.com/HUG-thefuture/tech-mindmap
- **Markdown 版**：`mindmap.md`（可离线/打印/复制）

## 🎨 它长什么样

像主流思维导图（XMind / MindMeister）一样：

- **5 大领域各有专属色系**：后端蓝 / AI Agent 紫 / 知识库青绿 / 前端·Java·测试橙 / 大型项目粉
- 节点是彩色圆角胶囊，连线是彩色贝塞尔曲线，层级越深颜色越浅
- 可**拖拽平移、滚轮缩放**，点击节点在右侧看讲解
- 顶部支持 **搜索定位 / 全部展开 / 全部折叠 / 重置视图 / 导出 Markdown**

## 🧭 结构：递归多节点树

```
🧠 小白技术思维导图
└── 领域（5 个，各有专属色）
    └── 子类（20 个）
        └── 知识点（56 个）
            ├── ① 一句话看懂      （生活类比，零基础也能懂）
            ├── ② 详细阐述        （是什么、为什么、真实代码节选）
            ├── ③ 底层逻辑 & 怎么用（原理 + 生活类比）
            └── ④ 项目里怎么用的  （真实文件路径 + 复用方法）
```

> 每个知识点下都挂着 4 个子节点，点 `+` 逐级展开。

## 📚 覆盖的技术栈（取自真实源码）

| 领域 | 知识点 | 来源项目 |
|---|---|---|
| **后端开发 · Python/FastAPI**（12） | 路由注册、依赖注入、Pydantic 校验、SQLAlchemy 2.0、DB 会话、PBKDF2 口令哈希、JWT、角色权限 401/403、状态机、时段冲突校验、分页聚合、pytest + Docker | `campus-lab-reserve` |
| **AI 应用 · Agent 智能体**（10） | ReAct 循环、工具注册表、参数校验、写操作确认门、JSON Action 协议、可插拔 LLM、滑动窗口与槽位、SQLite 持久化、FastAPI 接口层、自动化评测 | `campus-study-agent` / `agent-eval` |
| **AI 应用 · 知识库与工作流**（9） | RAG、Markdown 切分、TF-IDF 向量化、向量索引持久化、余弦检索与拒答阈值、引用来源、评测矩阵、结构化抽取工作流、Dify DSL | `course-kb-qa` / `ai-workflow-toolkit` |
| **前端 / Java / 测试**（13） | Vue 3 + Vite + Pinia、Axios 401 封装、路由守卫、ECharts、Spring Boot 分层、JWT 过滤器 + ThreadLocal、@RequireRole、统一响应、MyBatis 条件更新、Base62 短链、pytest 接口测试、Selenium POM | `campus-events-vue` / `campus-marketplace-java` / `course-api-testing` |
| **大型项目工程化**（12） | Koa 洋葱中间件、Sequelize 事务、RBAC、全局错误处理、增量迁移、Docker + Nginx、Vue2 权限菜单、FastAPI 分层、SQLAlchemy 会话与事务、采集管道、request_id 日志、配置管理 | `-SGGFGW` / `SQ_liaowang` |

## 🚀 快速开始

```bash
git clone https://github.com/HUG-thefuture/tech-mindmap.git
cd tech-mindmap
# 双击 mindmap.html 即可在浏览器打开
```

也可以直接用 GitHub Pages / 任意静态托管访问 `mindmap.html`。

## 📁 文件说明

| 文件 | 说明 |
|---|---|
| `mindmap.html` | 交互式思维导图（自包含单文件，无外部依赖） |
| `mindmap.md` | Markdown 版（四步讲解全文） |
| `知识笔记/` | 5 份原始源码拆解笔记 |
| `速查卡_手写代码.md` | 15 个可手写代码骨架 + 易错点 |
| `阅读路线.md` | 9 步从零到能写的学习路径 |

## 🧩 设计说明

- 数据结构是**递归节点** `{name, type, color, children?, detail?}`，布局 / 折叠 / 选中 / 搜索全部递归实现，不写死层级
- 初始展开到子类层（26 个节点一屏可见），点 `+` 逐级展开到知识点与四步子节点
- 内容全部取自真实项目源码，代码节选都标注了 `文件路径:行号`

---

<sub>持续构建中 · 欢迎 Star ⭐</sub>

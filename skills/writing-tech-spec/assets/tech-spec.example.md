---
status: done
created_at: YYYY-MM-DD
updated_at: YYYY-MM-DD
---

# 技术规格文档：{项目名称}

> 目标读者：编码智能体。本文档只描述业务逻辑架构，界面设计见 ui-spec.md。

---

## 1. 技术栈

| 层级 | 技术 | 版本 | 选型理由 |
|------|------|------|----------|
| 前端 | {纯 HTML+JS / React / Vue / Svelte} | {版本} | {复杂度评估：简单页面不用框架，复杂交互用框架} |
| 后端 | {语言 + 框架，如 Python+FastAPI} | {版本} | {异步支持、类型提示、生态成熟度} |
| 数据库 | {SQLite / PostgreSQL} | {版本} | {单机用 SQLite，多用户高并发用 PG} |
| ORM | {SQLAlchemy / Drizzle / Prisma} | {版本} | {与后端语言配套} |
| 缓存 | 无 | - | {当前无高频缓存需求，后续如需引入 Valkey} |
| 部署 | {Docker / Podman} | {版本} | {用户基础设施选择} |
| 反向代理 | {Caddy / Nginx} | {版本} | {自动 HTTPS / 用户已有技能栈} |

**未选技术**：
- {替代方案A}：{不选原因}
- {替代方案B}：{不选原因}

---

## 2. 系统架构

### 2.1 架构图

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  {客户端A}   │     │  {客户端B}    │     │  {管理端}    │
│ {浏览器/...} │     │ {App/浏览器}  │     │ {浏览器}     │
└──────┬──────┘     └──────┬───────┘     └──────┬──────┘
       │                   │                    │
       └───────────────────┼────────────────────┘
                           │ HTTPS
                    ┌──────┴──────┐
                    │  {Caddy}     │
                    │  反向代理     │
                    └──────┬──────┘
                           │
                    ┌──────┴──────┐
                    │  {后端服务}   │
                    │  {FastAPI}   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
         ┌────┴───┐  ┌────┴────┐  ┌───┴─────┐
         │{SQLite}│  │{外部服务}│  │{静态文件} │
         │{数据}  │  │{API}    │  │{目录}    │
         └────────┘  └─────────┘  └─────────┘
```

### 2.2 模块划分

| 模块（文件路径） | 职责 | 对应 PRD 功能 |
|-----------------|------|--------------|
| `api/{模块A}.py` | {某类角色的操作端点} | PRD §3.1 {功能名} |
| `api/{模块B}.py` | {另一类操作端点} | PRD §3.2 {功能名} |
| `api/admin.py` | {管理后台端点} | PRD §3.4 {功能名} |
| `services/{服务A}.py` | {外部服务封装} | PRD §3.1/3.3 {功能名} |
| `services/{服务B}.py` | {业务逻辑封装} | PRD §3.2 {功能名} |
| `models.py` | {数据模型定义} | PRD §5 数据模型 |
| `templates/` | {HTML 模板（如服务端渲染）} | - |

### 2.3 数据流

**{核心业务链路 A}**：
1. {角色A} → {操作}（`{METHOD} {PATH}`）
2. `{api/{模块}}` → 校验输入 → 调用 `{services/{服务}}`
3. `{services/{服务}}` → 调用外部 API / 写数据库
4. 返回响应 → {角色A} 收到确认
5. 异步通知 {角色B}（如有）

**{核心业务链路 B（带状态流转）}**：
1. {角色B} → {操作}（`{METHOD} {PATH}/{id}/{action}`）
2. `{api/{模块}}` → 加载实体 → 校验状态合法性 → 更新状态
3. 持久化到数据库 → 记录状态变更日志
4. 触发副作用（发送通知 / 更新关联数据）
5. 返回新状态给 {角色B}

---

## 3. 数据模型

### 3.1 数据库选型

{SQLite/PostgreSQL}。理由：{单机零配置/多用户并发/与部署环境匹配}。

### 3.2 Schema

```sql
-- {实体A：主业务实体}
CREATE TABLE {entity_a} (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    {unique_field} VARCHAR(N) NOT NULL,          -- {业务唯一标识}
    {status_field} VARCHAR(20) NOT NULL
        CHECK({status_field} IN ('{状态1}', '{状态2}', '{状态3}')),
    {fk_field} INTEGER NOT NULL
        REFERENCES {关联表}(id),
    {flag_field} BOOLEAN NOT NULL DEFAULT FALSE, -- {业务标记}
    {url_field} VARCHAR(255),                    -- {外部地址}
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME,

    UNIQUE({unique_field})
);
CREATE INDEX idx_{entity_a}_{status} ON {entity_a}({status_field});
CREATE INDEX idx_{entity_a}_{fk} ON {entity_a}({fk_field});

-- {实体B：关联实体}
CREATE TABLE {entity_b} (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    {entity_a}_id INTEGER NOT NULL
        REFERENCES {entity_a}(id),
    {text_field} VARCHAR(N) NOT NULL,            -- {业务字段}
    {optional_field} VARCHAR(N),                 -- {可选字段}
    {note_field} TEXT,                           -- {长文本}
    {status_field} VARCHAR(20) NOT NULL
        CHECK({status_field} IN ('{状态A}', '{状态B}')),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    {timestamp_field} DATETIME,                  -- {某业务时间点}
    {ended_by_field} VARCHAR(20),                -- {操作人/触发源}
    {count_field} INTEGER NOT NULL DEFAULT 0,    -- {计数器}

    FOREIGN KEY ({entity_a}_id) REFERENCES {entity_a}(id)
);
CREATE INDEX idx_{entity_b}_{entity_a} ON {entity_b}({entity_a}_id);
CREATE INDEX idx_{entity_b}_{status} ON {entity_b}({status_field});
CREATE INDEX idx_{entity_b}_created ON {entity_b}(created_at);

-- {实体C：配置/凭证}
CREATE TABLE {entity_c} (
    id INTEGER PRIMARY KEY CHECK(id = 1),        -- 单条记录
    {hash_field} VARCHAR(255) NOT NULL,          -- bcrypt 哈希
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 3.3 软删除策略

硬删除。理由：{业务数据量小 + 有日志记录，无需软删除} / 软删除（deleted_at）。理由：{需要数据审计}。

### 3.4 迁移策略

{Alembic/其他}。应用启动时自动执行 `{迁移命令}`。

---

## 4. API 设计

### 4.1 端点清单

| 方法 | 路径 | 描述 | 权限 |
|------|------|------|------|
| POST | /api/{资源A} | 创建资源 | 公开 |
| GET | /api/{资源A}/{id} | 查询资源 | 公开 |
| PUT | /api/{资源A}/{id}/{子资源} | 更新子资源 | 公开 |
| POST | /api/{资源B} | 创建关联资源 | 公开 |
| GET | /api/{资源B}/{id} | 查询详情 | 公开 |
| POST | /api/{资源B}/{id}/{动作} | 执行业务动作 | 公开 |
| POST | /api/admin/login | 管理登录 | 公开 |
| GET | /api/admin/{资源} | 后台查询 | 管理员 |
| GET | /{短链接}/{code} | 页面渲染入口 | 公开 |
| GET | /health | 健康检查 | 公开 |

### 4.2 详细定义

#### {创建某资源}

**请求**：
```
POST /api/{resource}
Content-Type: application/json

{
    "{field_1}": "{string}",     -- 必填：{说明}
    "{field_2}": "{string}",     -- 必填：{说明}
    "{field_3}": "{string}"      -- 可选：{说明}
}
```

**响应（成功 201）**：
```json
{
    "data": {
        "id": 0,
        "{field_1}": "",
        "{field_2}": "",
        "{status}": "{初始状态}",
        "{url}": "https://{domain}/{resource}/{id}"
    }
}
```

**响应（错误 404）**：
```json
{
    "error": {
        "code": "{RESOURCE_NOT_FOUND}",
        "message": "{人类可读的错误信息}"
    }
}
```

**响应（错误 422）**：
```json
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "{字段名} 格式不正确"
    }
}
```

#### {执行业务动作（状态变更）}

**请求**：
```
POST /api/{resource}/{id}/{action}
```

**响应（成功 200）**：
```json
{
    "data": {
        "id": 0,
        "{status}": "{新状态}",
        "{timestamp}": "2026-01-01T00:00:00+08:00"
    }
}
```

**响应（错误 409）**：
```json
{
    "error": {
        "code": "INVALID_STATE",
        "message": "当前状态不允许执行该操作"
    }
}
```

#### {管理登录}

**请求**：
```
POST /api/admin/login
Content-Type: application/json

{
    "{credential}": "{value}"
}
```

**响应（成功 200）**：
```json
{
    "data": {
        "token": "{jwt}"
    }
}
```

**响应（错误 401）**：
```json
{
    "error": {
        "code": "INVALID_CREDENTIALS",
        "message": "密钥无效"
    }
}
```

---

## 5. 安全设计

### 5.1 认证

| 端点类型 | 方案 | 理由 |
|----------|------|------|
| 管理后台 | Bearer JWT | 无状态，适合单管理员场景 |
| 公开端点 | 无认证 | 业务流程不需要登录 |
| 防枚举 | URL 含随机 token | 替代传统认证，降低使用门槛 |

### 5.2 授权矩阵

| 角色 | 可访问端点 |
|------|-----------|
| 公开 | 所有非 /api/admin/* 端点 |
| 管理员 | /api/admin/*（需 Bearer Token） |

### 5.3 数据保护

| 数据类型 | 保护方式 |
|----------|----------|
| 管理密钥 | bcrypt 加盐哈希，不存明文 |
| 传输数据 | TLS（反向代理处理） |
| 用户隐私字段 | 后台展示脱敏 |

### 5.4 输入校验

- SQL 注入 → ORM 参数化查询，不用原生 SQL
- XSS → 模板自动转义，不直接渲染用户输入
- CSRF → 无状态 API，不受 CSRF 影响
- {业务字段A} → {校验规则}
- {业务字段B} → {校验规则}

---

## 6. 部署方案

### 6.1 目录结构

```
{project}/
├── {app_src}/
│   ├── __init__.py
│   ├── main.py              # FastAPI 入口
│   ├── models.py            # SQLAlchemy 模型
│   ├── database.py          # 连接 + 会话管理
│   ├── config.py            # 环境变量读取
│   ├── api/
│   │   ├── {module_a}.py    # {职责}
│   │   ├── {module_b}.py    # {职责}
│   │   └── admin.py         # 管理后台
│   ├── services/
│   │   ├── {service_a}.py   # {职责}
│   │   └── {service_b}.py   # {职责}
│   └── templates/           # HTML 模板（Jinja2）
├── {migrations}/            # Alembic 迁移
├── {static}/                # 静态文件（二维码等）
├── Containerfile            # 镜像构建
├── compose.yaml             # Podman Compose
├── requirements.txt         # Python 依赖
└── .env.example             # 环境变量模板
```

### 6.2 容器化配置

**Containerfile**：
```dockerfile
FROM {base_image}:{version}
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN mkdir -p /app/{static_dir}
EXPOSE {port}
CMD ["sh", "-c", "{migrate_cmd} && {start_cmd}"]
```

**compose.yaml**：
```yaml
services:
  {service}:
    build:
      context: .
      dockerfile: Containerfile
    container_name: {name}
    ports:
      - "127.0.0.1:{host}:{container}"
    volumes:
      - ./{data}:{container_data}
      - ./{static}:{container_static}
    environment:
      - {ENV}=${{VAR}}
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:{port}/health')"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

### 6.3 环境变量

| 变量名 | 必填 | 默认值 | 说明 | 敏感 |
|--------|------|--------|------|------|
| {DATABASE_URL} | 否 | {默认} | 数据库连接 | 否 |
| {ADMIN_PASSWORD} | **是** | - | 管理密钥 | **是** |
| {SECRET_KEY} | 否 | auto | JWT 签名 | **是** |
| {LOG_LEVEL} | 否 | INFO | 日志级别 | 否 |
| {TIMEOUT} | 否 | 10 | 外部 API 超时 | 否 |

### 6.4 健康检查

端点：`GET /health`
检查逻辑：查询 `SELECT 1` 验证数据库连接，返回 `{"status": "ok", "database": "connected"}`。

---

## 7. 测试策略

### 7.1 测试分层

| 类型 | 范围 | 工具 |
|------|------|------|
| 单元测试 | services 层业务逻辑 | pytest |
| 集成测试 | API 端点 + 数据库 | pytest + TestClient |
| E2E测试 | 核心业务流程 | 如有需要再引入 |

### 7.2 核心测试场景

- 创建资源 → 验证数据库记录 + 字段值 + 初始状态
- 状态流转（合法）→ 验证新状态 + 副作用（通知/日志）
- 状态流转（非法）→ 验证 409 + 状态不变
- 外部服务失败 → 验证降级行为（不阻塞主流程 + 记录失败）
- 管理登录（正确凭证）→ 验证 JWT 返回
- 管理登录（错误凭证）→ 验证 401 + 不泄露具体原因
- 催促频率限制 → 验证 10 分钟内重复请求被拒绝
- 超时自动推进 → 验证定时任务在 X 分钟后触发状态变更

---

## 8. 风险与缓解

| 风险 | 影响 | 概率 | 缓解 |
|------|------|------|------|
| {外部服务不可用} | 高 | 低 | 失败记录日志，不阻塞主流程 |
| {SQLite 并发} | 中 | 中 | WAL 模式，单机场景足够 |
| {密钥泄露} | 高 | 低 | bcrypt 哈希 + 定期更换建议 |
| {静态文件膨胀} | 低 | 低 | 定期清理任务 |

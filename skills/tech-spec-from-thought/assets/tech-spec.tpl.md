---
status: draft
created_at: YYYY-MM-DD
updated_at: YYYY-MM-DD
---

# 技术规格文档：{项目名称}

> 目标读者：编码智能体。本文档只描述业务逻辑架构，界面设计见 ui-spec.md。

---

## 1. 技术栈

| 层级 | 技术 | 版本 | 选型理由 |
|------|------|------|----------|
| 前端 | {技术} | {版本} | {Why + Why not 替代方案} |
| 后端 | {技术} | {版本} | {Why + Why not 替代方案} |
| 数据库 | {技术} | {版本} | {Why + Why not 替代方案} |
| ORM | {技术} | {版本} | {Why + Why not 替代方案} |
| 缓存 | {技术或无} | {版本} | {Why + Why not 替代方案} |
| 部署 | {技术} | {版本} | {Why + Why not 替代方案} |
| 反向代理 | {技术} | {版本} | {Why + Why not 替代方案} |

---

## 2. 系统架构

### 2.1 架构图

```
{文本架构图：客户端 → 反向代理 → 后端 → 数据库/外部服务}
```

### 2.2 模块划分

| 模块（文件路径） | 职责 | 对应 PRD 功能 |
|-----------------|------|--------------|
| {路径} | {职责} | {PRD 章节} |
| {路径} | {职责} | {PRD 章节} |

### 2.3 数据流

**{主链路名称}**：
1. {触发方} → {入口端点}
2. {模块A} → {处理步骤}
3. {模块B} → {处理步骤}
4. {持久化/外部调用}
5. {响应返回路径}

---

## 3. 数据模型

### 3.1 数据库选型

{选型 + 理由}

### 3.2 Schema

```sql
-- {表A}
CREATE TABLE {table} (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    {field} {type} {constraint}, -- {说明}
    {status} VARCHAR(N) NOT NULL CHECK({status} IN ('{s1}', '{s2}')),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE({field})
);
CREATE INDEX idx_{table}_{field} ON {table}({field});

-- {表B}
CREATE TABLE {table} (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    {fk} INTEGER NOT NULL REFERENCES {tableA}(id),
    {field} {type} {constraint},
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_{table}_{fk} ON {table}({fk});
```

### 3.3 软删除策略

{deleted_at / 硬删除 + 理由}

### 3.4 迁移策略

{工具 + 启动方式}

---

## 4. API 设计

### 4.1 端点清单

| 方法 | 路径 | 描述 | 权限 |
|------|------|------|------|
| {METHOD} | {PATH} | {描述} | {角色} |

### 4.2 详细定义

#### {端点名称}

**请求**：
```
{METHOD} {PATH}
Content-Type: application/json

{
    "{field}": "{type}"
}
```

**响应（成功 {STATUS}）**：
```json
{
    "data": {
        "{field}": "{type}"
    }
}
```

**响应（错误 {STATUS}）**：
```json
{
    "error": {
        "code": "{CODE}",
        "message": "{message}"
    }
}
```

---

## 5. 安全设计

### 5.1 认证

| 端点类型 | 方案 | 理由 |
|----------|------|------|
| {类型} | {方案} | {理由} |

### 5.2 授权矩阵

| 角色 | 可访问端点 |
|------|-----------|
| {角色} | {端点列表} |

### 5.3 数据保护

| 数据类型 | 保护方式 |
|----------|----------|
| {类型} | {方式} |

### 5.4 输入校验

- {注入类型} → {防护措施}
- {业务字段} → {校验规则}

---

## 6. 部署方案

### 6.1 目录结构

```
{project}/
├── {app_dir}/
│   ├── main.{ext}          # 应用入口
│   ├── models.{ext}        # 数据模型
│   ├── database.{ext}      # 连接管理
│   ├── config.{ext}        # 配置读取
│   ├── api/
│   │   ├── {module}.{ext}
│   │   └── {module}.{ext}
│   └── services/
│       ├── {service}.{ext}
│       └── {service}.{ext}
├── {migrations}/           # 迁移文件
├── {static}/               # 静态文件
├── {Containerfile}         # 容器构建
├── {compose_file}          # 编排配置
└── .env.example
```

### 6.2 容器化配置

{Containerfile + compose 文件}

### 6.3 环境变量

| 变量名 | 必填 | 默认值 | 说明 | 敏感 |
|--------|------|--------|------|------|
| {VAR} | 是/否 | {值} | {说明} | 是/否 |

### 6.4 健康检查

端点：`GET /health`
检查逻辑：{描述}

---

## 7. 测试策略

### 7.1 测试分层

| 类型 | 范围 | 工具 |
|------|------|------|
| 单元测试 | {范围} | {工具} |
| 集成测试 | {范围} | {工具} |
| E2E测试 | {范围} | {工具} |

### 7.2 核心测试场景

- {场景1：描述输入 → 预期行为 → 断言点}
- {场景2：描述输入 → 预期行为 → 断言点}
- {场景3：边界条件 → 预期行为 → 断言点}

---

## 8. 风险与缓解

| 风险 | 影响 | 概率 | 缓解 |
|------|------|------|------|
| {风险} | 高/中/低 | 高/中/低 | {措施} |

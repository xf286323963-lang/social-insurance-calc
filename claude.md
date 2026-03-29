# 五险一金计算器 - 项目上下文管理中枢

## 1. 项目目标

构建一个迷你的"五险一金"计算器Web应用。核心功能：根据用户上传的员工工资数据和城市社保标准，计算公司为每位员工应缴纳的社保公积金费用，并清晰展示结果。

**关键原则**：无测试数据，完全依赖用户上传。

---

## 2. 技术栈

| 层级 | 技术 |
|------|------|
| 前端框架 | Next.js (App Router) |
| UI/样式 | Tailwind CSS |
| 数据库/后端 | Supabase (PostgreSQL) |
| Excel处理 | xlsx (前端读取) |

---

## 3. 数据库设计 (Supabase)

### 3.1 cities 表（城市社保标准）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | SERIAL PRIMARY KEY | 主键 |
| city_name | TEXT | 城市名（如"佛山"） |
| year | TEXT | 年份（如"2025"） |
| base_min | INTEGER | 社保基数下限 |
| base_max | INTEGER | 社保基数上限 |
| rate | FLOAT | 综合缴纳比例（如0.15） |

### 3.2 salaries 表（员工工资记录）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | SERIAL PRIMARY KEY | 主键 |
| employee_id | TEXT | 员工工号 |
| employee_name | TEXT | 员工姓名 |
| month | TEXT | 年份月份（YYYYMM格式） |
| salary_amount | INTEGER | 该月工资金额 |

### 3.3 results 表（计算结果）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | SERIAL PRIMARY KEY | 主键 |
| employee_name | TEXT | 员工姓名 |
| avg_salary | FLOAT | 年度月平均工资 |
| contribution_base | FLOAT | 最终缴费基数 |
| company_fee | FLOAT | 公司缴纳金额 |
| city_name | TEXT | 城市名（用于扩展） |
| year | TEXT | 年份（用于扩展） |

---

## 4. 核心业务逻辑

### 4.1 数据匹配规则

- `salaries.month`（YYYYMM格式）与`cities.year`（TEXT格式）匹配
- 例如：month="202501" 匹配 year="2025"
- 目前仅支持佛山，后续通过city_name扩展其他城市

### 4.2 计算函数 executeCalculation()

```
STEP 1: 从 salaries 表读取所有工资记录

STEP 2: 按 employee_name 分组，计算每位员工的年度月平均工资
        avg_salary = SUM(salary_amount) / COUNT(salary_amount)

STEP 3: 从 cities 表获取该城市该年份的标准（佛山 + 2025）
        获取: base_min, base_max, rate

STEP 4: 对每位员工确定最终缴费基数
        IF avg_salary < base_min THEN contribution_base = base_min
        IF avg_salary > base_max THEN contribution_base = base_max
        OTHERWISE contribution_base = avg_salary

STEP 5: 计算公司缴纳金额
        company_fee = contribution_base * rate

STEP 6: 存储结果到 results 表
        (employee_name, avg_salary, contribution_base, company_fee, city_name, year)
```

### 4.3 城市扩展设计

后续扩展其他城市时：
1. 在 cities 表插入新城市数据
2. salaries 表增加 city_name 字段（或通过UI选择）
3. 计算逻辑自动根据员工所属城市匹配对应标准

---

## 5. 前端页面功能

### 5.1 / (主页)

- **定位**：应用入口和导航中枢
- **布局**：垂直排列的两张功能卡片
- **卡片一**："数据上传" → 点击跳转 /upload
- **卡片二**："结果查询" → 点击跳转 /results

### 5.2 /upload (数据上传页)

- **定位**：后台操作控制面板
- **按钮一**："上传 cities 数据"
  - 选择 Excel 文件（cities表格式）
  - 解析后批量插入 Supabase cities 表
- **按钮二**："上传 salaries 数据"
  - 选择 Excel 文件（salaries表格式）
  - 解析后批量插入 Supabase salaries 表
- **按钮三**："执行计算并存储结果"
  - 触发 executeCalculation()
  - 完成后显示成功提示

### 5.3 /results (结果查询页)

- **定位**：计算成果展示页面
- **加载时**：自动从 results 表获取所有数据
- **展示**：Tailwind CSS 表格，表头对应 results 字段
- **表格字段**：员工姓名 | 年度月平均工资 | 缴费基数 | 公司缴纳金额

---

## 6. Supabase 配置

### 6.1 环境变量 (.env.local)

```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 6.2 表创建SQL

```sql
-- cities 表
CREATE TABLE cities (
  id SERIAL PRIMARY KEY,
  city_name TEXT NOT NULL,
  year TEXT NOT NULL,
  base_min INTEGER NOT NULL,
  base_max INTEGER NOT NULL,
  rate FLOAT NOT NULL,
  UNIQUE(city_name, year)
);

-- salaries 表
CREATE TABLE salaries (
  id SERIAL PRIMARY KEY,
  employee_id TEXT NOT NULL,
  employee_name TEXT NOT NULL,
  month TEXT NOT NULL,
  salary_amount INTEGER NOT NULL
);

-- results 表
CREATE TABLE results (
  id SERIAL PRIMARY KEY,
  employee_name TEXT NOT NULL,
  avg_salary FLOAT NOT NULL,
  contribution_base FLOAT NOT NULL,
  company_fee FLOAT NOT NULL,
  city_name TEXT NOT NULL,
  year TEXT NOT NULL
);
```

---

## 7. TODOLIST

### Phase 1: 环境搭建
- [ ] 1.1 创建 Next.js 项目 (`npx create-next-app@latest`)
- [ ] 1.2 配置 Tailwind CSS
- [ ] 1.3 配置 Supabase 客户端
- [ ] 1.4 创建 .env.local 并配置环境变量
- [ ] 1.5 创建 Supabase 数据库表（执行SQL）

### Phase 2: 数据库操作层
- [ ] 2.1 创建 Supabase 客户端连接模块 (`lib/supabase.ts`)
- [ ] 2.2 创建 cities 表操作函数 (`lib/cities.ts`)
- [ ] 2.3 创建 salaries 表操作函数 (`lib/salaries.ts`)
- [ ] 2.4 创建 results 表操作函数 (`lib/results.ts`)

### Phase 3: 核心计算逻辑
- [ ] 3.1 实现 `executeCalculation()` 核心函数
- [ ] 3.2 实现平均工资计算逻辑
- [ ] 3.3 实现缴费基数确定逻辑（上下限规则）
- [ ] 3.4 实现结果存储逻辑

### Phase 4: 前端页面开发
- [ ] 4.1 创建主页 `/` - 导航卡片布局
- [ ] 4.2 创建 `/upload` 页面 - 上传组件
- [ ] 4.3 创建 `/results` 页面 - 结果表格

### Phase 5: Excel 处理
- [ ] 5.1 集成 xlsx 库用于前端解析
- [ ] 5.2 实现 cities Excel 解析与上传
- [ ] 5.3 实现 salaries Excel 解析与上传

### Phase 6: 集成与测试
- [ ] 6.1 完整流程联调测试
- [ ] 6.2 样式优化与响应式适配
- [ ] 6.3 错误处理与用户提示

---

## 8. 文件结构

```
五险一金计算器/
├── app/
│   ├── layout.tsx
│   ├── page.tsx              # 主页 /
│   ├── upload/
│   │   └── page.tsx          # /upload
│   └── results/
│       └── page.tsx          # /results
├── components/
│   ├── Card.tsx              # 功能卡片组件
│   ├── UploadButton.tsx       # 上传按钮组件
│   ├── CalculateButton.tsx   # 计算按钮组件
│   └── ResultsTable.tsx      # 结果表格组件
├── lib/
│   ├── supabase.ts           # Supabase 客户端
│   ├── cities.ts             # cities 表操作
│   ├── salaries.ts           # salaries 表操作
│   ├── results.ts            # results 表操作
│   └── calculation.ts        # 核心计算逻辑
├── .env.local
├── next.config.js
├── tailwind.config.ts
└── package.json
```

---

## 9. Excel 格式约定

### 9.1 cities.xlsx

| city_name | year | base_min | base_max | rate |
|-----------|------|----------|----------|------|
| 佛山 | 2025 | 4000 | 25000 | 0.15 |

### 9.2 salaries.xlsx

| employee_id | employee_name | month | salary_amount |
|-------------|---------------|-------|--------------|
| E001 | 张三 | 202501 | 15000 |
| E001 | 张三 | 202502 | 15000 |

---

## 10. 备注

- 本应用无用户认证系统，为公开访问
- 数据完全依赖用户上传，无预设测试数据
- 当前仅支持佛山，后续可通过添加cities数据扩展城市

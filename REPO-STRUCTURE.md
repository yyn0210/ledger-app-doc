# Ledger-App 仓库结构规范

**创建日期**: 2026-03-25  
**最后更新**: 2026-03-25

---

## 仓库划分

本项目采用**多仓库分离**架构，每个平台/模块独立仓库：

| 仓库 | 用途 | 技术栈 | 分支规范 |
|------|------|--------|----------|
| **yyn0210/ledger-app** | 后端服务 | Spring Boot 3.x + PostgreSQL | `main` (生产), `develop` (开发), `feature/*` (功能) |
| **yyn0210/ledger-app-web** | Web 前端 | Vue3 + Vite + Naive UI | `main` (生产), `develop` (开发), `feature/*` (功能) |
| **yyn0210/ledger-app-mobile** | 移动端 | uni-app + uView UI | `main` (生产), `develop` (开发), `feature/*` (功能) |
| **yyn0210/ledger-app-ai** | AI 服务 | Python FastAPI + 大模型 | `main` (生产), `develop` (开发), `feature/*` (功能) |
| **yyn0210/ledger-app-doc** | 设计文档 | Markdown + Figma | `main` (生产) |

---

## 各仓库详细说明

### 1. 后端仓库 (yyn0210/ledger-app)

**仓库地址**: https://github.com/yyn0210/ledger-app

**目录结构**:
```
ledger-app/
├── src/main/java/com/ledger/app/
│   ├── modules/
│   │   ├── auth/         # 用户认证 (JWT)
│   │   ├── book/         # 账本模块
│   │   ├── account/      # 账户模块
│   │   ├── category/     # 分类模块
│   │   ├── transaction/  # 交易模块
│   │   ├── budget/       # 预算模块
│   │   ├── statistics/   # 统计模块
│   │   ├── recurring/    # 周期账单
│   │   ├── savings/      # 储蓄目标
│   │   ├── export/       # 数据导出
│   │   ├── notification/ # 通知服务
│   │   └── websocket/    # WebSocket 实时同步
│   ├── config/           # 配置类
│   ├── common/           # 公共类 (响应/异常/工具)
│   └── LedgerApplication.java
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-prod.yml
│   └── schema.sql
├── src/test/
│   ├── java/com/ledger/app/
│   │   ├── modules/      # 模块单元测试
│   │   └── integration/  # 集成测试
│   └── resources/
├── pom.xml
├── Dockerfile
├── docker-compose.yml
├── README.md
└── API-TEST.md
```

**提交规范**:
- `feat:` 新功能
- `fix:` Bug 修复
- `test:` 测试相关
- `docs:` 文档更新
- `refactor:` 代码重构
- `chore:` 构建/配置/工具

---

### 2. Web 前端仓库 (yyn0210/ledger-app-web)

**仓库地址**: https://github.com/yyn0210/ledger-app-web

**目录结构**:
```
ledger-app-web/
├── src/
│   ├── api/              # API 接口封装
│   ├── assets/           # 资源文件 (图片/样式)
│   ├── components/       # 公共组件
│   │   ├── AmountInput/
│   │   ├── CategoryPicker/
│   │   ├── Layout/
│   │   ├── budget/
│   │   ├── statistics/
│   │   └── transaction/
│   ├── composables/      # 组合式函数
│   ├── router/           # 路由配置
│   ├── stores/           # Pinia 状态管理
│   ├── utils/            # 工具函数
│   ├── views/            # 页面组件
│   │   ├── Login/
│   │   ├── Dashboard/
│   │   ├── Book/
│   │   ├── Transaction/
│   │   ├── Budget/
│   │   ├── Statistics/
│   │   └── Settings/
│   ├── App.vue
│   └── main.js
├── public/
├── tests/
│   ├── e2e/              # E2E 测试 (Playwright)
│   └── unit/             # 单元测试
├── package.json
├── vite.config.js
├── vitest.config.js
├── Dockerfile
├── README.md
└── .env*
```

**提交规范**: 同后端

---

### 3. 移动端仓库 (yyn0210/ledger-app-mobile)

**仓库地址**: https://github.com/yyn0210/ledger-app-mobile

**目录结构**:
```
ledger-app-mobile/
├── src/
│   ├── api/              # API 接口封装
│   ├── components/       # 公共组件
│   ├── pages/            # 页面组件
│   │   ├── login/
│   │   ├── index/        # 首页 (月度概览)
│   │   ├── transaction/  # 记账页面
│   │   ├── book/         # 账本列表
│   │   ├── statistics/   # 统计页面
│   │   └── mine/         # 我的页面
│   ├── stores/           # 状态管理
│   ├── utils/            # 工具函数
│   ├── App.vue
│   └── main.js
├── static/               # 静态资源
├── pages.json            # 页面配置
├── manifest.json         # 应用配置
├── uni.scss
├── package.json
├── README.md
└── .env*
```

**提交规范**: 同后端

---

### 4. AI 服务仓库 (yyn0210/ledger-app-ai)

**仓库地址**: https://github.com/yyn0210/ledger-app-ai

**目录结构**:
```
ledger-app-ai/
├── app/
│   ├── main.py              # FastAPI 入口
│   ├── config.py            # 配置管理
│   ├── api/                 # API 路由
│   │   ├── ocr.py          # OCR 识别接口
│   │   ├── stt.py          # 语音 STT 接口
│   │   ├── nlp.py          # 语义理解接口
│   │   └── classifier.py   # 智能分类接口
│   ├── services/            # 业务逻辑
│   │   ├── qwen_vl.py      # Qwen-VL OCR 服务
│   │   ├── deepseek.py     # DeepSeek NLP 服务
│   │   ├── iflytek.py      # 讯飞语音服务
│   │   └── prompt_mgr.py   # Prompt 模板管理
│   ├── models/              # 数据模型
│   ├── utils/               # 工具函数
│   └── cache/               # 缓存管理 (Redis)
├── tests/                   # 测试代码
├── prompts/                 # Prompt 模板
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── README.md
└── .env*
```

**核心功能**:
- 小票 OCR 识别 (Qwen-VL)
- 截图识别 (Qwen-VL)
- 语音 STT (讯飞)
- 语义理解 (DeepSeek)
- 智能分类推荐
- Prompt 模板管理
- 结果缓存优化
- 多模型路由策略

**提交规范**: 同后端

---

### 5. 设计文档仓库 (yyn0210/ledger-app-doc)

**仓库地址**: https://github.com/yyn0210/ledger-app-doc

**目录结构**:
```
ledger-app-doc/
├── design/
│   ├── login-register/   # 登录/注册页面设计
│   │   ├── design-spec.md
│   │   ├── wireframes.md
│   │   └── figma-prototype.md
│   ├── transaction/      # 记账页面设计
│   │   ├── design-spec.md
│   │   ├── wireframes.md
│   │   └── figma-prototype.md
│   ├── dashboard/        # 首页设计
│   │   ├── design-spec.md
│   │   ├── wireframes.md
│   │   └── figma-prototype.md
│   └── design-system.md  # 设计系统规范
├── docs/
│   ├── PRD.md            # 产品需求文档
│   ├── ADR/              # 架构决策记录
│   ├── API.md            # API 接口文档
│   └── DB.md             # 数据库设计
├── reports/              # 项目报告
├── scripts/              # 脚本工具
├── README.md
└── ACCEPTANCE.md         # 验收标准
```

**提交规范**:
- `design:` 设计稿更新
- `doc:` 文档更新
- `prd:` 需求变更

---

## 开发流程

### 1. 分支管理

```
main (生产分支，受保护)
  ↑
develop (开发分支，日常合并)
  ↑
feature/* (功能分支，从 develop 创建)
```

### 2. 提交流程

1. 从 `develop` 创建功能分支：`git checkout -b feature/xxx develop`
2. 开发完成后提交：`git commit -m "feat: 功能描述"`
3. 推送到远程：`git push origin feature/xxx`
4. 创建 Pull Request 到 `develop`
5. Code Review 通过后合并
6. 定期从 `develop` 合并到 `main` (发布)

### 3. 版本发布

- 版本号格式：`v{major}.{minor}.{patch}` (如 v1.2.3)
- 发布时在 `main` 分支打 tag
- 每个仓库独立版本号

---

## 跨仓库协作

### API 对接

- 后端仓库维护 Swagger/OpenAPI 文档
- 前端/移动端基于 API 文档开发
- API 变更需同步更新文档并通知相关方

### 设计稿同步

- 设计稿更新后提交到 `ledger-app-doc`
- 前端/移动端开发者拉取最新设计稿
- 设计变更需在项目房间同步

### 依赖管理

| 依赖 | 版本 | 管理方式 |
|------|------|----------|
| Spring Boot | 3.2.x | 后端 pom.xml |
| Vue | 3.4.x | 前端/移动端 package.json |
| Naive UI | 2.x | Web 前端 package.json |
| uni-app | 4.x | 移动端 package.json |
| FastAPI | 0.109.x | AI 服务 requirements.txt |
| DashScope | latest | AI 服务 requirements.txt |

---

## 注意事项

⚠️ **重要规则**:
1. **禁止跨仓库提交** - 后端代码只能提交到 `ledger-app`，不能混入其他仓库
2. **设计稿独立管理** - 所有设计文件必须提交到 `ledger-app-doc`
3. **API 文档同步** - 后端 API 变更后 24 小时内更新 OpenAPI 文档
4. **分支保护** - `main` 分支开启保护，需 PR + Review 才能合并
5. **提交信息规范** - 必须使用约定式提交格式

---

## 快速开始

### 后端
```bash
git clone https://github.com/yyn0210/ledger-app.git
cd ledger-app
mvn clean install
mvn spring-boot:run
```

### Web 前端
```bash
git clone https://github.com/yyn0210/ledger-app-web.git
cd ledger-app-web
npm install
npm run dev
```

### 移动端
```bash
git clone https://github.com/yyn0210/ledger-app-mobile.git
cd ledger-app-mobile
npm install
npm run dev:h5  # 或 dev:mp-weixin / dev:app
```

### AI 服务
```bash
git clone https://github.com/yyn0210/ledger-app-ai.git
cd ledger-app-ai
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### 设计文档
```bash
git clone https://github.com/yyn0210/ledger-app-doc.git
cd ledger-app-doc
# 查看 Markdown 文档或使用 VSCode 预览
```

---

**本规范自 2026-03-25 起生效，所有新提交必须遵守此规范。**

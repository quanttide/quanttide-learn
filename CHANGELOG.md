# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

- 挂载 `data/history`、`data/library`、`data/report` 三仓，补齐 data 全集

### 变更

- 学习云 Class 新增展示投影字段 `signup` / `note` / `sections`（toolkit / 规格 / provider 同步），原 qtclass 侧车班级展示投影归位学习云
- 实验室子模块改名：`examples/default` → `examples/quanttide-learn-lab`（仓 quanttide-laboratory-of-learning-management → quanttide-learn-lab）
- `docs/bylaw` 章程重写为质量管理标准：九章 26 条（职能定义 + 六类合格标准 + 认定与处置 + 修订），操作步骤与模型概念全部出章程


### 新增

- 注册子模块：`apps/qtclass`（量潮课堂，与 quanttide-course/apps 共用；学习云与课堂联调）
- `apps/qtcloud-learn` 新增 `src/lite`（学员作品合集站，React + Vite 静态站，部署走 `lite/*` tag → OSS 桶 + CDN）
- `apps/qtcloud-learn` provider 预留产出物读取接口 `GET /artifacts`（对齐 lite 作品卡，数据源未接、lite 暂不接入；API 禁止 `/api/v1` 一类前缀）
- `data/profile` 新增 `quanttide-tech/fanzhongchen/`：顾问示例作品「晨巷咖啡馆」记录（初版与「雨停之前」新版，各含单文件 HTML 作品）
- `data/insight` 新增 `vibe-coding/three-version-demo.md`：示例作品三版迭代的教学启发（AI 默认加参数，加理由要人点）
- `data/insight` 新增 `bylaw-legislation-deviation.md`：章程立法偏差反思（2026-12-04）
- `docs/handbook` 新增 `index.md` 与 `stages/`：生命周期按章程第一条六动词分六阶段，先成文 record、reuse 两篇（当前做法记实、未定项单列，其余四阶段待写）
- `data/report` 新增 `vibe-coding/hello-world.md`：学生作品 UI/UX 问题的结论（受差模型影响、可玩性影响学生收到的反馈），改进方案待定

## [v0.0.2] - 2026-08-26

### 变更

- 核心模型 User 重命名为 Learner（学习者），预留 `user_id` 关联 auth 领域
- Completion 记录外键 `user_id` 同步更名为 `learner_id`

## [v0.0.1] - 2026-08-26

### 新增

- 初始化学习管理领域仓库
- 注册子模块：`apps/qtcloud-learn`、`packages/quanttide-learn-toolkit`、`examples/default`
- 注册子模块：`data/context`、`data/journal`、`data/intention`
- 注册子模块：`data/profile`、`data/roadmap`、`data/insight`、`data/brochure`、`docs/bylaw`（档案/路线图/洞察/宣传册/章程）
- 注册子模块：`docs/handbook`、`docs/specification`、`docs/tutorial`、`docs/essay`、`docs/gallery`（手册/规范/教程/随笔/案例集）

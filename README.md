# Metropolitan Examination · 进京会试考试系统

私有化部署的在线考试与练习平台。面向科举主题场景（进京会试），提供题库、组卷、考试、答题、判卷、成绩分析与练习的完整闭环。

## 定位

- **私有化部署**：支持直接部署与 Docker 部署，支持离线环境与信创操作系统（银河麒麟 / UOS / 龙蜥）。
- **单库多租户**：P0 预埋 `tenant_id`，P1 开放租户管理面。
- **技术栈**：Python（FastAPI）后端 + Vue 3 前端 + Capacitor Android 考生端。

## 状态

项目处于文档与原型阶段，后端 / 前端 / 客户端尚未开工。需求与方案见 `docs/`，高保真原型见 `prototype/`。

## 目录结构

```text
.
├── docs/          需求与方案文档（需求规格、技术方案、决策台账、Android 端三份）
├── prototype/     高保真原型（桌面端 + 手机端，五套配色，纯静态）
├── backend/       后端（FastAPI，待开工）
├── frontend/      Web 前端（Vue 3，待开工）
├── mobile/        移动 App（Capacitor，待开工）
├── deploy/        部署脚本与手册（待开工）
├── scripts/       运维 / 数据脚本
└── tests/         测试
```

## 快速开始

```bash
# 打开原型（纯静态，双击即可）
open prototype/index.html        # 桌面端入口 / 五套配色
open prototype/mobile/index.html # 手机端入口
```

## 决策

需求、技术与 Android 端的全部已确认决策（57 条）集中在 [`docs/04-待确认事项清单.md`](docs/04-待确认事项清单.md)，该文件为唯一决策真相源。其中部署验证一律使用内网测试服务器 `gankao.test.lenovoedu.cn`。

## 许可证

[MIT](LICENSE)

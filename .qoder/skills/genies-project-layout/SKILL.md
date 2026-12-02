---
name: genies-project-layout
description: Genies 多端项目代码组织规范：仓库根按端划分（server / web / mini / android / ohos），服务端为单服务单 crate，crate 内按限界上下文（BC）分目录，每个 BC 内再按 DDD 四层（domain / application / interfaces / infrastructure）。Use when creating a new Genies project, adding a backend module or feature, deciding which directory a file belongs to, reviewing project structure, or when someone proposes splitting the backend into multiple crates or a Cargo workspace.
---

# Genies 多端项目代码组织规范

适用于「Genies（Rust + Salvo）后端 + 多端前端（Web / 小程序 / Android / HarmonyOS）」的项目。
本规范回答三个问题：**新代码放哪个目录、依赖能不能反向、要不要拆 crate。**

## 何时使用

- 新建 Genies 项目，需要一次性定好仓库与服务端目录
- 新增后端功能（聚合、用例、接口、仓储），不确定文件落在哪
- 有人提议"按限界上下文拆成多个 crate"或"建 workspace 装多个业务 crate"
- 评审目录结构、模块边界、跨 BC 调用方式
- 需要判断某段逻辑属于领域层、应用层还是接口层

## 一、三层划分（从外到内）

```text
端（server / web / mini / android / ohos）
  └── 服务 crate（一个服务一个 crate）
        └── 限界上下文 BC（按业务命名，如 schedule / therapy / billing）
              └── DDD 四层（domain / application / interfaces / infrastructure）
```

**核心决策：一个服务一个 crate，BC 用目录表达，不用 crate 表达。**

| 划分方式 | 结论 | 理由 |
|---|---|---|
| 按端拆目录 | ✅ 采用 | 各端技术栈、构建链路、交付节奏不同 |
| 一个 BC 一个 crate | ❌ 不采用 | 单院区/单租户并发低、常单进程部署；多 crate 只增加编译、依赖与发布成本 |
| 单 crate 内按 BC 分目录 | ✅ 采用 | BC 边界在目录上可见，未来真要拆服务可整目录迁出 |
| 所有 BC 的聚合平铺在 `src/domain` | ❌ 不采用 | 边界被抹平，评审时看不出归属，拆服务时无从切分 |

> 例外：确有多团队并行、独立扩缩容或独立发布诉求时，才按 BC 拆 crate；拆分前应先有稳定的 BC 边界与独立的数据边界。

## 二、目录模板

```text
<repo>/
├── doc/                        # 需求、分析、设计文档
├── design/                     # 设计产物（可按阶段分子目录）
├── <server>/                   # 后端服务（单服务单 crate）
│   ├── Cargo.toml
│   ├── application.yml         # cargo run 时 cwd 为本目录
│   ├── migrations/             # Flyway SQL
│   └── src/
│       ├── main.rs             # 启动：上下文初始化 → 路由 → 监听
│       ├── bootstrap.rs        # 路由装配（汇总各 BC router + 认证中间件）
│       ├── common/             # 横切：统一响应、错误、ID、时间
│       ├── <bc-1>/             # 限界上下文 1
│       │   ├── domain/{aggregate,event,repository,service,value}
│       │   ├── application/{dto.rs,service.rs}
│       │   ├── interfaces/{handler/,router.rs}
│       │   └── infrastructure/repo_impl.rs
│       ├── <bc-2>/             # 限界上下文 2（至少 domain/）
│       ├── ...
│       ├── application/        # 跨 BC 编排（跨多个上下文的用例）
│       ├── infrastructure/     # 服务级基础设施：认证、迁移
│       ├── interfaces/         # 服务级端点：健康检查等
│       └── remote/             # 外部系统适配（HIS/EMR/LIS/微信等 ACL）
├── <web>/                      # Web 管理端
├── <mini>/                     # 小程序
├── <android>/                  # Android 端
└── <ohos>/                     # HarmonyOS 端
```

示例（TDCM 项目）：`tdcm-server/src/{schedule,therapy,billing,followup}` + `tdcm-web / tdcm-mini / tdcm-android / tdcm-ohos`。

## 三、各层职责与依赖规则

| 目录 | 职责 | 允许依赖 | 禁止 |
|---|---|---|---|
| `common/` | 响应包装、错误、ID、时间等横切类型 | serde、salvo（仅 oapi） | 依赖任何 BC |
| `<bc>/domain/` | 聚合、值对象、领域事件、领域服务、仓储 trait | `common`、`genies_derive`、serde | `salvo`、`rbatis`、其他 BC |
| `<bc>/application/` | 用例编排、事务边界、幂等、DTO | 本 BC 的 domain、`common` | 写 SQL、直接拼 HTTP |
| `<bc>/interfaces/` | `#[endpoint]` handler、本 BC 路由 | 本 BC 的 application、`common` | 写业务规则 |
| `<bc>/infrastructure/` | 仓储实现、外部适配 | 本 BC 的 domain、rbatis | 被 domain 反向依赖 |
| `application/`（顶层） | **跨 BC** 用例编排 | 多个 BC 的 domain + application | 承载单 BC 就能完成的逻辑 |
| `infrastructure/`（顶层） | 认证装配、迁移 | `common` | 业务逻辑 |
| `interfaces/`（顶层） | 与 BC 无关的端点（健康检查） | `common` | 业务端点 |
| `remote/` | 外部系统 ACL | `common` | 被 domain 调用（由 application 调用） |

**依赖方向**：`interfaces → application → domain ← infrastructure`。domain 不依赖任何框架与上层。

## 四、新增功能的落位决策

按顺序回答：

1. **属于哪个端？** 后端 → `<server>`。
2. **属于哪个 BC？** 看统一语言与需求基线，选最贴近的业务词；不确定时先查设计文档的上下文划分。
3. **是什么类型的代码？**
   - 状态流转、校验规则、业务计算 → `<bc>/domain/aggregate/<实体>.rs`
   - 跨聚合的规则组合 → `<bc>/domain/service/<名称>.rs`
   - 仓储接口 → `<bc>/domain/repository/<实体>_repository.rs`
   - 用例编排、事务、幂等 → `<bc>/application/service.rs`
   - 请求/响应模型 → `<bc>/application/dto.rs`
   - HTTP 端点 → `<bc>/interfaces/handler/<资源>_handler.rs`（必须 `#[endpoint]`）
   - 路由 → `<bc>/interfaces/router.rs`
   - 持久化实现 → `<bc>/infrastructure/repo_impl.rs`
4. **是否跨 BC？** 是 → 放顶层 `src/application/<用例>_service.rs`。
5. **是否调用外部系统？** 是 → `src/remote/<系统>_service.rs`（`#[remote]` + `config_gateway!`）。

**示例：新增"叫号"接口（预约 BC）**

| 改动 | 位置 |
|---|---|
| 聚合状态流转 `Appointment::call()` | `schedule/domain/aggregate/appointment.rs` |
| 用例编排 `call()` | `schedule/application/service.rs` |
| `call_appointment` handler | `schedule/interfaces/handler/appointment_handler.rs` |
| 路由注册 | `schedule/interfaces/router.rs` |
| OpenAPI | handler 加 `tags/summary/description`，自动进文档 |

## 五、命名约定

- 目录与文件全小写，多单词用下划线：`follow_up_task.rs`
- BC 目录用业务词，**不带项目前缀**：`schedule` 而不是 `tdcm-schedule`
- 一个聚合一个文件，文件名 = 聚合根蛇形命名
- `mod.rs` 只做声明，不放业务代码
- 路由函数 `<bc>_router()`，顶层装配函数 `build_router(...)`

## 六、反例（评审直接判不通过）

| 反例 | 问题 |
|---|---|
| 新建 `crates/<bc-name>` 等目录 | 把 BC 拆成 crate，回到多 crate 方案 |
| 建 Cargo workspace 装多个业务 crate | 单服务不需要 workspace |
| 把所有聚合平铺在 `src/domain/aggregate/` | BC 边界丢失 |
| `domain` 里 `use salvo` / `use rbatis` | 领域层被框架污染，无法单测 |
| `handler` 里写状态流转或 SQL | 职责串层 |
| 跨 BC 用例塞进某个 BC 的 application | 造成隐式耦合 |
| 单 BC 能完成的逻辑放顶层 `application/` | 顶层只放真正的跨 BC 编排 |
| 业务路由写在 `bootstrap.rs` | 装配层只汇总，不定义业务端点 |

## 七、检查清单

- [ ] `cargo check` 通过且无警告
- [ ] `cargo test` 全部通过
- [ ] 新增文件落在所属 BC 的正确层
- [ ] domain 未引入 salvo / rbatis / 其他 BC
- [ ] 跨 BC 逻辑只出现在 `src/application/`
- [ ] 对外端点使用 `#[endpoint]` 且带 `tags/summary`
- [ ] `bootstrap.rs` 只做路由汇总与中间件挂载
- [ ] 启动后健康检查返回 `ok`，`/api-doc/openapi.json` 能看到新端点

## 八、工程纪律（文件操作）

- **禁止用 PowerShell / 脚本批量替换 `.rs` 源码**。曾因数组参数被展平，替换规则退化为"字符 c → r"，把 `crate`、`consent`、`struct` 等全部破坏，中文注释也被波及。
- 修改统一用文件编辑工具（精确字符串替换或整文件重写）；移动用 `Move-Item`，删除前先 `Get-ChildItem -Recurse -File` 确认剩余内容。
- 结构调整后必须重新 `cargo check` + `cargo test` + 启动验证，不能只看编译通过。
- 旧目录确认只剩 `Cargo.toml`、`mod.rs`、`lib.rs` 等空壳后再删除。

## 九、与相关 Skill 的关系

| Skill | 关系 |
|---|---|
| `genies-ddd-microservice` | 给出单服务内的聚合/事件/仓储写法与四层细节；本规范补充多端仓库布局与"不拆 crate"的决策 |
| `genies-hub` | 统一入口，按场景检索 |
| `backend-rust-design` | 设计阶段的 Cargo 结构与包结构，应与本规范保持一致 |

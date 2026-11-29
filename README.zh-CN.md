# agent-method-registry

[English](README.md)

`agent-method-registry` 是面向智能体工程的本地确定性方法注册与核验工具。当工作区同时安装了多个技能插件，又叠加了项目自己的定制目录时，调用方不必在脚本或提示词里写死某个插件路径——只需传入稳定的逻辑方法名，注册表就会在核对目录 Schema、项目覆盖、宿主身份和文件目录树摘要之后，返回唯一可信的技能入口。

## 两代协议与固定导出面

本包同时支持轻重两代协议，包根导出始终固定为 **7 个运行时函数 + `ERROR_CODES`**，不会随着功能演进不断增加顶层接口：

- **v1 目录与项目覆盖协议**：适合单个技能入口的跨插件查找与本地替换（例如 `humanize-rewrite`）。支持多插件目录（`catalog`）确定性合并、项目级新增/覆盖/停用（`agent-methods.yaml`）、按领域与意图筛选、多宿主 `SKILL.md` 真实路径校验，以及单项目安全解绑（`unbind`）。
- **v2 技能族 SPI 与运行锁协议（自 `0.2.0` 起正式提供）**：适合包含多个协同子服务的完整技能族。从技能族接口契约（Family API）、实现描述符（`v2-implementation`）、可信宿主安装清单（`v2-inventory`）、能力投影（`v2-projection`）、项目显式绑定（`v2-binding`）、带项目事实摘要的方法查询（`Method Query`），一路衔接到 20 字段运行方法锁（`v2-run-lock`），每一步都可独立校验。

## 为什么必须显式绑定并复验运行锁

在多插件并存的环境里，“硬盘上装了某个技能”不等于“当前项目允许在当前宿主下直接运行它”。为此，注册表守住三条边界：

1. **六项状态各自独立，拒绝猜测兜底**：安装（`INSTALLED`）、启用（`ENABLED`）、契约兼容（`COMPATIBLE`）、文件可信（`VERIFIED`）、解析唯一（`EXPLICIT_BINDING`）与项目绑定来源（`project-binding`）分开记录。只要找不到合格实现，或者同时出现多个合格候选，注册表都直接返回明确错误码，绝不替用户默认选列表第一项、最高版本号或未声明的内置回退。
2. **统一用 `executable` 表示能否直接执行**：v2 推荐查询返回的每条候选都带有布尔字段 `executable`，直接由 `prepare` 阶段使用的同一套六态门禁算出。`where-am-i` 等路由入口只看 `executable` 即可，不必在外部重算一遍状态组合；如果某个实现已安装且契约兼容（`UNIQUE_COMPATIBLE`），但项目还没有显式绑定，它仍会出现在推荐列表里供用户知晓，但 `executable` 固定为 `false`。
3. **宿主身份隔离与加载前目录树复验**：统一支持 `codex`、`claude-code`（兼容别名 `claude`）、`antigravity`（兼容 `antigravity-ide` 与官方 CLI `agy`，原生支持 `.agents/skills`、`.agent/skills`、`~/.gemini/config/skills` 与 `~/.gemini/config/plugins/*/skills`）、`kimi`（与 Foundation 宿主标识 `kimi-code` 互认）、`qoder`、`codebuddy`、`workbuddy`、`grok`、`cursor` 与 `deepseek-harness`（兼容别名 `dsh`）。运行锁会同时封存宿主标识与技能目录树的 SHA-256 摘要；真正加载前调用 `verifyProvider` 复验时，一旦发现跨宿主混用或锁后文件被改动，立即返回 `HOST_MISMATCH` 或 `BUNDLE_DIGEST_MISMATCH` 拦住执行。

### 技能族命名空间规则

注册表按前缀区分三类技能族接口与服务标识，并全程核对项目归属是否一致：

```text
STANDARD     artifact.<family>-family              → artifact.<family>.<service>
THIRD_PARTY  <reverse-domain>.<family>-family      → <reverse-domain>.<family>.<service>
PROJECT      project.<authority>.<family>-family   → project.<authority>.<family>.<service>
             （项目私有实现须全程携带一致的 projectAuthority = project.<authority>）
```

早期服务标识在服务段前保留 `-family`（如 `artifact.<family>-family.<service>`）的写法继续兼容；新编写的实现统一使用去掉 `-family` 的规范写法。这里的前缀分类只负责校验命名结构与归属字段前后一致，第三方域名所有权和项目权威签发由外部证明机制另行负责。

## 安装与环境要求

运行环境要求 Node.js `>=22.0.0`。

```bash
npm install agent-method-registry
```

## 公开 API（7 个根函数）

```javascript
import {
  validateCatalog,
  validateProjectOverlay,
  buildEffectiveIndex,
  queryEffectiveIndex,
  resolveEntry,
  verifyProvider,
  diagnoseRegistry,
  ERROR_CODES,
} from 'agent-method-registry';
```

| 函数 | 作用与适用范围 |
|------|----------------|
| `validateCatalog` | 校验 v1 插件目录，或带显式 `documentKind` 的 v2 实现描述符、安装清单、运行锁与迁移计划 |
| `validateProjectOverlay` | 校验 v1 项目覆盖配置（`agent-methods.yaml`），或 v2 项目绑定与能力投影文档 |
| `buildEffectiveIndex` | 合并生成确定性 v1 有效索引，或把 v2 候选安装记录规范化为 `preparedInventory` 并计算能力投影 |
| `queryEffectiveIndex` | 按条件过滤 v1 索引；或在 v2 下执行只读推荐（`recommendation`）以及校验事实证据后签发进程内 `preparedQueryHandle`（`prepare`） |
| `resolveEntry` | 解析 v1 方法入口并核对宿主根目录，或凭 `preparedQueryHandle` 完成 v2 严格解析并签发 `runMethodLock` |
| `verifyProvider` | 核对 v1 `SKILL.md` 真实路径，或复验 v2 安装实例与运行锁的目录树摘要、软链接边界和宿主身份 |
| `diagnoseRegistry` | 检查目录、合并、新鲜度、提供方与 v2 投影健康状态；传入 `mode: 'professional-scan' \| 'read-proof'` 时生成或只读核验专业健康证明 |

公开 JSON Schema 可通过子路径按需导入（例如 `agent-method-registry/schemas/inventory.schema.json`），不占用包根导出名额。

### 生成与只读核验健康证明

不传 `mode` 时，`diagnoseRegistry` 执行常规同步诊断；传入 `mode` 时则复用同一函数生成或核验符合 Foundation 契约的专业结论对象（`skill-family.professional-conclusion`）：

```javascript
const scanned = diagnoseRegistry({
  mode: 'professional-scan',
  subject: { ref: 'my-registry' },
  request: { catalogs: [catalogData] }, // 只检查显式传入的数据，不会自行扫描未知目录
});

const read = diagnoseRegistry({
  mode: 'read-proof',
  proof: scanned.conclusion,
  expectedProviderId: 'agent-method-registry',
});
```

`professional-scan` 产出的 `conclusion.outcome.code` 共有四种结果：
- `REGISTRY_CLEAR`：适用检查项全部跑完且没有错误；
- `REGISTRY_FINDINGS`：检出配置错误、合并冲突或提供方异常；
- `REGISTRY_CHECK_INCOMPLETE`：虽未报错，但缺少索引、宿主或根目录输入，导致部分必检项处于未核验（`unverified`）状态；
- `REGISTRY_CHECK_UNAVAILABLE`：传入参数不满足基本扫描前提。

`read-proof` 只解析并核对传入的证明对象本身，不读取业务目录，也不重新扫描，返回 `status: "pass" | "not_pass" | "unavailable"`。

## 命令行用法

```bash
# 1. 查看只读帮助与受支持的宿主列表
agent-method-registry --help

# 2. 校验插件目录与项目覆盖配置
agent-method-registry validate --catalog catalog.yaml --project agent-methods.yaml

# 3. 构建有效索引并按条件查询
agent-method-registry index --catalog catalog.yaml --project agent-methods.yaml --out index.json
agent-method-registry query --index index.json --domain zh-CN --intent rewrite

# 4. 按目标宿主解析方法入口（支持 codex / claude-code［兼容 claude］/ antigravity / kimi［兼容 kimi-code］/ qoder / codebuddy / workbuddy / grok / cursor / deepseek-harness［兼容 dsh］）
agent-method-registry resolve --index index.json --ref humanize-rewrite \
  --host antigravity --plugin-root /absolute/plugin/path

# 5. 在当前项目中安全解绑方法覆盖或绑定（校验剩余配置合法并清理孤立禁用项，重复运行幂等）
agent-method-registry unbind humanize-rewrite --project agent-methods.yaml --catalog catalog.yaml

# 6. 预览 v1→v2 迁移计划（正式执行 --apply 前请先核对映射与冲突报告）
agent-method-registry migrate --catalog catalog.yaml --project agent-methods.yaml \
  --migration-context migration-context.json --dry-run --out-plan migration-plan.json --transaction-root .

# 7. 执行专业扫描并新建证明文件，随后只读核验该证明
agent-method-registry diagnose --mode professional-scan \
  --input-root . --input diagnose-request.json --subject my-registry \
  --conclusion-output /absolute/path/conclusion.json
agent-method-registry diagnose --mode read-proof --proof-root . --proof conclusion.json
```

所有子命令都在标准输出打印单行 JSON 信封 `{ "ok": boolean, "data": ..., "diagnostics": [...] }`：
- 退出码 `0`：执行成功（包括 `query` 未命中记录，以及对未绑定目标执行 `unbind` 的幂等返回）；
- 退出码 `1`：Schema 校验不通过、提供方缺失或冲突、检测到目录漂移，或证明核验结果为 `not_pass`；
- 退出码 `2`：命令行参数缺失、传入未知选项，或外部证明文件无法解析。

## 安全与写入边界

<!-- release-skill:capability:safe-first-command -->
首次验证安装可直接运行 `agent-method-registry --help`：该命令完全只读，不写任何文件，也不发起网络请求。`validate`、`query`、`resolve` 以及不带 `--conclusion-output` 的 `diagnose` 都只读取命令行明确指定的文件，绝不会执行目录里登记的任何技能脚本。

<!-- release-skill:capability:external-write-boundary -->
外部写入边界：本包所有计算均在本地确定性完成，不联网、不改远端状态。只有命令行明确传入以下参数时才会在本地写文件：`index --out`（写出有效索引）、不带 `--dry-run` 的 `unbind`（更新指定的项目配置文件，或在最后一条 v2 绑定移除后删除空绑定文件）、`diagnose --conclusion-output`（仅新建证明文件，目标已存在时拒绝覆盖），以及限定在 `--transaction-root` 目录树内的 `migrate --out-plan` / `--apply` / `--rollback`。

## 许可证

[Apache-2.0](LICENSE)

本项目由广州市风荷科技有限公司与 `agent-method-registry` 贡献者共同维护，归属声明见 [NOTICE](NOTICE)。

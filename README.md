# codex-supervisor

一个适用于 **Google Antigravity** 的开发主管（Supervisor）Skill：由 Antigravity 担任企业级技术主管，统筹方案设计、任务拆分、派发给本机 **Codex CLI** 编码、执行超高标准的多维度验收与返工闭环，最终用中文向你汇报。

---

## 核心特性

- **会话级持续生效 + 一键退出**：激活后整个会话保持主管模式，纯问答直接回答，编码需求自动派发给 Codex；输入 **“退出主管模式”** 即可退出。
- **自主企业级方案**：派活前不打扰你确认细节，主管自主调研代码并按企业级规范定方案、拆任务。
- **契约先行 + 并行开发**：文件边界互不重叠的子模块先定好接口/类型契约，再同步并行派发给 Codex 开发，避免冲突和对接返工。
- **动态推理强度与 Fast 控制**：跟随 `~/.codex/config.toml` 默认模型，动态传入 `-c model_reasoning_effort`（支持 `low`/`medium`/`high`/`xhigh`/`max`/`ultra`）与 `-c service_tier="fast"`；每次派发强制检查启动日志，**一旦检测到模型元数据缺失、推理强度/Fast 被静默剔除或 CLI 版本失配等降级告警，立即中止并第一时间告知用户，绝不带病强跑**。
- **无痕执行 + 全量归档**：强制携带 `--ephemeral`（不污染 `~/.codex/sessions/`），并将每轮派发指令（`*_prompt.md`）、汇总输出（`*_out.md`）与完整日志（`*_full.log`）统一归档至 `D:\codex-logs\`（可自定义）。
- **安全边界（方式 A 依赖管控 + Git 红线）**：
  - 严禁 Codex 执行 `git commit` / `git push` / `git reset --hard`。
  - 预判依赖由主管预装；开发中临时需要的新依赖由 Codex 写入依赖清单并说明理由，不在断网沙箱里硬装，由主管审核后统一安装验证。
- **超高标准 6 维验收 + 最多 3 轮返工闭环**：
  1. 需求与契约完整度（零漏项、零 Mock 假实现）
  2. 逻辑严密性与安全审查（零逻辑漏洞）
  3. 循环与性能风险审查（严防前端死循环/过深渲染循环、后端无界循环与 N+1）
  4. 企业级工程质量与依赖/Git 红线检查
  5. 分级回归验证（小改动跑局部测试与快检，大改动跑全量构建与回归）
  6. UI 美观度与实机运行验收（结合本地设计 Skill，实机启动并在浏览器检查渲染、交互与控制台报错）
  - 区分中转接口故障（自动重试 1 次不计返工）与代码验收不通过（最多自动返工 3 轮）。

---

## 前置条件

1. 已安装 **Antigravity**
2. 已安装 **Codex CLI**：
   ```powershell
   npm install -g @openai/codex
   ```
3. 已配置好 Codex 账号或第三方中转（`~/.codex/config.toml` 与 `~/.codex/auth.json`），可用以下命令验证连通性：
   ```powershell
   "只回复 OK" | codex exec --skip-git-repo-check -
   ```

---

## 安装到 Antigravity

直接将本仓库克隆到 Antigravity 全局技能目录即可：

### Windows (PowerShell)
```powershell
git clone https://github.com/hlzzd666/codex-supervisor.git "$env:USERPROFILE\.gemini\config\skills\codex-supervisor"
```

### macOS / Linux
```bash
git clone https://github.com/hlzzd666/codex-supervisor.git ~/.gemini/config/skills/codex-supervisor
```

> 注：非 Windows 环境可在对话中直接指定日志归档目录（例如 `~/codex-logs/`），或自行修改 `SKILL.md` 中的默认归档路径。

---

## 使用方式

在目标项目的 Antigravity 会话中直接激活主管模式：

```text
开启主管模式，帮我实现：新增用户管理页面，支持分页查询、按角色筛选和禁用/启用操作。
```

- **继续提需求**：同一会话内无需再重复指定 Skill，直接说下一个需求即可。
- **指定日志路径（可选）**：如 `日志归档到 E:\my-logs\`。
- **退出主管模式**：直接发送 **“退出主管模式”** 即可恢复普通对话。

---

## 日志归档结构

默认归档在 `D:\codex-logs\<项目名>\<YYYYMMDD_HHMMSS>_<任务简名>\`：

```text
D:\codex-logs\my-project\20261129_113000_user-management\
├── 01_backend-api_r1_prompt.md   # 第 1 轮派发给 Codex 的完整指令
├── 01_backend-api_r1_out.md      # Codex 最终汇总输出（-o 导出）
├── 01_backend-api_r1_full.log    # 完整命令行执行日志
├── 02_frontend-ui_r1_prompt.md
├── 02_frontend-ui_r1_out.md
└── 02_frontend-ui_r1_full.log
```

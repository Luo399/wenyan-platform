# 变更记录 changelog-20261204

> 记录时间：2026-12-04
> 实施人：Trae 夜间开发代理
> 集成分支：feature-1（远端 https://github.com/Luo399/wenyan-platform.git）
> 说明：本批次为夜间台账复核批次。`tasks/nightly-tasks.md` 中五项主任务及其子功能均已勾选完成，
> 本轮按「未完成条目优先」的口径只处理仍开放的 4 条：重取远端真实状态、更正过时结论、补今日复核记录。
> 未启动本地前端/后端服务、未部署、未 SSH 云服务器、未读取或修改真实 `.env`、未创建 `feature-1 → main` 的 PR。

## 一、五项夜间任务复核结论

| 编号 | 任务 | 开发分支 | 提交 | 分支 CI | 合并结果 | 是否已在 main |
|-----|------|---------|------|--------|---------|--------------|
| R101 | 「继续」按钮跨浏览器延迟优化（<0.5s） | `trae/agent-101-nav-latency` + `trae/agent-107-nav-fallback-fix` | `e6e1cc6` + `dcf8738` | success（`36794305111`） | 已合并（`a2a2764` / `2cb0b23`） | 是（`e6e1cc6` 为 `origin/main` 祖先） |
| R102 | 测试账密 `99999999` 学生登录失败修复 | `trae/agent-102-student-login-fix` | `d68986c` | success（`36802079473`） | 已合并（`c108f03`） | 是 |
| R103 | 管理员教师/学生账密增删查改 | `trae/agent-103-admin-accounts` | `dd3ace8` | success（`36803145403`） | 已合并（`176dc7d`） | 是 |
| R104 | 教师删除本班学生账号 | `trae/agent-104-teacher-student-crud` | `686aef0` | success（`36803332473`） | 已合并（`a7b7dba`） | 是 |
| R105 | 教师查看学生完成情况（框架 + 页面） | `trae/agent-105-teacher-completion` + `trae/agent-108-progress-view-base` | `27dc6c7` + `8f5c9d1` | success（`36803519753`） | 已合并（`c510f9a` / `62244ad`） | 是 |

复核方式：`gh run list --branch <分支>` 取每个分支最近一次 `CI Checks` 结论；
`git merge-base --is-ancestor <提交> origin/main` 逐条确认是否已进入生产分支。

## 二、本批变更明细

### R113 台账更正与今日复核

| 字段 | 内容 |
|-----|------|
| 变更编号 | R113 |
| 变更类型 | docs |
| 变更描述 | ①把 `decouple-round-8-not-released` 由未完成改为已完成：11-22 的记录依据陈旧引用，经 `git fetch`（SSH-over-443）校准后，远端 `main` 为 `104b0a9`（2026-11-21，PR #295），第八批五个解耦提交 `db8f637 / fcfc3df / 1306a74 / deb4d59 / 2de6881` 均已是 `origin/main` 祖先；②`dependabot-triage` 按当前 18 条开放 PR 重取检查状态并记录变化（`#293` 已关闭，新增 `#296/#298/#299`）；③`prod-missing-optional-keys`、`prod-pm2-node-version-unverified` 补 2026-12-04 仍阻塞记录；④并入此前未推送的 2026-11-22 复核记录（含 `release-freshness` 父功能补勾） |
| 变更时间 | 2026-12-04 |
| 影响范围 | `tasks/nightly-tasks.md`、`docs/maintenance/changelog/changelog-20261204.md`（新增） |
| 测试状态 | 不涉及（文档）；同批本地静态检查结果见第四节 |
| 上线状态 | 纯文档，随 `feature-1` 集成，不触发部署 workflow（`paths` 过滤不含 `docs/**`、`tasks/**`） |

## 三、分支与合并路径

| 分支 | 说明 |
|-----|------|
| `trae/agent-113-nightly-ledger` | 从 `feature-1`@`df22246` 拉出，仅含台账与本变更记录；`--no-ff` 合并回 `feature-1` |
| `feature-1`（同步） | 推送前若远端已前进，先合并 `origin/feature-1` 再推送 |
| `main` | 本轮不推送、不合并；上线仍走人工审批 PR |

推送通道：本机 `github.com:443` 直连被阻断，全部 push / fetch 走
`git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/"`；
远端查询与 CI 轮询走 `gh`。

## 四、本地静态检查与 Actions 结果

- 前端应用类型检查：`npx vue-tsc --build tsconfig.app.json` → 0 错误。
- 前端全量类型检查：`npm run type-check` 在本机于
  `playwright.config.ts(1,39): Cannot find module '@playwright/test'` 失败——本机 `node_modules` 未随 `package.json` 同步，
  属环境问题（2026-11-21 已记录同一现象），不是代码问题；CI 的 `quality-check` 为 success。
- Lint：`npm run lint:ci`（`oxlint . && eslint . --cache`，不带 `--fix`）→ 0 warnings / 0 errors，327 个文件。
- 后端定向测试：`backend` 下 `npx jest tests/student-login.test.js tests/admin-accounts.test.js tests/teacher-students.test.js tests/teacher-completion.test.js --runInBand`
  → 4 suites / 48 tests 全部通过。
- Actions（历史结论，供交叉核对）：五个任务分支 `CI Checks` 均 success；
  `feature-1`@`df22246` 的 `CI Checks`（`45032642450`）与 `E2E Test (Playwright)`（`45032642408`）success。
  该提交只改 `tests/**` 与 `ci-checks.yml`，未命中两个部署 workflow 的 `paths` 过滤，因此未触发部署（不是失败）。

## 五、未完成与阻塞项

- **Dependabot 18 条开放 PR**（`dependabot-triage`）：patch/minor 且全绿的 `#299/#298/#291/#288/#282/#279` 可作下轮候选，
  仍须逐条拉分支跑全量 CI；major 不在夜间批次顺手合。是否收紧为 `ignore: major` 仍等人工确认，本轮未改 `dependabot.yml`。
- **生产 `backend/.env` 缺 `DASHBOARD_PASSWORD` / `DEEPSEEK_API_KEY`**（`prod-missing-optional-keys`）：需人工在服务器追加并
  `pm2 restart wenyan-backend --update-env`，或建同名 GitHub Secret；本轮无 SSH、不碰云端配置。
- **生产 PM2 的 Node 大版本未验证**（`prod-pm2-node-version-unverified`）：需人工登录服务器执行 `pm2 describe` / `pm2 env`。
- **`environment: production` 的 Required reviewers 未配置**：属 GitHub 设置侧，本轮未改动。
- 本轮未创建 `feature-1 → main` 的 PR，未推送 `main`；如需要上线，请按规则单独发起 PR 并人工审批。

## 六、2026-12-04 夜间二次核查（22:00–22:20）

> 目的：在不改动业务代码的前提下，独立复核五项任务是否真正落地、本地静态检查是否通过、远端 CI 与依赖 PR 状态是否与台账一致。
> 本轮未启动前端/后端开发服务、未部署、未 SSH、未读取或修改真实 `.env`、未创建 `feature-1 → main` 的 PR。

### 6.1 五项任务落地复核

| 编号 | 关键实现（已核对源码） | 自动化测试 | 结论 |
|-----|----------------------|-----------|------|
| R101 | `src/composables/useNavigation.ts` 的 `goNext()` 无裸 `console.*`；耗时经 `reportNextLatency()` → `track('interaction', …, { sync_cost, cost_time, target_path, user_agent })` 异步上报，阈值 `NAV_LATENCY_WARN_MS = 500`；裸 `console` 仅存在于 `src/utils/debug.ts` 且由 `import.meta.env.DEV` 守卫 | `tests/composables/useNavigation.spec.ts` 33 例、`tests/components/BackContinue.spec.ts` 7 例 | 通过 |
| R102 | `src/utils/api.ts` 把 401 拆为 `INVALID_CREDENTIALS`（透传）、`AUTH_REQUIRED`（需要登录）、`AUTH_EXPIRED`（会话失效）；`useStudentQuery` 未登录时不发请求；`studentController.getStudent` 补 `name` 别名；`seedTestStudent` 在 `NODE_ENV=production` 直接返回 | `tests/unit/apiAuth401.spec.ts` 4 例、`backend/tests/student-login.test.js` 6 例、`seed-production.test.js` 2 例 | 通过 |
| R103 | `adminController` 具备 `getTeacher / updateTeacher / deleteTeacher / getStudent / createStudent / updateStudent / deleteStudent` 等，`backend/src/routes/index.js` 已注册 6 条增删改查路由；`AdminConsoleView.vue` 教师/学生双 Tab 含新增、修改、删除、重置口令 | `backend/tests/admin-accounts.test.js` 32 例、`tests/services/adminService.spec.ts` 12 例、`tests/views/AdminConsoleView.spec.ts` 18 例 | 通过 |
| R104 | `teacherController.deleteStudent` 已实现并登记 `module.exports`，权限判定直接调用 `teacherCanManageClass(teacherId, student.class_code)`；`DELETE /api/teacher/students/:studentId` 已注册 | `backend/tests/teacher-students.test.js` | 通过 |
| R105 | `teacherController.getStudentsCompletion` + `GET /api/teacher/completion/students` + `src/views/TeacherCompletionView.vue` + 路由 `/teacher/completion` | `backend/tests/teacher-completion.test.js`；页面为框架页，统计逻辑按需求后续填充 | 通过 |

### 6.2 本地检查结果

- `npm run lint:ci`：0 warnings / 0 errors，327 个文件。
- `npx vue-tsc --build tsconfig.app.json`：0 错误。
- 前端全量单测 `npx vitest run`：75 个文件 / 1156 例全部通过。运行前按 `package-lock.json` 补装了本机缺失的 `happy-dom@15.11.7`（`--no-save`，未改动 `package.json` / `package-lock.json`，`git status` 保持干净）。
- 后端定向测试：`student-login / admin-accounts / teacher-students / teacher-completion` 共 4 suites / 48 例全部通过。
- 后端全量测试：本机 Node 为 v24.15.0，而仓库 `.nvmrc` 要求 22；`jest --runInBand` 在前 3 个 suite 通过后进程以 `0xC0000409` 退出。属本机运行时版本与原生依赖不匹配的环境问题，CI 的 `backend-check` 为 success，不构成代码缺陷。

### 6.3 远端状态

- `feature-1` 当前 HEAD `91960d8`：`E2E Test (Playwright)` run `47308746831` 为 success；该提交只改文档，未命中 `ci-checks.yml` 的 `paths`，因此没有 `CI Checks` 运行。
- 依赖 PR 实时复核（`gh pr list --json statusCheckRollup`）：开放 18 条，全部指向 `feature-1`；全绿 6 条（`#299/#298/#291/#288/#282/#279`），有红 12 条（`#296/#286/#284/#281/#280/#278/#277/#276` 及其余 major）。与当晚早前台账一致，本轮未合并、未改 `dependabot.yml`。

### 6.4 阻塞项（不变）

- `prod-missing-optional-keys`：需人工在服务器追加 `DASHBOARD_PASSWORD` / `DEEPSEEK_API_KEY` 后 `pm2 restart wenyan-backend --update-env`，或建同名 GitHub Secret；本轮无 SSH、不碰云端配置。
- `prod-pm2-node-version-unverified`：需人工登录服务器执行 `pm2 describe` / `pm2 env`，或授权在部署 workflow 增加只读版本探测；本轮未获授权，未改动 workflow。
- `dependabot-triage`：patch/minor 候选是否合入、是否收紧 `ignore: major` 仍等人工确认。

### 6.5 本轮改动

- 仅文档：`docs/maintenance/changelog/changelog-20261204.md`（本节）、`tasks/nightly-tasks.md`（依赖 PR 二次复核记录）。
- 未改动 `src/**`、`backend/**`、`.github/workflows/**`；不命中部署 workflow 的 `paths`，推送 `feature-1` 不会触发测试环境部署。

## 七、生产分支差异核查（22:25）

### 7.1 事实

- `origin/main` = `104b0a9`（2026-11-21，PR #295）。
- 五项任务的主提交均在 main：`e6e1cc6 / d68986c / dd3ace8 / 686aef0 / 27dc6c7`，`git merge-base --is-ancestor` 逐个返回 0。
- 两个后续提交不在 main：`dcf8738`（R141「继续」按钮跳转挂死兜底方向修复）、`8f5c9d1`（R105 完成情况适配层与页面测试）。

### 7.2 影响

- 生产 `src/composables/useNavigation.ts` 的 `stuckTimer` 内仍为 `if (isAlreadyAt(path))`（`git show origin/main:src/composables/useNavigation.ts` 第 253 行），而 `feature-1` 同处已改为 `if (!isAlreadyAt(path))`（第 257 行）。因此生产仍存在两种旧行为：①路由 push 挂死时兜底永不触发，用户被困在当前页反复点击；②push 已生效但 Promise 晚于阈值收尾时多做一次整页跳转，丢掉答题进度等 SPA 状态。
- 生产 `TeacherCompletionView.vue` 为 `27dc6c7` 的框架版；`8f5c9d1` 新增的 `src/adapters/completionAdapter.ts` 与页面测试未上线。任务 5 的验收只要求「基本框架 + 前端页面」，因此不构成功能阻塞。

### 7.3 处置

- 本轮不创建、不合并 `feature-1 → main` 的 PR，不推送 `main`；生产修复需按规则走人工审批发布流程。
- 已在 `tasks/nightly-tasks.md` 新增未完成项 `prod-missing-nav-fallback-fix`，等待人工决定是否发布。

# 变更记录 changelog-20261208

> 记录时间：2026-12-08 22:05–22:40
> 实施人：Trae 夜间开发代理
> 集成分支：feature-1（远端 https://github.com/Luo399/wenyan-platform.git）
> 说明：`tasks/nightly-tasks.md` 中五项主任务及其子功能均为 `[x]`，剩余 4 条未完成条目
> 全部依赖人工决策或服务器权限。本轮为「只读复核 + 台账更新」批次，不改动业务代码。
> 未启动本地前端/后端服务、未执行部署、未 SSH 云服务器、未读取或修改真实 `.env`、
> 未创建 `feature-1 → main` 的 PR。

## 一、五项夜间任务复核（2026-12-08）

复核口径：`git branch -r --contains <提交>` 判定落地范围；`gh run list --branch <分支>` 取各开发分支最新结论；
本轮额外在本地跑通全量前后端测试与静态检查（见第四节），不再仅依赖台账文字。

当前 `origin/feature-1` = `177abdb`（2026-12-07 22:09 +0800），工作区代码与远端一致。

| 编号 | 任务 | 开发分支 | 关键提交 | 分支最新 CI | 已并入 feature-1 | 已在 main |
|-----|------|---------|---------|------------|----------------|----------|
| R101 | 「继续」按钮跨浏览器延迟优化（<0.5s） | `trae/agent-101-nav-latency` + `trae/agent-107-nav-fallback-fix` | `e6e1cc6` + `dcf8738` | success（`36794305111`） | 是 | `e6e1cc6` 是；`dcf8738` 否 |
| R102 | 测试账密 `99999999` 学生登录失败修复 | `trae/agent-102-student-login-fix` | `d68986c` | success（`36802079473`） | 是 | 是 |
| R103 | 管理员教师/学生账密增删查改 | `trae/agent-103-admin-accounts` | `dd3ace8` | success（`36803145403`） | 是 | 是 |
| R104 | 教师删除本班学生账号（复用班级权限校验） | `trae/agent-104-teacher-student-crud` | `686aef0` | success（`36803332473`） | 是 | 是 |
| R105 | 教师查看学生完成情况（框架 + 页面） | `trae/agent-105-teacher-completion` + `trae/agent-108-progress-view-base` | `27dc6c7` + `8f5c9d1` | success（`36803519753`） | 是 | `27dc6c7` 是；`8f5c9d1` 否 |

### 1.1 R101：本轮按用户指定口径「确认 CI 通过并合并」

- 分支 `trae/agent-101-nav-latency` 唯一一条 `CI Checks` run `36794305111` 为 **success**，
  不需要修复重推；该提交已通过合并提交进入 `feature-1` 与 `main`。
- 代码抽查：`src/composables/useNavigation.ts` 的 `goNext/goPrev/goTo` 仅调用 `debugLog/debugWarn`，
  无 `console.*`；`src/**` 全量检索 `console.log` 仅剩 `src/utils/debug.ts` 的一处（受 `import.meta.env.DEV` 守卫）。
- 兜底方向修复 `dcf8738`（`stuckTimer` 内 `if (!isAlreadyAt(path))`）只在 `feature-1`，见第六节遗留项。

### 1.2 R102：登录链路四处根因复核

- `src/composables/useStudentQuery.ts`：未登录（无 token）直接返回空串、不发请求；
  已登录走 `/api/students/:id/name`（`requireAuth + queryRateLimit`）。
- `src/utils/api.ts`：401 分两支——`INVALID_CREDENTIALS` 原样透传；其余区分 `AUTH_REQUIRED` 与令牌失效。
- `backend/src/controllers/studentController.js`：安全列含 `student_name`，并提供 `name` 兼容别名。
- `backend/src/config/database.js`：`seedTestStudent` 在 `NODE_ENV=production` 直接跳过，注释与判断一致。

### 1.3 R103：管理员账密 CRUD 完整性复核

- `backend/src/controllers/adminController.js`：`getTeacher/updateTeacher/deleteTeacher`、
  `getStudent/updateStudent/deleteStudent` 齐备，且全部登记在文件末尾 `module.exports`。
- `backend/src/routes/index.js`：`GET/PUT/DELETE /api/admin/{teachers,students}` 均已注册，
  统一挂 `adminAuth = [requireAuthMiddleware, requireRole(['admin','super_admin'])]`。
- 前端：`src/services/adminService.ts` 覆盖教师/学生的列表、单查、增、改、删、重置口令、审批/驳回；
  `src/views/AdminConsoleView.vue` 逐项接线（第 334/386/392/399/407/421/456/462 行附近）。

### 1.4 R104：教师删除学生与班级范围鉴权

- `backend/src/controllers/teacherController.js` 的 `deleteStudent` 先取学生 `class_code`，
  再走 `teacherCanManageClass`；`module.exports` 已包含该方法。
- 路由 `DELETE /api/teacher/students/:studentId` 挂 `[requireAuthMiddleware, requireRole('teacher')]`。
- 前端 `src/views/AnswerQueryView.vue` 的删除入口调用 `deleteStudent`（第 969 行附近），无裸 fetch。

### 1.5 R105：完成情况框架与页面

- 后端 `getStudentsCompletion` + 路由 `GET /api/teacher/completion/students` 已注册；
  前端 `TeacherCompletionView.vue`、`src/services/teacherCompletionService.ts`、
  `src/adapters/completionAdapter.ts` 三层齐备，路由 `/teacher-completion` 懒加载、
  `AnswerQueryView` 有入口链接。

## 二、本批变更明细

### R119 遗留四项复核与台账更新

| 字段 | 内容 |
|-----|------|
| 变更编号 | R119 |
| 变更类型 | docs |
| 变更描述 | ①独立复核五项夜间任务的代码与测试（本地全量跑通）；②`dependabot-triage` 实时重取 18 条开放 PR 检查状态，与 12-07 一致；③`prod-missing-nav-fallback-fix` 复核 `dcf8738` 仍未进入 `main`；④`prod-missing-optional-keys` 只读实测看板接口仍 503；⑤`prod-pm2-node-version-unverified` 记录仍无 SSH 权限、未探测；⑥新增本变更记录 |
| 变更时间 | 2026-12-08 |
| 影响范围 | `tasks/nightly-tasks.md`、`docs/maintenance/changelog/changelog-20261208.md`（新增） |
| 测试状态 | 不涉及业务代码；本地静态检查与全量测试结果见第四节 |
| 上线状态 | 纯文档；`docs/**`、`tasks/**` 不在 `ci-checks.yml` 与两个部署 workflow 的 `paths` 过滤内，推送 `feature-1` 不会触发 `CI Checks` 或部署；`E2E Test` 的 push fallback 无 `paths` 过滤，会对测试环境跑一次 |

## 三、分支与合并路径

| 分支 | 说明 |
|-----|------|
| `trae/agent-119-nightly-recheck` | 基于 `origin/feature-1`@`177abdb`，仅含台账与本变更记录 |
| `feature-1`（同步） | 以 `--no-ff` 合并该分支，合并提交信息：`merge: 合并 trae/agent-119-nightly-recheck 到 feature-1` |
| `main` | 本轮不推送、不合并；上线仍走人工审批 PR |

推送通道：本机 `github.com:443` 直连被阻断，全部 push / fetch 走
`git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/"`；
远端查询与 CI 轮询走 `gh`。

## 四、本地静态检查与测试结果（2026-12-08）

- `npm run type-check`（`vue-tsc --build`）：0 错误。
- `npm run lint:ci`：`oxlint .` 0 warnings / 0 errors（327 个文件），`eslint . --cache` 退出码 0。
- 前端全量单测 `npm test`（`vitest run`）：**75 个文件 / 1156 例全部通过**。
- 后端全量测试（环境变量与 CI `backend-check` 对齐：`NODE_ENV=test`、`DB_PATH=:memory:`、
  `JWT_SECRET=ci-test-secret`、`AUTH_SECRET=''`）：
  `npx jest --runInBand --testTimeout=60000` → **32 suites / 559 例全部通过**。
- 本轮定向复核（对应五任务）同样全绿：后端 `admin-accounts / teacher-students / teacher-completion /
  student-login / seed-production` 共 50 例；前端 `useNavigation / BackContinue / adminService /
  AdminConsoleView / TeacherCompletionView / completionAdapter / apiAuth401` 共 89 例。

## 五、远端与生产只读观测（22:05–22:20）

- `origin/feature-1` = `177abdb`，`origin/main` = `104b0a9`；`origin/feature-1` 领先 `origin/main` 28 个提交。
- `origin/feature-1` 最新 `E2E Test (Playwright)` run `47838620356`（2026-12-07 14:09Z）：**success**。
  `feature-1` 近两轮只有 `docs/**`、`tasks/**` 变更，不匹配 `ci-checks.yml` 的 `paths`，故没有新的 `CI Checks`。
- `GET https://api.classicalab.cn/api/home/dashboard` → HTTP 503（`DASHBOARD_AUTH_NOT_CONFIGURED`，未变化）。
- `https://test.classicalab.cn/` → HTTP 200。
- 依赖 PR（`gh pr list --json statusCheckRollup`）：开放 18 条，全部指向 `feature-1`。
  全绿 10 条：`#299 / #298 / #291 / #288 / #282 / #279`（patch/minor）与
  `#292 / #289 / #287 / #285`（major，7/7 全绿）；有红 8 条：
  `#296 / #286 / #284 / #281 / #280 / #278 / #277 / #276`。
  当前没有开放的 `feature-1 → main` 发布 PR，也没有非 dependabot 的待合并 PR。

### 5.1 本轮推送与 Actions 结果

- `trae/agent-119-nightly-recheck`@`ac1eea3` 推送后 `gh run list` 为空：该提交只含
  `docs/**` 与 `tasks/**`，不在 `ci-checks.yml` 的 `paths` 内，`E2E Test` 的 push 触发也限定 `feature-1`，
  因此没有触发任何 workflow（已查询确认，不存在排队中的运行）。
- `feature-1` 合并提交 `5289407`（`177abdb..5289407`）推送后，`CI Checks` 与两个测试环境部署
  同样因 `paths` 过滤未触发；`E2E Test (Playwright)` push fallback 运行 run `48078277627`：**success**。

## 六、未完成与阻塞项（状态未变）

- **`dependabot-triage`**：patch/minor 全绿候选是否合入、是否把三个 npm 生态收紧为
  `ignore: update-types: ["version-update:semver-major"]`，仍等人工确认；本轮未合并任何 PR、未改 `dependabot.yml`。
- **`prod-missing-nav-fallback-fix`**：`git branch -r --contains dcf8738` 只有 `feature-1`。
  `feature-1` 在本轮合并前领先 `main` 28 个提交，合并后为 30 个（新增的 2 个均为文档提交），
  创建发布 PR 会一次性带上整批改动，属发布决策；本轮不创建、不合并 `feature-1 → main` 的 PR。
- **`prod-missing-optional-keys`**：需人工往生产 `backend/.env` 追加 `DASHBOARD_PASSWORD` / `DEEPSEEK_API_KEY`
  后 `pm2 restart wenyan-backend --update-env`，或建同名 GitHub Secret；本轮无 SSH、不碰云端配置。
- **`prod-pm2-node-version-unverified`**：需人工登录服务器执行 `pm2 describe wenyan-backend` /
  `pm2 env <id>`，或授权在部署 workflow 增加只读版本探测；本轮环境隔离下未做任何探测。
- **`environment: production` 的 Required reviewers 未配置**：属 GitHub 设置侧，本轮未改动。

## 七、复现命令

```powershell
# 前端静态检查与全量单测
npm run type-check
npm run lint:ci
npm test

# 后端全量测试（对齐 CI backend-check 的环境变量）
cd backend
$env:NODE_ENV='test'; $env:DB_PATH=':memory:'; $env:JWT_SECRET='ci-test-secret'; $env:AUTH_SECRET=''
npx jest --runInBand --testTimeout=60000

# 提交落地范围与远端只读观测
git branch -r --contains dcf8738
git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/" fetch origin feature-1 main
gh run list --branch feature-1 --limit 8 --json status,conclusion,name,databaseId
curl.exe -sS -m 30 -o - -w "`nHTTP:%{http_code}`n" https://api.classicalab.cn/api/home/dashboard
```

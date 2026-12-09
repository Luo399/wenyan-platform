# 变更记录 changelog-20261209

> 记录时间：2026-12-09 22:08–22:40
> 实施人：Trae 夜间开发代理
> 集成分支：feature-1（远端 https://github.com/Luo399/wenyan-platform.git）
> 说明：`tasks/nightly-tasks.md` 中五项主任务及其子功能均为 `[x]`，剩余 4 条未完成条目
> 全部依赖人工决策或服务器权限。本轮为「只读复核 + 本地全量验证 + 台账更新」批次，不改动业务代码。
> 未启动本地前端/后端服务、未执行部署、未 SSH 云服务器、未读取或修改真实 `.env`、
> 未创建 `feature-1 → main` 的 PR。

## 一、五项夜间任务复核（2026-12-09）

复核口径：`git branch -r --contains <提交>` 判定落地范围；`gh run list --branch <分支>` 重新取各开发分支最新结论；
本地实测类型检查、lint、前端全量单测、后端全量测试（见第四节），不依赖台账文字。

当前 `origin/feature-1` = `b03a14a`（2026-12-08 22:14 +0800），工作区代码与远端一致；
`origin/main` = `104b0a9`（2026-11-21 19:23 +0800）。

| 编号 | 任务 | 开发分支 | 关键提交 | 分支最新 CI（本次实查） | 已并入 feature-1 | 已在 main |
|-----|------|---------|---------|------------|----------------|----------|
| R101 | 「继续」按钮跨浏览器延迟优化（<0.5s） | `trae/agent-101-nav-latency` + `trae/agent-107-nav-fallback-fix` | `e6e1cc6` + `dcf8738` | success（`36794305111` / `44913063424`） | 是 | `e6e1cc6` 是；`dcf8738` 否 |
| R102 | 测试账密 `99999999` 学生登录失败修复 | `trae/agent-102-student-login-fix` | `d68986c` | success（`36802079473`） | 是 | 是 |
| R103 | 管理员教师/学生账密增删查改 | `trae/agent-103-admin-accounts` | `dd3ace8` | success（`36803145403`） | 是 | 是 |
| R104 | 教师删除本班学生账号（复用班级权限校验） | `trae/agent-104-teacher-student-crud` | `686aef0` | success（`36803332473`） | 是 | 是 |
| R105 | 教师查看学生完成情况（框架 + 页面） | `trae/agent-105-teacher-completion` + `trae/agent-108-progress-view-base` | `27dc6c7` + `8f5c9d1` | success（`36803519753` / `44913928879`） | 是 | `27dc6c7` 是；`8f5c9d1` 否 |

### 1.1 R101：延迟优化与兜底方向

- `trae/agent-101-nav-latency` 最新 `CI Checks` run `36794305111` 为 **success**，无需修复重推。
- `src/composables/useNavigation.ts` 实测无 `console.*`：`goNext` 使用 `debugLog/debugWarn`，
  第 116 行输出跳转耗时，第 117 行以 `NAV_LATENCY_WARN_MS = 500` 为阈值告警。
- 兜底判断为第 257 行 `if (!isAlreadyAt(path))`，方向修复 `dcf8738` 仍在 `feature-1`、未进入 `main`（见第六节）。

### 1.2 R102：登录链路四处根因

- `backend/src/routes/index.js` 第 67 行仍注册 `GET /api/students/:studentId/name`（`requireAuth + queryRateLimit`），
  承接登录页姓名回显；`StudentLoginView` 未登录时不再调用需鉴权接口。
- `src/utils/api.ts` 的 401 分流保持两支（`INVALID_CREDENTIALS` 透传 / 会话类提示）；
  `studentController` 同时返回 `student_name` 与 `name`；`seedTestStudent` 在 `NODE_ENV=production` 跳过。

### 1.3 R103：管理员账密 CRUD

- `backend/src/controllers/adminController.js` 第 727 行 `module.exports` 已收录
  `getTeacher/updateTeacher/deleteTeacher`、`getStudent/updateStudent/deleteStudent`、`deleteStudent`（第 704 行）等；
  路由清单 `GET/PUT/DELETE /api/admin/{teachers,students}` 齐备。
- 前端 `src/services/adminService.ts` 与 `src/views/AdminConsoleView.vue` 逐项接线，无裸 fetch。

### 1.4 R104：教师删除学生与班级范围

- `backend/src/controllers/teacherController.js` 第 357 行 `deleteStudent`，第 497 行已登记导出；
  `backend/src/routes/index.js` 第 113 行 `DELETE /api/teacher/students/:studentId` 挂 `teacherAuth`。
- 权限校验复用 `teacherCanManageClass`，越权 403 由 `backend/tests/teacher-students.test.js` 覆盖。

### 1.5 R105：完成情况框架与页面

- 后端 `GET /api/teacher/completion/students` 已注册（`routes/index.js` 第 39 行路由清单）。
- 前端 `TeacherCompletionView.vue` + `src/services/teacherCompletionService.ts` + `src/adapters/completionAdapter.ts` 三层齐备，
  路由 `/teacher-completion` 懒加载。

## 二、本批变更明细

### R120 遗留四项复核与台账更新

| 字段 | 内容 |
|-----|------|
| 变更编号 | R120 |
| 变更类型 | docs |
| 变更描述 | ①重新取七个开发分支的最新 `CI Checks` 结论，均为 success；②本地跑通类型检查、lint、前端 1156 例与后端 559 例测试；③按红线做全量静态扫描（`console.log`、裸数据 `fetch`、组件内 `router.push`、组件内 `localStorage`、单单词组件名）；④`dependabot-triage` 实时重取 18 条开放 PR 检查状态；⑤`prod-missing-nav-fallback-fix` 复核 `dcf8738` / `8f5c9d1` 仍未进入 `main`；⑥`prod-missing-optional-keys` 只读实测看板接口仍 503；⑦`prod-pm2-node-version-unverified` 仍无 SSH 权限、未探测；⑧新增本变更记录并追加台账复核行 |
| 变更时间 | 2026-12-09 |
| 影响范围 | `tasks/nightly-tasks.md`、`docs/maintenance/changelog/changelog-20261209.md`（新增） |
| 测试状态 | 不涉及业务代码；本地静态检查与全量测试结果见第四节 |
| 上线状态 | 纯文档；`docs/**`、`tasks/**` 不在 `ci-checks.yml` 与两个部署 workflow 的 `paths` 过滤内，推送 `feature-1` 不触发 `CI Checks` 与部署；`E2E Test` 的 push fallback 无 `paths` 过滤，会对测试环境跑一次 |

## 三、分支与合并路径

| 分支 | 说明 |
|-----|------|
| `trae/agent-120-nightly-recheck` | 基于 `origin/feature-1`@`b03a14a`，仅含台账与本变更记录 |
| `feature-1`（同步） | 以 `--no-ff` 合并该分支，合并提交信息：`merge: 合并 trae/agent-120-nightly-recheck 到 feature-1` |
| `main` | 本轮不推送、不合并；上线仍走人工审批 PR |

推送通道：本机 `github.com:443` 直连被阻断，全部 push / fetch 走
`git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/"`；
远端查询与 CI 轮询走 `gh`。

## 四、本地静态检查与测试结果（2026-12-09）

- `npm run type-check`（`vue-tsc --build`）：0 错误。
- `npm run lint:ci`：`oxlint` 0 warnings / 0 errors（327 个文件），`eslint . --cache` 退出码 0。
- 前端全量单测 `npm test`（`vitest run`）：**75 个文件 / 1156 例全部通过**。
- 后端全量测试（环境变量与 CI `backend-check` 对齐：`NODE_ENV=test`、`DB_PATH=:memory:`、
  `JWT_SECRET=ci-test-secret`、`AUTH_SECRET=''`）：
  `npx jest --runInBand --testTimeout=60000` → **32 suites / 559 例全部通过**。

### 4.1 红线静态扫描结果

| 检查项 | 结果 |
|-------|------|
| 生产构建 `console.log` | `src/**` 仅 `src/utils/debug.ts:24` 一处，受 `import.meta.env.DEV` 守卫 |
| 组件直接 `fetch('/data/...')` | 无实际违规；`MultiRoleReading.vue:50` 是「禁止直接 fetch」的注释说明，数据走 `useDataLoader` |
| 组件内 `router.push` | `NewMenu.vue:160`（非顺序菜单入口，规则允许的例外）、`StudentDisplay.vue:150`（跳登录页的鉴权流程例外） |
| 组件内 `localStorage` | 无调用点；`AdaptQuiz.vue:338` 仅为说明注释 |
| 单单词组件名 | `src/components` 下无单单词 PascalCase 的 `.vue` 文件 |
| 新增 controller 导出 | `adminController` / `teacherController` / `studentController` 的 `module.exports` 均含新增方法 |

## 五、远端与生产只读观测（22:08–22:20）

- `origin/feature-1` = `b03a14a`，`origin/main` = `104b0a9`；
  `origin/feature-1` 领先 `origin/main` 32 个提交，落后 2 个（`main` 上 `c5b93a3`/`104b0a9` 是 2026-11-21 合入的 PR #294/#295，
  合的是当时的 `feature-1` 快照；两分支 merge-base 为 `5422aa0`）。
- `origin/feature-1` 最近一轮 `E2E Test (Playwright)` run `48079157626`（2026-12-08 14:14Z）：**success**。
  `feature-1` 近两轮只改 `docs/**`、`tasks/**`，不匹配 `ci-checks.yml` 的 `paths`，故没有新的 `CI Checks`。
- `GET https://api.classicalab.cn/api/home/dashboard` → HTTP 503（`DASHBOARD_AUTH_NOT_CONFIGURED`，未变化）。
- `https://test.classicalab.cn/` → HTTP 200。
- 依赖 PR（`gh pr list --json statusCheckRollup`）：开放 18 条，全部指向 `feature-1`。
  全绿 10 条：`#299 / #298 / #292 / #291 / #289 / #288 / #287 / #285 / #282 / #279`；
  有红 8 条：`#296 / #286 / #284 / #281 / #280 / #278 / #277 / #276`。与 2026-12-08 完全一致。
  当前没有开放的 `feature-1 → main` 发布 PR，也没有非 dependabot 的待合并 PR。

### 5.1 本轮推送与 Actions 结果

- `trae/agent-120-nightly-recheck`@`2c8e205` 推送后 `gh run list --branch` 返回空：该提交只含
  `docs/**` 与 `tasks/**`，不在 `ci-checks.yml` 的 `paths` 内；`E2E Test` 的 push 触发限定 `feature-1`，
  因此没有触发任何 workflow（已查询确认，不存在排队中的运行）。
- `feature-1` 合并提交 `3125bce`（`b03a14a..3125bce`）推送后，`CI Checks` 与两个测试环境部署
  同样因 `paths` 过滤未触发；`E2E Test (Playwright)` push fallback 运行 run `48320939037`
  （2026-12-09 14:11:57Z 起）：**success**，job `e2e-test` 全部步骤通过。

## 六、未完成与阻塞项（状态未变）

- **`dependabot-triage`**：patch/minor 全绿候选是否合入、是否把三个 npm 生态收紧为
  `ignore: update-types: ["version-update:semver-major"]`，仍等人工确认；本轮未合并任何 PR、未改 `dependabot.yml`。
- **`prod-missing-nav-fallback-fix`**：`git merge-base --is-ancestor dcf8738 origin/main` 返回 1，
  `8f5c9d1` 同样返回 1；两者只在 `feature-1`。创建发布 PR 会一次性带上整批 32 个提交，属发布决策；
  本轮不创建、不合并 `feature-1 → main` 的 PR。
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
git merge-base --is-ancestor dcf8738 origin/main; echo $LASTEXITCODE
git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/" fetch origin feature-1 main
gh run list --branch feature-1 --limit 8 --json status,conclusion,name,databaseId
gh pr list --state open --json number,headRefName,statusCheckRollup
curl.exe -sS -m 30 -o - -w "`nHTTP:%{http_code}`n" https://api.classicalab.cn/api/home/dashboard
```

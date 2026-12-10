# 变更记录 changelog-20261210

> 记录时间：2026-12-10 22:04–22:45
> 实施人：Trae 夜间开发代理
> 集成分支：feature-1（远端 https://github.com/Luo399/wenyan-platform.git）
> 说明：`tasks/nightly-tasks.md` 中五项主任务及其子功能均为 `[x]`，剩余 4 条未完成条目
> 全部依赖人工决策或服务器权限。本轮为「只读复核 + 本地全量验证 + 台账更新」批次，不改动业务代码。
> 未启动本地前端/后端服务、未执行部署、未 SSH 云服务器、未读取或修改真实 `.env`、
> 未创建 `feature-1 → main` 的 PR。

## 一、五项夜间任务复核（2026-12-10）

复核口径：`git branch -r --contains <提交>` 判定落地范围；`gh run list --branch <分支>` 重新取各开发分支最新结论；
本地实测类型检查、lint、前端全量单测、后端全量测试（见第四节），不依赖台账文字。

当前 `origin/feature-1` = `b705cfe`（2026-12-09 22:15 +0800），工作区代码与远端一致；
`origin/main` = `104b0a9`（2026-11-21 19:23 +0800）。

| 编号 | 任务 | 开发分支 | 关键提交 | 分支最新 CI（本次实查） | 已并入 feature-1 | 已在 main |
|-----|------|---------|---------|------------|----------------|----------|
| R101 | 「继续」按钮跨浏览器延迟优化（<0.5s） | `trae/agent-101-nav-latency` + `trae/agent-107-nav-fallback-fix` | `e6e1cc6` + `dcf8738` | success（`36794305111` / `44913063424`） | 是 | `e6e1cc6` 是；`dcf8738` 否 |
| R102 | 测试账密 `99999999` 学生登录失败修复 | `trae/agent-102-student-login-fix` | `d68986c` | success（`36802079473`） | 是 | 是 |
| R103 | 管理员教师/学生账密增删查改 | `trae/agent-103-admin-accounts` | `dd3ace8` | success（`36803145403`） | 是 | 是 |
| R104 | 教师删除本班学生账号（复用班级权限校验） | `trae/agent-104-teacher-student-crud` | `686aef0` | success（`36803332473`） | 是 | 是 |
| R105 | 教师查看学生完成情况（框架 + 页面） | `trae/agent-105-teacher-completion` + `trae/agent-108-progress-view-base` | `27dc6c7` + `8f5c9d1` | success（`36803519753` / `44913928879`） | 是 | `27dc6c7` 是；`8f5c9d1` 否 |

### 1.1 R101：延迟优化与兜底方向

- `src/composables/useNavigation.ts` 全文件不含 `console.*`：`goNext` 统一走 `debugLog/debugWarn`。
- 第 116 行输出 `sync/total` 耗时，第 117–119 行以 `NAV_LATENCY_WARN_MS = 500`（第 42 行）为阈值告警。
- 兜底判断为第 257 行 `if (!isAlreadyAt(path))`（`dcf8738` 的修复方向），注释第 254–256 行写明原实现方向写反。
- `dcf8738` 只在 `feature-1`，未进入 `main`（见第六节）。

### 1.2 R102：登录链路四处根因

- `backend/src/routes/index.js` 第 171 行仍注册 `GET /api/students/:studentId/name`（需登录），
  承接登录页姓名回显；`src/utils/api.ts` 第 244–254 行保持 401 分流：`INVALID_CREDENTIALS` 透传、
  `AUTH_REQUIRED` 与令牌失效分别提示。
- `backend/src/controllers/studentController.js` 第 69–70 行保留 `name: row.student_name` 兼容别名，
  `getStudentPublicName`（第 80 行）已在第 206 行 `module.exports` 登记。
- `backend/src/config/database.js` 第 622–628 行 `seedTestStudent()` 在 `NODE_ENV === 'production'` 时直接跳过，
  与注释一致。

### 1.3 R103：管理员账密 CRUD

- `backend/src/controllers/adminController.js` 提供 `listTeachers / getTeacher / updateTeacher / deleteTeacher /
  resetTeacher / setTeacherStatus / approveTeacher / rejectTeacher / listStudents / getStudent / createStudent /
  updateStudent / deleteStudent / resetStudent`，第 727 行 `module.exports` 全部登记。
- 路由齐备：`/api/admin/teachers`（含 `:phone` 的 GET/PUT/DELETE/reset-password/status/approve/reject）与
  `/api/admin/students`（含 `:studentId` 的 GET/POST/PUT/DELETE/reset-password），全部挂 `adminAuth`。
- 前端 `src/views/AdminConsoleView.vue` 经 `src/services/adminService.ts` 调用，无裸 fetch。

### 1.4 R104：教师删除学生与班级范围

- `backend/src/controllers/teacherController.js` 第 357 行 `deleteStudent`，第 372 行复用
  `teacherCanManageClass(teacherId, student.class_code)`，第 497 行已登记导出。
- `backend/src/routes/index.js` 第 113 行 `DELETE /api/teacher/students/:studentId` 挂 `teacherAuth`；
  越权 403 由 `backend/tests/teacher-students.test.js` 覆盖（本轮后端全量测试通过）。

### 1.5 R105：完成情况框架与页面

- 后端 `GET /api/teacher/completion/students` 注册于 `routes/index.js` 第 120 行（`teacherAuth`）。
- 前端三层齐备：`src/views/TeacherCompletionView.vue`、`src/services/teacherCompletionService.ts`、
  `src/adapters/completionAdapter.ts`；路由 `/teacher-completion` 在 `src/router/index.ts` 第 131–133 行懒加载。

## 二、本批变更明细

### R121 遗留四项复核与台账更新

| 字段 | 内容 |
|-----|------|
| 变更编号 | R121 |
| 变更类型 | docs |
| 变更描述 | ①重取七个开发分支最新 `CI Checks` 结论，均为 success；②本地跑通类型检查、lint、前端 1156 例与后端 559 例测试；③按红线做全量静态扫描（`console.log`、裸数据 `fetch`、组件内 `router.push`、组件内 `localStorage`、单单词组件名、控制器导出）；④`dependabot-triage` 实时重取 18 条开放 PR 检查状态；⑤`prod-missing-nav-fallback-fix` 复核 `dcf8738` / `8f5c9d1` 仍未进入 `main`；⑥`prod-missing-optional-keys` 只读实测看板接口仍 503；⑦`prod-pm2-node-version-unverified` 仍无 SSH 权限、未探测；⑧新增本变更记录并追加台账复核行 |
| 变更时间 | 2026-12-10 |
| 影响范围 | `tasks/nightly-tasks.md`、`docs/maintenance/changelog/changelog-20261210.md`（新增） |
| 测试状态 | 不涉及业务代码；本地静态检查与全量测试结果见第四节 |
| 上线状态 | 纯文档；`docs/**`、`tasks/**` 不在 `ci-checks.yml` 与部署 workflow 的 `paths` 过滤内，推送 `feature-1` 不触发 `CI Checks` 与部署；`E2E Test` 的 push fallback 会对测试环境跑一次 |

## 三、分支与合并路径

| 分支 | 说明 |
|-----|------|
| `trae/agent-121-nightly-recheck` | 基于 `origin/feature-1`@`b705cfe`，仅含台账与本变更记录 |
| `feature-1`（同步） | 以 `--no-ff` 合并该分支，合并提交信息：`merge: 合并 trae/agent-121-nightly-recheck 到 feature-1` |
| `main` | 本轮不推送、不合并；上线仍走人工审批 PR |

推送通道：本机 `github.com:443` 直连被阻断，全部 push / fetch 走
`git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/"`；
远端查询与 CI 轮询走 `gh`。

## 四、本地静态检查与测试结果（2026-12-10）

- `npm run type-check`（`vue-tsc --build`）：0 错误。
- `npm run lint:ci`：`oxlint` 0 warnings / 0 errors（327 个文件），`eslint . --cache` 退出码 0。
- 前端全量单测 `npm test`（`vitest run`）：**75 个文件 / 1156 例全部通过**（28.50s）。
- 后端全量测试（环境变量与 CI `backend-check` 对齐：`NODE_ENV=test`、`DB_PATH=:memory:`、
  `JWT_SECRET=ci-test-secret`、`AUTH_SECRET=''`）：
  `npx jest --runInBand --testTimeout=60000` → **32 suites / 559 例全部通过**（111.29s）。

### 4.1 红线静态扫描结果

| 检查项 | 结果 |
|-------|------|
| 生产构建 `console.log` | `src/**` 仅 `src/utils/debug.ts:24` 一处，受 `import.meta.env.DEV` 守卫 |
| 组件直接 `fetch('/data/...')` | 无实际违规；`MultiRoleReading.vue:50` 是「禁止直接 fetch」的注释说明 |
| 组件内 `router.push` | `NewMenu.vue:160`（非顺序菜单入口，规则允许的例外）、`StudentDisplay.vue:150`（跳登录页的鉴权流程例外） |
| 组件内 `localStorage` | `src/components/**` 无调用点 |
| 单单词组件名 | `src/components` 递归扫描无单词 PascalCase 的 `.vue` 文件 |
| 控制器导出 | `adminController` / `teacherController` / `studentController` 的 `module.exports` 均含新增方法 |

## 五、远端与生产只读观测（22:10–22:25）

- `origin/feature-1` = `b705cfe`，`origin/main` = `104b0a9`；两分支 merge-base 为 `5422aa0`，
  `feature-1` 领先 36 个提交、落后 2 个。
- `origin/feature-1` 最近 `E2E Test (Playwright)`：`48321650612` success（2026-12-09 批次推送后自动跑）。
- `GET https://api.classicalab.cn/api/home/dashboard` → HTTP 503（状态未变）。
- `https://test.classicalab.cn/` → HTTP 200。
- 生产首页 `<meta name="build-id" content="c5b93a3">`（与 `main` 的 PR #294 产物一致）。
- 依赖 PR：开放 18 条，全部指向 `feature-1`，全绿 10 条（`#299/#298/#292/#291/#289/#288/#287/#285/#282/#279`），
  有红 8 条（`#296/#286/#284/#281/#280/#278/#277/#276`，各 1 项检查失败）。与 2026-12-09 一致。
  当前没有 `feature-1 → main` 的发布 PR，也没有非 dependabot 的待合并 PR。

### 5.1 新观察：`main` 上的生产 E2E 自 2026-11-21 起为 failure

- `gh run list --branch main` 显示最近 4 条：`CI Checks` `44898315101`/`44898847596` success、
  `Deploy Frontend to Aliyun OSS` `44898315065` success、`E2E Test (Playwright)` `44898315074` **failure**。
- 该 E2E 由 PR #294 合并后（2026-11-21 11:16Z）的部署触发，失败 job `e2e-test` 的 4 条用例
  （`playwright/e2e/auth.spec.ts` A1/A2、`playwright/e2e/404.spec.ts` F1/F2）均报
  `page.goto: net::ERR_ABORTED; maybe frame was detached?`，单条耗时约 37s，属生产侧加载中断。
- PR #295（`104b0a9`）只改文档，未触发部署，生产 E2E 此后未复跑；因此这是「存量红」，不是本轮引入。
  本轮环境隔离下不做生产侧排查，仅记录待人工复跑确认（Actions → E2E Test (Playwright) → Run workflow）。

### 5.2 本轮推送与 Actions 结果

- 待补充（分支推送后回填）。

## 六、未完成与阻塞项（状态未变）

- **`dependabot-triage`**：patch/minor 全绿候选是否合入、是否把三个 npm 生态收紧为
  `ignore: update-types: ["version-update:semver-major"]`，仍等人工确认；本轮未合并任何 PR、未改 `dependabot.yml`。
- **`prod-missing-nav-fallback-fix`**：`dcf8738` 与 `8f5c9d1` 的 `git merge-base --is-ancestor ... origin/main`
  均返回 1，只在 `feature-1`。创建发布 PR 会一次性带上 36 个提交，属发布决策；本轮不创建、不合并。
- **`prod-missing-optional-keys`**：需人工往生产 `backend/.env` 追加 `DASHBOARD_PASSWORD` / `DEEPSEEK_API_KEY`
  后 `pm2 restart wenyan-backend --update-env`，或建同名 GitHub Secret；本轮无 SSH、不碰云端配置。
- **`prod-pm2-node-version-unverified`**：需人工登录服务器执行 `pm2 describe wenyan-backend` /
  `pm2 env <id>`，或授权在部署 workflow 增加只读版本探测；本轮未做任何探测。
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
curl.exe -sS -m 30 -o NUL -w "%{http_code}" https://api.classicalab.cn/api/home/dashboard
```

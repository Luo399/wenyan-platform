# 变更记录 changelog-20261211

> 记录时间：2026-12-11 22:00–22:40
> 实施人：Trae 夜间开发代理
> 集成分支：feature-1（远端 https://github.com/Luo399/wenyan-platform.git）
> 说明：`tasks/nightly-tasks.md` 中五项主任务及其子功能均为 `[x]`，剩余 4 条未完成条目
> 全部依赖人工决策或服务器权限。本轮为「只读复核 + 本地全量验证 + 台账更新」批次，不改动业务代码。
> 未启动本地前端/后端服务、未执行部署、未 SSH 云服务器、未读取或修改真实 `.env`、
> 未创建 `feature-1 → main` 的 PR。

## 一、五项夜间任务复核（2026-12-11）

复核口径：`git merge-base --is-ancestor <提交> origin/<分支>` 判定落地范围（用退出码，不看输出）；
`gh run list --branch <分支>` 重新取各开发分支最新结论；本地实测类型检查、lint、前端全量单测、
后端全量测试（见第四节），不依赖台账文字。

当前 `origin/feature-1` = `d13c321`（2026-12-10 22:09 +0800），工作区代码与远端一致；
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
- 第 42 行阈值 `NAV_LATENCY_WARN_MS = 500`，第 49 行 `NAV_STUCK_FALLBACK_MS = 8000`；
  第 117–119 行在 `totalCost > 500` 时告警，第 125 行 `sync_cost` 随埋点上报。
- 兜底判断为第 257 行 `if (!isAlreadyAt(path))`（`dcf8738` 的修复方向），第 258 行仅在未落地时整页兜底。
- `dcf8738` 只在 `feature-1`，未进入 `main`（见第六节）；`origin/main` 同处仍是 `if (isAlreadyAt(path))`。

### 1.2 R102：登录链路四处根因

- `backend/src/routes/index.js` 第 171 行仍注册 `GET /api/students/:studentId/name`（需登录），
  承接登录页姓名回显；`src/utils/api.ts` 第 244–245 行 `INVALID_CREDENTIALS` 原样透传，
  第 253–254 行把 `AUTH_REQUIRED`（提示「需要登录」）与令牌失效（提示「登录已过期，请重新登录」）分开。
- `backend/src/controllers/studentController.js` 第 69–70 行保留 `name: row.student_name` 兼容别名，
  `getStudentPublicName`（第 80 行）已在第 206 行 `module.exports` 登记。
- `backend/src/config/database.js` 第 622 行 `seedTestStudent()` 在第 625 行以
  `process.env.NODE_ENV === 'production'` 直接跳过，判断与注释一致。

### 1.3 R103：管理员账密 CRUD

- `backend/src/controllers/adminController.js` 第 727–744 行 `module.exports` 登记
  `listTeachers / getTeacher / updateTeacher / deleteTeacher / resetTeacher / setTeacherStatus /
  approveTeacher / rejectTeacher / listStudents / getStudent / createStudent / updateStudent /
  deleteStudent / resetStudent / listPasswordResets / createTeacher / getGradesAndClasses`。
- 路由齐备：`routes/index.js` 第 132–157 行 `/api/admin/teachers`（含 `:phone` 的
  GET/PUT/DELETE/reset-password/status/approve/reject 与 `POST /api/admin/teachers`），
  第 142–148 行 `/api/admin/students`（含 `:studentId` 的 GET/POST/PUT/DELETE/reset-password），全部挂 `adminAuth`。
- 前端 `src/views/AdminConsoleView.vue` 经 `src/services/adminService.ts` 调用，无裸 fetch。

### 1.4 R104：教师删除学生与班级范围

- `backend/src/controllers/teacherController.js` 第 490–498 行 `module.exports` 含 `deleteStudent`
  与 `getStudentsCompletion`；删除后再复用 `services/authService.teacherCanManageClass`。
- `routes/index.js` 第 109–120 行教师侧学生 CRUD 与 `GET /api/teacher/completion/students` 全挂 `teacherAuth`；
  越权 403 由 `backend/tests/teacher-students.test.js` 覆盖（本轮后端全量测试通过）。

### 1.5 R105：完成情况框架与页面

- 后端 `GET /api/teacher/completion/students` 注册于 `routes/index.js` 第 120 行。
- 前端三层齐备：`src/views/TeacherCompletionView.vue`、`src/services/teacherCompletionService.ts`、
  `src/adapters/completionAdapter.ts`；路由 `/teacher-completion` 在 `src/router/index.ts` 第 131–133 行懒加载。
- 测试在位：`tests/views/TeacherCompletionView.spec.ts`、`tests/adapters/completionAdapter.spec.ts`。

## 二、本批变更明细

### R122 遗留四项复核与台账更新

| 字段 | 内容 |
|-----|------|
| 变更编号 | R122 |
| 变更类型 | docs |
| 变更描述 | ①重取七个开发分支最新 `CI Checks` 结论，均为 success；②本地跑通类型检查、lint、前端 1156 例与后端 559 例测试；③按红线做静态扫描（`console.log`、裸数据 `fetch`、组件内 `router.push`、控制器导出）；④`dependabot-triage` 实时重取 18 条开放 PR 检查状态；⑤`prod-missing-nav-fallback-fix` 复核 `dcf8738` / `8f5c9d1` 仍未进入 `main`；⑥`prod-missing-optional-keys` 只读实测看板接口仍 503；⑦`prod-pm2-node-version-unverified` 仍无 SSH 权限、未探测；⑧新增本变更记录并追加台账复核行 |
| 变更时间 | 2026-12-11 |
| 影响范围 | `tasks/nightly-tasks.md`、`docs/maintenance/changelog/changelog-20261211.md`（新增） |
| 测试状态 | 不涉及业务代码；本地静态检查与全量测试结果见第四节 |
| 上线状态 | 纯文档；`docs/**`、`tasks/**` 不在 `ci-checks.yml` 与两个部署 workflow 的 `paths` 过滤内，推送 `feature-1` 不触发 `CI Checks` 与部署；`E2E Test (Playwright)` 的 push fallback 会对测试环境跑一次 |

## 三、分支与合并路径

| 分支 | 说明 |
|-----|------|
| `trae/agent-122-nightly-recheck` | 基于 `origin/feature-1`@`d13c321`，仅含台账与本变更记录 |
| `feature-1`（同步） | 以 `--no-ff` 合并该分支，合并提交信息：`merge: 合并 trae/agent-122-nightly-recheck 到 feature-1` |
| `main` | 本轮不推送、不合并；上线仍走人工审批 PR |

推送通道：本机 `github.com:443` 直连被阻断，全部 push / fetch 走
`git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/"`；
远端查询与 CI 轮询走 `gh`。

## 四、本地静态检查与测试结果（2026-12-11）

- `npm run type-check`（`vue-tsc --build`）：0 错误。
- `npm run lint:ci`：`oxlint` 0 warnings / 0 errors（327 个文件），`eslint . --cache` 退出码 0。
- 前端全量单测 `npm test`（`vitest run`）：**75 个文件 / 1156 例全部通过**（20.30s）。
- 后端全量测试（环境变量与 CI `backend-check` 对齐：`NODE_ENV=test`、`DB_PATH=:memory:`、
  `JWT_SECRET=ci-test-secret`、`AUTH_SECRET=''`）：
  `npx jest --runInBand --testTimeout=60000` → **32 suites / 559 例全部通过**（84.85s）。

### 4.1 红线静态扫描结果

| 检查项 | 结果 |
|-------|------|
| 生产构建 `console.log` | `src/**` 命中 `src/utils/debug.ts` 第 24/33/42/51 行（`debugLog/debugError/debugWarn/debugInfo` 内部实现，受 `import.meta.env.DEV` 守卫）；另 `src/utils/__tests__/chunkRecovery.test.ts:409` 为测试注释 |
| 组件直接 `fetch('/data/...')` | 无实际违规；`MultiRoleReading.vue:50` 是「禁止直接 fetch」的注释说明 |
| 组件内 `router.push` | `NewMenu.vue:160`（非顺序菜单入口，规则允许的例外）、`StudentDisplay.vue:150`（跳登录页的鉴权流程例外） |
| 组件内 `localStorage` | `src/components/**` 无调用点 |
| 控制器导出 | `adminController` 第 727 行、`teacherController` 第 490 行、`studentController` 第 203 行的 `module.exports` 均含新增方法 |

## 五、远端与生产只读观测（22:00–22:10）

- `origin/feature-1` = `d13c321`，`origin/main` = `104b0a9`；两分支 merge-base 为 `5422aa0`，
  `feature-1` 领先 38 个提交、落后 2 个。
- `origin/feature-1` 最近运行：`E2E Test (Playwright)` `48564515087` success（2026-12-10 22:10 +0800，
  `d13c321` 推送后自动跑）；`npm_and_yarn in /figma-plugin - Update #1777130357` `48581865162` success。
- `origin/main` 最近运行：`CI Checks` `44898847596` success、`Deploy Frontend to Aliyun OSS` `44898315065` success、
  `E2E Test (Playwright)` `44898315074` **failure**（2026-11-21 的存量红，详见 5.1）。
- `GET https://api.classicalab.cn/api/home/dashboard` → HTTP 503（状态未变）。
- `https://test.classicalab.cn/` → HTTP 200。
- 生产首页 `https://www.classicalab.cn/` 的 `<meta name="build-id" content="c5b93a3">` 未变。
- 依赖 PR：开放 18 条，全部指向 `feature-1`；全绿 10 条（`#299/#298/#292/#291/#289/#288/#287/#285/#282/#279`），
  有红 8 条（`#296/#286/#284/#280/#278/#277/#276` 为 `quality-check` 失败，`#281` 为 `backend-check` 失败）。
  当前没有 `feature-1 → main` 的发布 PR，也没有非 dependabot 的待合并 PR。

### 5.1 存量红：`main` 的生产 E2E 自 2026-11-21 起为 failure

- `gh run list --branch main` 最近三条仍为：`CI Checks` `44898315101` / `44898847596` success、
  `Deploy Frontend to Aliyun OSS` `44898315065` success、`E2E Test (Playwright)` `44898315074` **failure**。
- 失败由 PR #294 合并后的部署触发（`c5b93a3`），此后 PR #295（`104b0a9`）只改文档、未触发部署，
  生产 E2E 未复跑，因此这是「存量红」而非本轮引入。复跑入口：
  Actions → `E2E Test (Playwright)` → Run workflow（branch 选 `main`）。

### 5.2 新观察：裸域 `classicalab.cn` 的 TLS 证书主机名不匹配

- 本机 `curl.exe --http1.1 https://classicalab.cn/` 返回
  `curl: (35) schannel: SNI or certificate check failed: SEC_E_WRONG_PRINCIPAL`；
  改请求 `https://www.classicalab.cn/` 正常返回 200 并读到 `build-id`。
- 结论：证书只覆盖 `www.classicalab.cn`，裸域未纳入 SAN（或 Nginx 未做跳转终止 TLS）。
  这是 CDN/证书侧配置问题，与本批文档变更无关；本轮只记录，不改 DNS、不碰证书。

## 六、未完成与阻塞项（状态未变）

- **`dependabot-triage`**：patch/minor 全绿候选是否合入、是否把三个 npm 生态收紧为
  `ignore: update-types: ["version-update:semver-major"]`，仍等人工确认；
  本轮未合并任何 PR、未改 `dependabot.yml`。
- **`prod-missing-nav-fallback-fix`**：`dcf8738` 与 `8f5c9d1` 的
  `git merge-base --is-ancestor ... origin/main` 均返回 1，只在 `feature-1`。
  创建发布 PR 会一次性带上 38 个提交，属发布决策；本轮不创建、不合并。
- **`prod-missing-optional-keys`**：需人工往生产 `backend/.env` 追加
  `DASHBOARD_PASSWORD` / `DEEPSEEK_API_KEY` 后 `pm2 restart wenyan-backend --update-env`，
  或建同名 GitHub Secret；本轮无 SSH、不碰云端配置（看板接口实测仍 503）。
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
git merge-base --is-ancestor dcf8738 origin/main; $LASTEXITCODE
git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/" fetch origin feature-1 main
gh run list --branch feature-1 --limit 8 --json status,conclusion,name,databaseId
gh pr list --state open --json number,headRefName,statusCheckRollup
curl.exe -sS -m 30 -o NUL -w "%{http_code}" https://api.classicalab.cn/api/home/dashboard
curl.exe -sS --http1.1 -m 30 https://www.classicalab.cn/ | Select-String 'build-id'
```

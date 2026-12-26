# 变更记录 changelog-20261226

> 记录时间：2026-12-26 22:00 起
> 实施人：Trae 夜间开发代理
> 集成分支：feature-1（远端 https://github.com/Luo399/wenyan-platform.git）
> 说明：`tasks/nightly-tasks.md` 中五项主任务及其 11 个子功能全部为 `[x]`；剩余 4 条未完成条目
> 全部依赖人工决策或服务器权限。本轮为「只读复核 + 本地全量验证 + 台账更新」批次，未改动业务代码。
> 未启动本地前端/后端服务、未执行部署、未 SSH 云服务器、未读取或修改真实 `.env`、
> 未创建 `feature-1 → main` 的 PR。

## 一、结论摘要

1. 五项夜间任务的关键提交 `e6e1cc6 / d68986c / dd3ace8 / 686aef0 / 27dc6c7` 在本次复核中
   `git merge-base --is-ancestor <提交> feature-1` 与 `origin/main` **均返回 0**，即五项任务
   已全部进入集成分支并已上生产，无需再补救。
2. 追加提交 `dcf8738`（R101 兜底方向修正）与 `8f5c9d1`（R105 适配层与页面测试）仍**只在 `feature-1`**，
   对 `origin/main` 返回 1，生产侧缺陷（「继续」按钮兜底方向反了）仍未修复，属发布决策。
3. 本地全量验证通过：类型检查 0 错误、lint 0 警告 0 错误、前端 75 文件 / 1156 例、后端 32 套件 / 559 例、
   生产构建成功且产物内 `console.log(` 命中 0 处。
4. 四条未完成台账项状态与 2026-12-25 一致，仍全部阻塞在人工或服务器权限上（详见第五节）。

## 二、五项夜间任务复核（2026-12-26）

复核口径：`git merge-base --is-ancestor <提交> <分支>` 以退出码判定落地范围；
`gh run list --branch <分支>` 重取各开发分支最新结论；本地实测类型检查、lint、前后端全量测试（见第三节），
不依赖台账文字。

当前 `feature-1` = `71575aa`（2026-12-25 22:28 +0800，补记 20261225 推送与 Actions 结果），
`origin/main` = `104b0a9`（2026-11-21 19:23 +0800，PR #295 合并提交），两分支 merge-base 为 `5422aa0`，
`feature-1` 领先 46 个提交、落后 2 个（`git rev-list --left-right --count origin/main...origin/feature-1` → `2  46`）。
2026-12-26 当天远端无新提交，`docs/maintenance/changelog/` 最新仍是 `changelog-20261225.md`。

| 编号 | 任务 | 开发分支 | 关键提交 | 分支最新 CI（本次实查） | 已并入 feature-1 | 已在 main |
|-----|------|---------|---------|------------|----------------|----------|
| R101 | 「继续」按钮跨浏览器延迟优化（<0.5s） | `trae/agent-101-nav-latency` | `e6e1cc6` | success（`36794305111`） | 是 | 是 |
| R102 | 测试账密 `99999999` 学生登录失败修复 | `trae/agent-102-student-login-fix` | `d68986c` | success（`36802079473`） | 是 | 是 |
| R103 | 管理员教师/学生账密增删查改 | `trae/agent-103-admin-accounts` | `dd3ace8` | success（`36803145403`） | 是 | 是 |
| R104 | 教师删除本班学生账号（复用班级权限校验） | `trae/agent-104-teacher-student-crud` | `686aef0` | success（`36803332473`） | 是 | 是 |
| R105 | 教师查看学生完成情况（框架 + 页面） | `trae/agent-105-teacher-completion` | `27dc6c7` | success（`36803519753`） | 是 | 是 |

`feature-1` 头部 `71575aa` 为纯文档提交：`ci-checks.yml` 的 `paths` 不含 `docs/**`、`tasks/**`，
因此该提交没有 `CI Checks` 记录，属预期；`E2E Test (Playwright)` 的 `push: branches: [feature-1]`
fallback 无 `paths` 过滤，仍会对测试环境跑一次。

### 2.1 R101：延迟优化与兜底方向（复核结论）

- `src/composables/useNavigation.ts` 第 38 行统一从 `@/utils/debug` 引入
  `debugError / debugLog / debugWarn`；该文件 `console.*` 调用数为 **0**。
- 耗时埋点沿用 `performance.now()`（第 60 行，`Date.now` 兜底），超阈值告警在第 118 行，
  跳转挂死兜底告警在第 258 行。
- 兜底判断：`isAlreadyAt(path)` 共 5 处（定义第 205 行，判定第 230 / 257 / 346 / 367 行），
  其中第 257 行为 `if (!isAlreadyAt(path))`（`dcf8738` 修正后的方向），第 254 行留有方向反了的注释说明。
- 结论：延迟优化主提交已上生产；兜底方向修复只在 `feature-1`。

### 2.2 R102：登录链路四处根因（复核结论）

- `src/utils/api.ts` 第 244–245 行对 `INVALID_CREDENTIALS` 原样透传、不触发登出；
  第 253–254 行区分 `AUTH_REQUIRED`（提示「需要登录」）与其它 401（提示「登录已过期，请重新登录」）。
- `backend/src/controllers/studentController.js` 第 80 行 `getStudentPublicName`，
  第 203 行 `module.exports` 起已登记（第 206 行）。
- `backend/src/config/database.js` 第 622 行 `seedTestStudent()`，第 625 行以
  `process.env.NODE_ENV === 'production'` 直接跳过，注释与判断一致；第 306 行在建表后调用。

### 2.3 R103：管理员账密 CRUD（复核结论）

- 后端方法齐备：`adminController.js` 第 450 行 `getTeacher`、第 481 行 `updateTeacher`、
  第 565 行 `deleteTeacher`、第 587 行 `getStudent`、第 659 行 `updateStudent`、第 704 行 `deleteStudent`，
  第 727 行 `module.exports` 起登记全部方法。
- 路由齐备：`backend/src/routes/index.js` 第 133–135 行教师 GET/PUT/DELETE，第 143–146 行学生 GET/PUT/DELETE，
  均挂 `adminAuth`。
- 前端：`src/views/AdminConsoleView.vue` 第 226–238 行从 `@/services/adminService` 引入
  `updateTeacher / deleteStudent` 等写操作，第 334 行「编辑态走 update」、第 456 行删除分支分别调用；
  组件内无裸 `fetch(`。

### 2.4 R104：教师删除学生与班级范围（复核结论）

- `teacherController.js` 第 357 行 `deleteStudent`，第 372 行复用 `teacherCanManageClass` 做班级校验，
  第 490 行 `module.exports` 已登记（第 497 行）。
- 路由：`backend/src/routes/index.js` 第 113 行 `DELETE /api/teacher/students/:studentId`，挂 `teacherAuth`；
  第 37 行的路由说明表同步列出该接口。
- 越权用例由 `backend/tests/teacher-students.test.js` 覆盖，本轮后端全量测试通过。

### 2.5 R105：完成情况框架与页面（复核结论）

- 后端：`GET /api/teacher/completion/students` 对应 `teacherController.js` 第 395 行
  `getStudentsCompletion`（`module.exports` 第 498 行登记）；另有集成测试 `backend/tests/teacher-completion.test.js`。
- 前端三层齐备：`src/views/TeacherCompletionView.vue`、`src/services/teacherCompletionService.ts`、
  `src/adapters/completionAdapter.ts`；路由 `/teacher-completion` 在 `src/router/index.ts` 第 131–132 行注册。
- 单测：`tests/views/TeacherCompletionView.spec.ts`、`tests/adapters/completionAdapter.spec.ts` 在位。

## 三、本地静态检查与测试结果（2026-12-26）

- `npm run type-check`（`vue-tsc --build`）：退出码 0，无错误输出。
- `npm run lint:ci`：`oxlint` 0 warnings / 0 errors（327 个文件，101 条规则），`eslint . --cache` 退出码 0。
- 前端全量单测 `npx vitest run`：**75 个文件 / 1156 例全部通过**（24.45s）。
- 生产构建 `npm run build`：成功（3.05s），产物 `dist/assets/*.js` 内 `console.log(` 命中 0 处。
- 后端全量测试（环境变量与 CI `backend-check` 对齐：`NODE_ENV=test`、`DB_PATH=:memory:`、
  `JWT_SECRET=ci-test-secret`、`AUTH_SECRET=''`）：
  `npx jest --testPathPattern=tests/ --runInBand --testTimeout=60000` → **32 suites / 559 例全部通过**（110.16s）。
- 本机工具链：Node `v24.15.0`、npm `11.12.1`；根与 `backend` 的 `node_modules` 均已在位。
  （沿用 12-25 的结论：直接用默认 5s 钩时超时跑后端全量会出现两处假红，属本机 bcrypt + SQLite 初始化慢，
  与本轮代码无关；本轮仍用 `--runInBand --testTimeout=60000` 串行跑，未修改任何测试超时配置。）

### 3.1 红线静态扫描结果

| 检查项 | 结果 |
|-------|------|
| 生产构建 `console.log` | `src/**` 仅命中 `src/utils/debug.ts:24`（`debugLog` 内部实现，受 `import.meta.env.DEV` 守卫）；构建产物 0 处 |
| `useNavigation` 调试输出 | `src/composables/useNavigation.ts` 内 `console.*` 计数 0，全部走 `@/utils/debug` |
| 控制器导出 | `adminController.js:727`、`teacherController.js:490`、`studentController.js:203` 的 `module.exports` 均含新增方法 |
| 组件内账密调用 | `AdminConsoleView.vue` 全部经 `src/services/adminService.ts`，未见裸 `fetch` |
| 组件内数据获取 | 本轮未新增组件；`TeacherCompletionView.vue` 走 `teacherCompletionService` + `completionAdapter` |

## 四、远端与生产只读观测

- `feature-1` = `71575aa`，`origin/main` = `104b0a9`；merge-base `5422aa0`，`feature-1` 领先 46、落后 2。
- `GET https://api.classicalab.cn/api/home/dashboard` → HTTP **503**（看板密码键仍未配置）。
- `https://test.classicalab.cn/` → HTTP **200**。
- 生产首页 `https://www.classicalab.cn/` 的 `<meta name="build-id" content="c5b93a3">` 未变。
- 依赖 PR：开放 **19** 条，全部指向 `feature-1`，与 12-25 相比无新增、无关闭。
  - 全绿 11 条（每条 7/7）：`#300 #299 #298 #292 #291 #289 #288 #287 #285 #282 #279`。
  - 有红 8 条（各 1 项失败）：`#296 #286 #284 #280 #278 #277 #276` 为 `quality-check` 失败、
    `#281` 为 `backend-check` 失败。
  - 除 dependabot 外没有其它待合并 PR；当前没有 `feature-1 → main` 的发布 PR。
- `gh` 查询本轮多次 `Post https://api.github.com/graphql: net/http: TLS handshake timeout`，
  采用间隔 25s 重试后取到结果（`gh run list` 走 REST，较稳定）。

## 五、未完成与阻塞项（状态未变）

- **`dependabot-triage`**：patch/minor 全绿候选是否合入、是否给三个 npm 生态加
  `ignore: update-types: ["version-update:semver-major"]`，仍等人工确认；本轮未合并任何 PR、未改 `dependabot.yml`。
- **`prod-missing-nav-fallback-fix`**：`dcf8738` 与 `8f5c9d1` 对 `origin/main` 仍返回 1（只在 `feature-1`）。
  创建发布 PR 会一次性带上 46 个提交，属发布决策；本轮不创建、不合并。
- **`prod-missing-optional-keys`**：需人工往生产 `backend/.env` 追加 `DASHBOARD_PASSWORD` / `DEEPSEEK_API_KEY`
  后 `pm2 restart wenyan-backend --update-env`，或建同名 GitHub Secret；本轮无 SSH、不碰云端配置（实测仍 503）。
- **`prod-pm2-node-version-unverified`**：需人工登录服务器执行 `pm2 describe wenyan-backend` / `pm2 env <id>`，
  或授权在部署 workflow 增加只读版本探测；本轮未做任何探测。
- **`environment: production` 的 Required reviewers 未配置**：属 GitHub 设置侧，本轮未改动。

## 六、本批变更明细

### R126 夜间复核与台账更新

| 字段 | 内容 |
|-----|------|
| 变更编号 | R126 |
| 变更类型 | docs |
| 变更描述 | ①重取五个开发分支最新 `CI Checks` 结论，均 success；②`merge-base --is-ancestor` 核对五个关键提交已同时进入 `feature-1` 与 `main`；③本地跑通类型检查、lint、生产构建、前端 1156 例与后端 559 例；④按红线做静态扫描（`console.log`、控制器导出、组件内账密调用）；⑤`dependabot-triage` 实时重取 19 条开放 PR 状态（与 12-25 一致）；⑥`prod-missing-nav-fallback-fix` 复核 `dcf8738` / `8f5c9d1` 仍未进入 `main`；⑦`prod-missing-optional-keys` 只读实测看板接口仍 503；⑧`prod-pm2-node-version-unverified` 仍无 SSH 权限、未探测；⑨新增本变更记录并追加台账复核行 |
| 变更时间 | 2026-12-26 |
| 影响范围 | `tasks/nightly-tasks.md`、`docs/maintenance/changelog/changelog-20261226.md`（新增） |
| 测试状态 | 不涉及业务代码；本地静态检查与全量测试结果见第三节 |
| 上线状态 | 纯文档；`docs/**`、`tasks/**` 不在 `ci-checks.yml` 与两个部署 workflow 的 `paths` 过滤内，推送 `feature-1` 不触发 `CI Checks` 与部署；`E2E Test (Playwright)` 的 push fallback 会对测试环境跑一次 |

## 七、分支与合并路径

| 分支 | 说明 |
|-----|------|
| `trae/agent-126-nightly-recheck` | 基于 `feature-1`@`71575aa`，仅含台账与本变更记录 |
| `feature-1`（同步） | 以 `--no-ff` 合并该分支，合并提交信息：`merge: 合并 trae/agent-126-nightly-recheck 到 feature-1` |
| `main` | 本轮不推送、不合并；上线仍走人工审批 PR |

推送通道：本机 `github.com:443` 直连被阻断，全部 push / fetch 走
`git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/"`；
远端查询与 CI 轮询走 `gh`。

### 7.1 推送与 Actions 结果（2026-12-26 22:30–22:50）

| 分支 | 提交 | 推送结果 | 触发 workflow | 结论 |
|-----|------|---------|--------------|------|
| `trae/agent-126-nightly-recheck` | `9730d33` | 首次 `Connection reset by 20.205.243.160 port 443` 失败，间隔 15s 重试后新建远端分支成功 | 无 | `gh run list --branch trae/agent-126-nightly-recheck` 返回空数组（0 条）：`ci-checks.yml` 的 push `paths` 为 `src/** / tests/** / backend/** / figma-plugin/** / playwright/** / package.json / eslint.config.ts / .oxlintrc.json / vitest.config.ts / vite.config.ts`，不含 `docs/**`、`tasks/**`，本轮只改这两处 |
| `feature-1` | 合并提交 `8b0b016` | `71575aa..8b0b016`（首次推送同样被 reset，间隔 20s 重试成功） | `E2E Test (Playwright)` `51960061878` | completed / **success** |

- `feature-1` 本轮未触发 `CI Checks` 与两个部署 workflow：`deploy-frontend-test.yml`、`deploy-backend-test.yml`
  同样带 `paths` 过滤，均不含 `docs/**`、`tasks/**`；因此本次推送不会改动测试环境产物。
- `E2E Test (Playwright)` 的 `push: branches: [feature-1]` fallback 无 `paths` 过滤，
  按预期对测试环境跑了一次并 success；推送后轮询到 `PENDING=0` 才结束本轮。
- `git fetch origin feature-1 main` 本轮连续 4 次被 `Connection reset`，改用推送前本地已知的
  `origin/feature-1`=`71575aa` 作为基线合并；推送返回 `71575aa..8b0b016` 说明远端在此期间无新提交。

## 八、复现命令

```powershell
# 前端静态检查、构建与全量单测
npm run type-check
npm run lint:ci
npm run build
npx vitest run

# 后端全量测试（对齐 CI backend-check 的环境变量）
cd backend
$env:NODE_ENV='test'; $env:DB_PATH=':memory:'; $env:JWT_SECRET='ci-test-secret'; $env:AUTH_SECRET=''
npx jest --testPathPattern=tests/ --runInBand --testTimeout=60000

# 提交落地范围与远端只读观测
git merge-base --is-ancestor dcf8738 origin/main; $LASTEXITCODE
git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/" fetch origin feature-1 main
gh run list --branch feature-1 --limit 8 --json status,conclusion,name,databaseId
gh pr list --state open --json number,headRefName,statusCheckRollup
curl.exe -sS -m 30 -o NUL -w "%{http_code}" https://api.classicalab.cn/api/home/dashboard
curl.exe -sS -m 30 https://www.classicalab.cn/ | Select-String 'build-id'
```

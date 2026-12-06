# 变更记录 changelog-20261206

> 记录时间：2026-12-06 22:05–22:45
> 实施人：Trae 夜间开发代理
> 集成分支：feature-1（远端 https://github.com/Luo399/wenyan-platform.git）
> 说明：本批次为夜间只读复核与台账更新批次。`tasks/nightly-tasks.md` 中五项主任务及其子功能均已 `[x]`，
> 剩余 4 条未完成条目全部依赖人工决策或服务器权限，本轮不做业务代码改动。
> 未启动本地前端/后端开发服务、未部署、未 SSH 云服务器、未读取或修改真实 `.env`、未创建 `feature-1 → main` 的 PR。

## 一、五项夜间任务复核（2026-12-06）

复核口径：`git fetch` 走 SSH-over-443；`git merge-base --is-ancestor <提交> origin/feature-1|origin/main`
逐条判定是否落地；`gh run list --branch <分支> --workflow "CI Checks" --limit 1` 取各分支最新 `CI Checks` 结论。

| 编号 | 任务 | 开发分支 | 关键提交 | 分支最新 CI | 已并入 feature-1 | 已在 main |
|-----|------|---------|---------|------------|----------------|----------|
| R101 | 「继续」按钮跨浏览器延迟优化（<0.5s） | `trae/agent-101-nav-latency` + `trae/agent-107-nav-fallback-fix` | `e6e1cc6` + `dcf8738` | success（`36794305111` / `44913063424`） | 是 | `e6e1cc6` 是；`dcf8738` 否 |
| R102 | 测试账密 `99999999` 学生登录失败修复 | `trae/agent-102-student-login-fix` | `d68986c` | success（`36802079473`） | 是 | 是 |
| R103 | 管理员教师/学生账密增删查改 | `trae/agent-103-admin-accounts` | `dd3ace8` | success（`36803145403`） | 是 | 是 |
| R104 | 教师删除本班学生账号（复用班级权限校验） | `trae/agent-104-teacher-student-crud` | `686aef0` | success（`36803332473`） | 是 | 是 |
| R105 | 教师查看学生完成情况（框架 + 页面） | `trae/agent-105-teacher-completion` + `trae/agent-108-progress-view-base` | `27dc6c7` + `8f5c9d1` | success（`36803519753` / `44913928879`） | 是 | `27dc6c7` 是；`8f5c9d1` 否 |

结论：五项任务的验收主体均已在生产分支 `main`；两个后续提交 `dcf8738`（导航兜底方向修复）与
`8f5c9d1`（完成情况适配层与页面测试）仍只在 `feature-1`，不改变任务 1/5 的主体验收结论，
但导航兜底修复未上线这一事实继续保留为未完成条目。

## 二、本批变更明细

### R117 遗留四项复核与台账更新

| 字段 | 内容 |
|-----|------|
| 变更编号 | R117 |
| 变更类型 | docs |
| 变更描述 | ①`dependabot-triage` 实时重取 18 条开放 PR 的检查状态，与 12-05 完全一致；②`prod-missing-nav-fallback-fix` 复核 `dcf8738` 仍未进入 `main`，并确认 `main` 最新提交 `104b0a9` 未触发部署、线上 `build-id` 仍为 `c5b93a3`；③`prod-missing-optional-keys` 只读实测看板接口仍 503；④`prod-pm2-node-version-unverified` 记录仍无 SSH 权限，未探测；⑤新增本变更记录 |
| 变更时间 | 2026-12-06 |
| 影响范围 | `tasks/nightly-tasks.md`、`docs/maintenance/changelog/changelog-20261206.md`（新增） |
| 测试状态 | 不涉及业务代码；本地静态检查与全量测试结果见第四节 |
| 上线状态 | 纯文档；`docs/**`、`tasks/**` 不在 `ci-checks.yml` 与两个部署 workflow 的 `paths` 过滤内，推送 `feature-1` 不会触发 `CI Checks` 或部署；`E2E Test` 的 push fallback 无 `paths` 过滤，会对测试环境跑一次 |

## 三、分支与合并路径

| 分支 | 说明 |
|-----|------|
| `trae/agent-117-nightly-recheck` | 基于 `origin/feature-1`@`7d4ce25`，在独立 worktree `wt-nightly-117` 中提交，仅含台账与本变更记录 |
| `feature-1`（同步） | 以 `--no-ff` 合并该分支，合并提交信息：`merge: 合并 trae/agent-117-nightly-recheck 到 feature-1` |
| `main` | 本轮不推送、不合并；上线仍走人工审批 PR |

推送后 Actions 结果：

| 推送目标 | 结果 |
|---------|------|
| `trae/agent-117-nightly-recheck`@`9f72668` | 未触发任何 workflow（改动仅 `docs/**`、`tasks/**`，不匹配 `ci-checks.yml` 的 `paths`；E2E 的 push fallback 只监听 `feature-1`） |
| `feature-1`@`a6034fe` | `E2E Test (Playwright)` run `47659599938`：success（job `e2e-test` completed/success）；`CI Checks` 与 `Deploy * Test` 均未触发（`paths` 过滤），测试前端仍为既有构建 |

推送通道：本机 `github.com:443` 直连被阻断，全部 push / fetch 走
`git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/"`；
远端查询与 CI 轮询走 `gh`。

## 四、本地静态检查与测试结果

- `npm run type-check`（`vue-tsc --build`）：0 错误。
- `npm run lint:ci`：`oxlint .` 0 warnings / 0 errors（327 个文件），`eslint . --cache` 退出码 0。
- 前端全量单测 `npm test`（`vitest run`）：75 个文件 / 1156 例全部通过。
- 后端测试（环境变量与 CI `backend-check` 对齐：`NODE_ENV=test`、`DB_PATH=:memory:`、
  `JWT_SECRET=ci-test-secret`、`AUTH_SECRET=''`）：
  - 首次全量运行发现本机 `backend/node_modules` 版本落后于 `package.json`：
    本地 `zod@3.25.76` / `bcryptjs@2.4.3`，而依赖声明为 `zod@^4.6.7` / `bcryptjs@^3.0.3`，
    导致 `zod-v4-contract`（4 例）与 `bcrypt-v3-compat`（2 例）共 2 suites / 6 例失败。
  - 在 `backend` 目录执行 `npm install` 对齐到 `zod@4.6.7` / `bcryptjs@3.0.3`（`package-lock.json` 未改动），
    依赖契约测试恢复通过；复跑全量 **32 suites / 559 例全部通过**（82.83s）。
  - 另一处本机差异：默认 Jest hook 超时 5s。`teacher-completion.test.js` 的 `beforeAll` 需要
    `initAllTables` + 多次管理员/教师/学生登录与口令哈希，在本机慢于 5s，单独复跑报
    `Exceeded timeout of 5000 ms for a hook`；以 `--testTimeout=60000` 复跑 6/6 通过。
    CI 的 `backend-check` 在 Ubuntu runner 上为 success，该差异属本机性能与测试超时设置，
    不是业务代码缺陷。
- 本机 Node 为 v24.15.0，满足 `package.json` 的 `engines`（`^24.15.0`）；仓库 `.nvmrc` 为 22，
  CI 与构建镜像按 `.nvmrc` 执行。

## 五、远端与生产只读观测（22:05–22:20）

- `origin/feature-1` = `7d4ce25`，`origin/main` = `104b0a9`；`origin/feature-1` 领先 `origin/main` 22 个提交，
  `origin/main` 独有的是 PR #294 / #295 两个合并提交（`c5b93a3` / `104b0a9`）。
- `origin/main` 最新提交 `104b0a9` 只触发 `CI Checks`（run `44898847596` success），
  未触发 `Deploy Frontend to Aliyun OSS` / `Deploy Backend to Aliyun Server`；
  生产首页 `<meta name="build-id" content="c5b93a3">` 与 PR #294 对应，二者一致。
- `main`@`c5b93a3` 的 `E2E Test (Playwright)`（run `44898315074`）为 failure：
  4 例失败均为 `page.goto` 的 `net::ERR_ABORTED` / 30s 超时（404 F1/F2、auth A1/A2），另 6 例通过。
  该运行发生在 2026-11-21 生产部署窗口内，之后 `main` 只有文档合并、没有代码变更；
  本轮按部署窗口网络抖动记录，未改代码，后续发布时复跑观察。
- `GET https://api.classicalab.cn/api/home/dashboard` → HTTP 503，
  body `{"success":false,"error":"DASHBOARD_AUTH_NOT_CONFIGURED","message":"看板访问密码未配置，请联系管理员"}`。
- `https://test.classicalab.cn/` → HTTP 200。
- 依赖 PR（`gh pr list --json statusCheckRollup`）：开放 18 条，全部指向 `feature-1`。
  全绿 10 条：`#299 / #298 / #291 / #288 / #282 / #279`（patch/minor）与
  `#292 / #289 / #287 / #285`（major，7/7 全绿）；有红 8 条：
  `#296 / #286 / #284 / #281 / #280 / #278 / #277 / #276`。当前没有开放的 `feature-1 → main` 发布 PR。

## 六、未完成与阻塞项（状态未变）

- **`dependabot-triage`**：patch/minor 全绿候选是否合入、是否把三个 npm 生态收紧为
  `ignore: update-types: ["version-update:semver-major"]`，仍等人工确认；本轮未合并任何 PR、未改 `dependabot.yml`。
- **`prod-missing-nav-fallback-fix`**：`dcf8738` 只在 `feature-1`。`feature-1` 领先 `main` 22 个提交，
  创建发布 PR 会一次性带上整批改动，属发布决策；本轮不创建、不合并 `feature-1 → main` 的 PR。
- **`prod-missing-optional-keys`**：需人工往生产 `backend/.env` 追加 `DASHBOARD_PASSWORD` / `DEEPSEEK_API_KEY`
  后 `pm2 restart wenyan-backend --update-env`，或建同名 GitHub Secret；本轮无 SSH、不碰云端配置。
- **`prod-pm2-node-version-unverified`**：需人工登录服务器执行 `pm2 describe wenyan-backend` /
  `pm2 env <id>`，或授权在部署 workflow 增加只读版本探测；本轮环境隔离下未做任何探测。
- **`environment: production` 的 Required reviewers 未配置**：属 GitHub 设置侧，本轮未改动。

## 七、复现命令

```powershell
# 前端静态检查与单测
npm run type-check
npm run lint:ci
npm test

# 后端测试（对齐 CI backend-check 的环境变量）
cd backend
$env:NODE_ENV='test'; $env:DB_PATH=':memory:'; $env:JWT_SECRET='ci-test-secret'; $env:AUTH_SECRET=''
npx jest --runInBand --testTimeout=60000

# 远端与生产只读观测
git -c url."ssh://git@ssh.github.com:443/".insteadOf="https://github.com/" fetch origin feature-1 main
gh run list --branch feature-1 --limit 8 --json status,conclusion,name,databaseId,headSha
curl.exe -sS -m 30 -o - -w "`nHTTP:%{http_code}`n" https://api.classicalab.cn/api/home/dashboard
```

# 上线手册（后端仓库 web/）

> 记录「奶蛙颜色大挑战」的三套环境、上线步骤和当前上线状态。改环境或改发布流程时请同步更新这里。
> 本文件放在后端仓库 `web/` 里：发布动作都在这个仓库执行，手册跟着代码走，clone 后端就带得上。
> **本文件和 `web/AGENTS.md` 都要提交进 Git**，否则换机器或清理工作区时会跟着丢。
> 最后更新：2026-12-13

## 一、三套环境

| 环境 | 小程序 envVersion | API 域名 | Cloudflare Worker | D1 库 |
| --- | --- | --- | --- | --- |
| 本地 | develop | http://127.0.0.1:8788 | `wrangler dev`（web/ 目录） | `web/.wrangler/state`（本地文件） |
| 测试 | trial | https://milkyfrog-dev.toolsbox.vip | the-great-toad-color-challenge-web-staging | milk-frog-staging |
| 线上 | release | https://milkyfrog.toolsbox.vip | the-great-toad-color-challenge-web | milk-frog |

域名映射写在 `constants/wechat-login.js` 的 `API_BASE_URL_BY_ENV_VERSION`，改完**必须重新上传体验版 / 重新发版**才生效。

## 二、哪些动作会动线上

| 动作 | 线上 Worker | 线上 D1 | 正式版小程序 |
| --- | --- | --- | --- |
| `git commit` / `git push` | 不变 | 不变 | 不变 |
| `npx wrangler deploy`（不带 `--env`） | **立即整体替换** | 不变 | 下次请求即新代码 |
| `npx wrangler d1 execute milk-frog --remote ...` | 不变 | **会被改** | 间接生效 |
| `npx wrangler deploy --env staging` | 不变 | 不变 | 不变 |
| 小程序「上传体验版」 | 不变 | 不变 | 不变 |
| 小程序「发布」 | 不变 | 不变 | **会更新版本** |

`push` 不影响线上，但这条有前情：线上 Worker **曾经挂着 Cloudflare Git 自动构建**（Workers Builds，GitHub 仓库 `mqiu03099-dotcom/the-great-toad-color-challenge-web` 的 `main` 分支）——从 2026-10-12 起每次 push 都会自动构建并发布到线上，而且**不会**跑数据库迁移；2026-10-13 起线上那几次「没人手动执行过的部署」和本次「线上新代码 + 旧库结构」都是它干的。

- 该 Git 连接已于 **2026-10-14 14:31** 在后台「设置 → 构建 → 断开连接」断掉，之后线上只能在本机 `npx wrangler deploy` 手发。
- 测试环境 Worker（`...-web-staging`）从来没接过 Git 自动构建，一直只有本机 `npx wrangler deploy --env staging`。
- 自动构建发出来的部署，元数据仍写 `source: wrangler`、`last_deployed_from: wrangler`，**光看 `wrangler deployments list` 分辨不出来**。要区分只有两条路：
  - GitHub 上该 commit 的 check-runs 里有没有 `Workers Builds: the-great-toad-color-challenge-web`：`curl.exe -s https://api.github.com/repos/mqiu03099-dotcom/the-great-toad-color-challenge-web/commits/<sha>/check-runs`
  - 后台「Workers & Pages → 该 Worker → 设置 → 构建」：正常是「Git 存储库 → 连接」；如果那里又列出了仓库名，说明自动构建被重新接上了（**push 会直接改线上**，先断开再 push）

## 三、后端上线（顺序不能反）

```powershell
cd D:\giteeContent\the-great-toad-color-challenge\web

# 1. 库结构变更（没有新迁移就跳过；跑之前先看清文件名）
npx wrangler d1 execute milk-frog --remote --file=db/migrations/<迁移文件>.sql

# 2. 再发 Worker
npx wrangler deploy
```

- `wrangler` 不在 PATH 上，统一用 `npx wrangler`
- 先迁移后 deploy；反过来的话新接口会 500，老接口不受影响
- 验证：

```powershell
curl.exe -s https://milkyfrog.toolsbox.vip/api/user
curl.exe -s "https://milkyfrog.toolsbox.vip/api/leaderboard?limit=2"
```

`/api/user` 返回 `{"error":"未登录"}`（401）说明新代码已生效；返回 `{"error":"接口不存在"}`（404）说明线上还是旧代码。

## 四、测试环境（体验版用）

```powershell
cd D:\giteeContent\the-great-toad-color-challenge\web

# 空库初始化用 db/schema.sql；已有库的增量用 db/migrations/ 里的脚本
npx wrangler d1 execute milk-frog-staging --remote --file=db/schema.sql
npx wrangler deploy --env staging
```

- secrets 已设置：`TOKEN_SECRET`、`WECHAT_APP_ID`、`WECHAT_APP_SECRET`；要改就 `npx wrangler secret put <名字> --env staging`
- staging 的 `TOKEN_SECRET` 和线上不同：跨环境的旧 token 会被服务端拒绝，客户端 401 会自动清 token 重登一次，不用手动清缓存
- `milkyfrog-dev.toolsbox.vip` 是 Worker 的 custom domain，DNS 由 Cloudflare 自动维护

## 五、小程序发布

1. 微信开发者工具点「上传」
2. 微信公众平台 → 版本管理 → 提交审核
3. 审核通过后点「发布」；在这一步之前，正式版用户拿到的还是旧版本

体验版和正式版跑的是同一个包，区别只在 `envVersion`（trial / release）。

## 六、微信后台配置

- 开发管理 → 开发设置 → 服务器域名 → request 合法域名：已加 `https://milkyfrog.toolsbox.vip`、`https://milkyfrog-dev.toolsbox.vip`
- 这个配置**每个自然月只有 5 次修改机会**

## 七、上线状态（2026-10-14 晚记录）

已完成：

- 测试环境：新 Worker + 空库 `milk-frog-staging`，`https://milkyfrog-dev.toolsbox.vip/api/points` 返回 401，说明新代码在跑
- 线上 Worker 已回滚到 `b6034800`（2026-10-14 14:54，即误发布前的版本），线上回到「旧代码 + 旧库结构」的一致状态：`/api/points` 返回 404

还没上线（明天要一次性补上）：

- 线上库还没跑 `db/migrations/2026-10-13-player-points-eagle-eye.sql`（加 `points`、`eagle_eye` 两列 + 建 `player_events` 表；里面有一次性给老用户补 10 次鹰眼的逻辑，靠 `legacy-eagle-eye-gift` sentinel 保证只发一次）
- 线上库还没跑 `db/migrations/2026-10-14-players-rank-index.sql`（榜单排序索引 `players_rank`，名次查询靠它才能覆盖 `updated_at`）
- 线上库还没跑 `db/migrations/2026-10-14-player-stats-buckets.sql`（`player_stats`、`score_buckets` 两张汇总表 + 3 个触发器 + 回填）
- 待上线的 Worker 里带了读取量优化（`/api/stats` 改读汇总表、名次查询改走分数桶）：**没有先跑 `2026-10-14-player-stats-buckets.sql` 就 deploy，`/api/stats` 和带登录态的 `/api/leaderboard` 会 500**
- 小程序「积分 / 鹰眼 / 个人信息卡片」这一批还没提交审核

上线顺序：**先跑三条迁移 → 再 `npx wrangler deploy` → 再提交审核 → 最后发布**

## 八、回滚

- Worker：要回到**指定的某个历史版本**用 `npx wrangler versions deploy <版本ID>@100% --yes`（2026-10-14 14:54 线上实测）。版本 ID 从 `npx wrangler deployments list --name the-great-toad-color-challenge-web` 里取；`npx wrangler rollback` 只退到上一个部署，误发了好几版时退不到你想去的那一版
- 库结构：目前所有迁移都是「只加不减」（`ALTER TABLE ADD COLUMN` + `CREATE TABLE IF NOT EXISTS`），没有反向脚本；D1 的面板里有按时间点恢复（**未实测**）

## 九、上线前自检（只读）

```powershell
cd D:\giteeContent\the-great-toad-color-challenge\web
node tools/preflight.mjs        # 探测接口 + 核对本地配置
node tools/preflight.mjs --db   # 额外只读核对线上/测试库结构（约 40 秒）
```

输出：本地迁移脚本清单、本地环境配置核对、web/ 未提交改动、线上与测试环境的接口探测结果、待办清单。
它只读——不写库、不部署、不改文件，随时可以跑。脚本在 `tools/preflight.mjs`，和本文件一样列在 `.assetsignore` 里，不会被当成网站静态资源发布。

注意：`wrangler.toml` 里 `assets.directory = "."`，**`web/` 目录下所有文件默认都会发布到线上**，新增任何文件（脚本、手册、笔记）都要先加进 `.assetsignore`，否则任何人都能通过网址读到。

## 十、上线执行清单（照抄执行，做完一步勾一步）

上线那天按这个顺序走，每一步都有可核对的输出；跑完把输出回填到第十一节。

- [ ] 1. 确认工作区：仓库根目录和 `web/` 各跑一次 `git status --short`，确认要上线的改动都已提交
- [ ] 2. 自检：`cd web; node tools/preflight.mjs --db`，先看「待办」一节
- [ ] 3. 线上库迁移（**四条都要，顺序不能反**）：`npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-13-player-points-eagle-eye.sql`，再 `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-14-players-rank-index.sql`，再 `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-14-player-stats-buckets.sql`，最后 `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-29-d1-write-reduction.sql`
- [ ] 3.1 若该库已执行过 `2026-10-29-d1-write-reduction.sql`，补一次 `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-29-fix-bucket-guard.sql`（可重复执行，末尾按 `players` 重算 `score_buckets`）
- [ ] 4. 核对线上库结构：再跑 `node tools/preflight.mjs --db`，线上七个标记（`points` / `eagle_eye` / `player_events` / `players_rank` / `player_stats` / `score_buckets` / `last_round_id`）必须都是 `OK`
- [ ] 5. 发 Worker：`npx wrangler deploy`（**不带 `--env`**；带 `--env staging` 发的是测试环境，别搞反）
- [ ] 6. 验证接口：`curl.exe -s https://milkyfrog.toolsbox.vip/api/user` 应返回 401 `{"error":"未登录"}`；返回 404 说明还是旧代码
- [ ] 7. 线上真机过一遍：积分累计、鹰眼兑换、个人信息卡片、结果页最佳纪录
- [ ] 8. 小程序：上传 → 提交审核 → 审核通过后发布
- [ ] 9. 回填第十一节的记录

顺序不能反：第 3 步没做就做第 5 步，新接口会 500；反过来先 deploy 后迁移，只有新接口不可用，补跑迁移即可恢复，老功能不受影响。

重复执行：`2026-10-14` 的两条都是 `IF NOT EXISTS` + 末尾按 `players` 重算，可以放心重跑；手动删过 `players` 里的行之后，也用 `2026-10-14-player-stats-buckets.sql` 把汇总表修回真实值（目前没有 `DELETE` 触发器，删行不会自动减）。`2026-10-13` 那条不是可重复执行的（列已存在时 `ALTER` 会报错，脚本会不会继续往下跑未实测），跑之前先看第 2 步的 `players.points` 标记，已经是 `OK` 就别再跑。`2026-10-29-d1-write-reduction.sql` 同样只能跑一次（`ALTER TABLE ADD COLUMN`），它删掉冗余索引 `players_best_score`、给 `score_buckets_update` 加同桶跳过，属一次性结构变更，不能当作「重算脚本」用。

## 十一、上线记录（每次上线追加一行，不要删旧行）

时间以本机时钟为准；记不准的写「约」，不要凭印象编精确时间。

| 日期时间 | 环境 | 动作 | 命令 | 结果证据 |
| --- | --- | --- | --- | --- |
| 2026-10-14 11:49 | 测试 | 建库 + 迁移 + 部署 | `npx wrangler d1 execute milk-frog-staging --remote --file=db/schema.sql`，然后 `npx wrangler deploy --env staging` | `GET https://milkyfrog-dev.toolsbox.vip/api/points` → 401 `{"error":"未登录"}`（时间取自 Cloudflare 记录 2026-10-14T03:49:05Z） |
| 2026-10-14 约 12:20 | 线上 | 只读核对，未改动任何东西 | `npx wrangler d1 execute milk-frog --remote --json --command "SELECT ..."` | 库里只有 `players` 表（没有 `player_events`），响应 `rows_written: 0`；`GET /api/points` → 404，当时线上还是旧代码（13:53 之后已变） |
| 2026-10-14 约 13:05 | 测试 | 只读核对 `.assetsignore` 是否真的挡住内部文件 | `curl.exe -s -o NUL -w "%{http_code}" https://milkyfrog-dev.toolsbox.vip/<路径>` | `/` → 200；`/wrangler.toml`、`/tools/preflight.mjs`、`/db/schema.sql` → 全部 404，证明列进 `.assetsignore` 的文件不会被发布；本手册和 `AGENTS.md` 已加进去 |
| 2026-10-14 约 13:45 | 代码 | 提交并推送两个仓库 | 主仓库 `git push origin master`；`web/` 里 `git push origin main` | 主仓库 `97d52e3..ddb4c8c`；web 仓库 `2de6804..bbd086b`；两端远端 SHA 与本地 HEAD 一致 |
| 2026-10-14 13:53 | 测试 | 部署 staging（本轮执行） | `npx wrangler deploy --env staging` | version `ed27e895-2f31-4036-a271-f31efd56a363`；`/` 200、`/api/points` 401、`/DEPLOY.md` 与 `/AGENTS.md` 404 |
| 2026-10-14 13:53 | 线上 | ⚠️ **不是本轮执行的动作**：线上 Worker 出现新部署，来源待确认 | `npx wrangler deployments list --name the-great-toad-color-challenge-web --json` → `"source": "wrangler"` | version `d53971fc-ee52-4c75-bb44-92df472b61ba`（05:53:42Z，比本轮 staging 部署晚 0.8 秒）。线上因此变成新代码；同一时刻线上库仍是旧结构，`SELECT points, eagle_eye FROM players` 报 `no such column: points` |
| 2026-10-14 14:31 | 构建配置 | 断开线上 Worker 的 Git 自动构建（只改构建配置：未触发部署、未动库、未改代码） | 后台 `Workers & Pages → the-great-toad-color-challenge-web → 设置 → 构建 → 断开连接` | 确认弹窗原文「断开连接后，将来的推送不会再触发自动部署」；断开后该区块只剩「Git 存储库 → 连接」。断开前后线上 `script_tag=39dff1a0baa3448aa519d7da2b7f8647`、`modified_on=2026-10-14T05:58:38Z`、最新部署 `f957f461`（05:58:37Z）均未变；`/api/stats` 200、`/api/leaderboard?limit=1` 200、`/api/points` 401 |
| 2026-10-14 14:37 | 验证 | 推一个纯文档 commit，实测 push 是否还会触发自动构建（本轮执行） | 主仓库 `git push origin master`（`ddb4c8c..884ce86`，Gitee 侧本来就没有自动构建）；`web/` 里 `git push origin main`（`78c6517..438bdcb`） | `438bdcb` 的 check-runs 只剩 GitHub Pages 的 `build` / `report-build-status` / `deploy`，**没有** `Workers Builds`（对比：断开前的 `78c6517` / `bbd086b` / `2de6804` 都有）；线上 Worker `script_tag=39dff1a0baa3448aa519d7da2b7f8647`、`modified_on=2026-10-14T05:58:38Z`、最新部署 `f957f461`（05:58:37Z）全部没变；测试环境最新部署仍是 `4b8186e4`（05:53:41Z，本机手发）、`modified_on=2026-10-14T05:53:43Z` 没变；线上 `/api/stats` 200、`/api/points` 401，`/DEPLOY.md` 与 `/AGENTS.md` 仍 404 |

| 2026-10-14 14:45 | 线上 | 只读核查误发布影响（未改动线上任何东西） | 接口探测 + `npx wrangler d1 execute milk-frog --remote --json --command "..."` + Cloudflare GraphQL | `GET /api/points` 带登录态 → 500 空 body（`readWallet` 读了不存在的列）；`/api/stats` 200、`/api/leaderboard?limit=3` 200 且带登录态 `me` 正常；`players` 表只有 4 列（openid/nickname/best_score/updated_at，没有 points/eagle_eye）；当天该 Worker 调用 success 2212、scriptThrewException 仅 2（均为人工探测）；全库 2941 人里 1188 人 `best_score <= 0`，这些人在正式版排行榜会多显示一块「我的名次：第 名 / 最高分 0」 |
| 2026-10-14 14:54 | 线上 | 回滚 Worker 到误发布前的版本（本轮执行） | `npx wrangler versions deploy b6034800-304e-475d-a99b-8095e2bc6b88@100% --yes` | 回滚前 `aeb8d6b1`（05:58:37Z）；回滚后当前部署 `b6034800`（100%，版本创建于 2026-10-13T08:25:18Z，对应 commit `2de6804`）。验证：`GET /api/points` 带/不带登录态均 404、`/api/points/earn` 404、`/api/eagle-eye/state` 404、`/api/stats` 200、`/api/leaderboard?limit=3` 200 且未登录时 `me: null` |

| 2026-10-15 约 11:30 | 线上 | 优化 D1 读取：建排序索引 + 汇总表（player_stats / score_buckets + 触发器）+ 部署新版 Worker（本轮执行） | `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-14-players-rank-index.sql`；`npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-14-player-stats-buckets.sql`；`npx wrangler deploy`（不带 --env） | 索引：8333 行读 / 4125 行写；汇总表：8904 行读 / 70 行写（此后 3 张表）；一致性 players=4125 / stats_players=4125 / bucket_sum=2357 / diff=0；部署 version `35550fb2-6554-43d8-b572-eb64eca72834`；`/api/stats` 200 `{"players":4131}`、`/api/leaderboard` 200（前 20）；真实新用户登录注册成功（stats 4125→4127，触发器联动）；score/nickname 写路径用临时 openid 冒烟通过并已清理（probes=0）；`/api/user` 等新接口当前报 `no such column: points`，属计划内，等新版小程序发布时再跑 2026-10-13 迁移 |
| 2026-10-15 约 12:10 | 测试 | 按最新代码部署 staging（本轮执行） | `npx wrangler deploy --env staging` | version `b78a79fa-f69f-45fd-b4b9-63221440cbd8`；`GET /api/stats` → 200 `{"players":4}`、`/api/leaderboard` 200、`/api/user` 与 `/api/points` 无 token 均 401 `{"error":"未登录"}`；测试库 4 张表齐全（players 含 points/eagle_eye、player_events、player_stats、score_buckets） |
| 2026-10-15 下午 | 线上 | 补最后一条迁移：`players` 加 `points` / `eagle_eye` 两列 + 建 `player_events` 表 + 老用户一次性礼包（本轮执行） | `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-13-player-points-eagle-eye.sql` | 5 条语句 / 13468 行读 / 4488 行写 / 10.17ms / 库表数 3→4；迁移前基线 4481 人 → 礼包发出 4481 份（`eagle_eye=10` 共 4481 人），迁移后新注册 1 人拿默认 3，`legacy-eagle-eye-gift` sentinel 恰好 1 行，`SUM(eagle_eye)=44813=4481*10+3*1`；一致性 `player_stats`=4482=`COUNT(*)`、`score_buckets` 合计 2564 = 上榜人数；`handleUser`（`nickname,best_score,points,eagle_eye,updated_at`）与 `readWallet`（`points,eagle_eye,nickname`）两条 SQL 线上均可执行；接口 `/api/stats` 200 `{"players":4483}`、`/api/leaderboard?limit=2` 200 `me:null`、`/api/points`、`/api/user`、`points/earn`、`points/spend`、`eagle-eye/use`、`eagle-eye/reward` 无 token 均 401；当日 Worker 调用 2322 次（success 2321 + clientDisconnected 1、scriptThrewException 0），其中 2026-10-15 11:24 部署点之后 1285 次全 success。**未执行 `npx wrangler deploy`**：线上 Worker 已是同一份代码（commit `a4c6138`，版本 `35550fb2`），重复部署无行为差异 |
| 2026-10-15 下午 | 测试 + 线上 | 删除新版本小程序不再调用的 `GET /api/stats` / `GET /api/points`（三个文件：`worker/api.js`、`tools/preflight.mjs`、本文件），重新部署两个环境（本轮执行） | `git push origin main`（`a5dde4b..fa107f9`）；`npx wrangler deploy --env staging`；`npx wrangler deploy`（不带 `--env`） | 上线前 `node tools/preflight.mjs --db`：线上库与测试库六个标记（`points` / `eagle_eye` / `player_events` / `players_rank` / `player_stats` / `score_buckets`）全 `OK`；路由冒烟（`local/verify-routes-20261015.mjs`，直接 import `handleApi`，不连库）：9 条路由行为符合预期，其中 `GET /api/stats`、`GET /api/points` 均 404 `{"error":"接口不存在"}`；测试 version `76add14c-e1bc-4280-ac5c-493a37661761`、线上 version `f477bfad-0ecc-4e0a-9bb5-fbaf010bc864`（回退点 `35550fb2-6554-43d8-b572-eb64eca72834`）；线上 11 项探测全对：`/api/user`、`POST /api/score`、`POST /api/nickname`、`points/earn`、`points/spend`、`eagle-eye/use`、`eagle-eye/reward` 无 token 均 401，`GET /api/stats` 与 `GET /api/points` 404，`/api/leaderboard?limit=2` 200（`鸡蛋仔` 936 分），`/` 200、`/json/page-ads.json` 200、`/DEPLOY.md` 404；自 00:00Z 起 Worker 调用 2659 次（success 2658 + clientDisconnected 1，`scriptThrewException` 0），03:24Z（11:24 那次部署）之后 1621 次全 0 错误；线上真实流量（近 1 小时）：`/api/user` 144 次 200（新包）、`/api/stats` 82 次 200 全部在 15:38 之前、之后只剩本轮自己的 1 次 404，说明老包基本退场 |
| 2026-10-15 约 20:56 | 线上 | 页面外链文案更新：`web/js/config.js` 主按钮 `challenge` 链接由 `https://mp.weixin.qq.com/s/NZTkspV7us1JqeoB4o8zAw` 改为 `https://mp.weixin.qq.com/s/2LqVbozbIpyguiyLKiydWA`（本轮执行部署；同时把 `495d16b` 删除废弃 Pages Functions 入口的改动一起发上线） | `npx wrangler deploy`（不带 `--env`） | 部署前 `node tools/preflight.mjs --db`：待办为空、线上与测试六个库标记全 `OK`、两环境 `/api/user` 均 401；本次只上传 1 个变更资源 `/js/config.js`（共 624 个资源，线上原有资源未重传）；version `7a2337cd-b0c6-46d6-910a-d7bc01aafb43`（回退点 `f477bfad-0ecc-4e0a-9bb5-fbaf010bc864`）；线上验证：部署前 `/js/config.js` 还是旧链接、部署后返回新链接，`/api/user` 401、`/api/leaderboard?limit=2` 200、`/` 200、`/json/page-ads.json` 200、`/DEPLOY.md` 404 |
| 2026-10-15 约 21:16 | 线上 | 远程广告配置瘦身：`web/json/page-ads.json` 删掉老版小程序专用的 `pageAdWindowMinutes` / `pageAdSlots` / `pageAdUnitIds`，只留新版读取的 `donationUrl` / `gameColorConfig` / `pageAdUnitIdsV2`（本轮执行部署；改动**未提交**） | `npx wrangler deploy`（不带 `--env`） | 换的前提是老包退场：`/api/stats`、`/api/points`（只有老包会调）最后一次真实请求 10-15 15:49 +08，之后无；部署前 `node tools/preflight.mjs --db`：六个库标记全 `OK`、两环境 `/api/user` 均 401、待办只提示 `web/` 有未提交改动；version `7e38d4f2-3bdc-404b-a28f-0ac07579f358`（回退点 `7a2337cd-b0c6-46d6-910a-d7bc01aafb43`）；本次上传 1 个变更资源 `/json/sticker-gallery.json`，**不是本轮改动**（工作区里另一处未提交编辑被顺带发上线）；线上验证：`/json/page-ads.json` 200、673 字节、与工作区逐字节一致（ETag 由 `W/"f93e5e30…"` 变 `W/"16be3d1f…"`）、`/api/user` 401、`/api/leaderboard?limit=2` 200、`/` 200、`/DEPLOY.md` 与 `/AGENTS.md` 404；老包若还有零星在线，只会回退到包内旧广告位 ID（`adunit-206e4eed07df0a71` / `adunit-1daf3c20b0292b6f` / `adunit-1a11a65e46cbe4be`），不再被远程覆盖 |
| 2026-10-15 约 21:21 | 线上 | 重新部署，把工作区里另一处未提交编辑（`web/json/sticker-gallery.json`：表情包列表加第四弹，封面 `34.webp` → `35.webp`）也发上线；本轮同时在 web 仓库提交并推送 `1c079f2`（`json/page-ads.json` 瘦身 + `json/sticker-gallery.json` + 本文件记录） | `git push origin main`（`ea4e981..1c079f2`，本地/远端 SHA 一致）；`npx wrangler deploy`（不带 `--env`） | 线上 version `5742055f-e4f4-4fa4-b4fe-c30943fac2b1`（回退点 `7e38d4f2-3bdc-404b-a28f-0ac07579f358`），本次只上传 1 个变更资源 `/json/sticker-gallery.json`；验证：线上 `/json/sticker-gallery.json` 953 字节与仓库逐字节一致、`/json/page-ads.json` 673 字节仍是 `donationUrl` / `gameColorConfig` / `pageAdUnitIdsV2` 三段且与仓库一致；`/api/user` 401、`/api/leaderboard?limit=2` 200、`/` 200，`/DEPLOY.md`、`/AGENTS.md`、`/wrangler.toml`、`/db/schema.sql`、`/tools/preflight.mjs`、`/.dev.vars` 均 404；push 未触发自动构建（`wrangler deployments list` 里两次部署都是本机 21:15 / 21:21 发起的） |
| 2026-10-18 12:17 | 测试 | 部署 staging（本轮执行） | `node tools/preflight.mjs --db`；`npx wrangler deploy --env staging` | 预检：线上库与测试库六项结构全 `OK`，待办为空；staging version `cccdf225-1aa1-4dea-938a-0e9cf5855f7b`；上传 3 个变更资源 `/js/config.js`、`/json/page-ads.json`、`/json/sticker-gallery.json`；`GET https://milkyfrog-dev.toolsbox.vip/api/user` → 401 `{"error":"未登录"}`，`/api/leaderboard?limit=2` → 200，`/json/page-ads.json` → 200 且含 `gameFailure: adunit-206e4eed07df0a71`；线上 `/api/user` 401、`/api/leaderboard?limit=2` 200；未执行线上 deploy |
| 2026-10-18 12:39 | 线上 | 发布远程广告配置：`web/json/page-ads.json` 增加 `gameFailure: adunit-206e4eed07df0a71`（失败抽屉广告位） | `node tools/preflight.mjs --db`；`npx wrangler deploy`（不带 `--env`） | 预检：线上/测试库六项结构全 `OK`、待办为空；线上 version `b625a3d0-7ee3-462a-a568-5d6db8227b57`（回退点 `5742055f-e4f4-4fa4-b4fe-c30943fac2b1`）；本次仅上传 1 个变更资源 `/json/page-ads.json`；线上 `/json/page-ads.json` 200 且含 `gameFailure: adunit-206e4eed07df0a71`，与工作区 SHA256 一致；`/api/user` 401、`/api/leaderboard?limit=2` 200、`/` 200、`/json/sticker-gallery.json` 200、`/js/config.js` 200；`/DEPLOY.md`、`/AGENTS.md`、`/wrangler.toml` 均 404 |
| 2026-10-18 14:26 | 测试 | 部署 staging：颜色找不同/颜色消消乐玩法与移除分数上限（本轮执行） | `npx wrangler deploy --env staging` | staging version `fd754116-ea0a-4bdb-9c40-72956b880fe3`；deployment `8391f190-8966-4c3c-a562-178060b5c95e`（06:26:48Z）；`GET https://milkyfrog-dev.toolsbox.vip/` → 200，`/api/user` → 401 `{"error":"未登录"}`，`/api/leaderboard?limit=2` → 200，`/api/score` GET → 404，`/DEPLOY.md`、`/AGENTS.md`、`/wrangler.toml` → 404；测试库 `milk-frog-staging` 六项结构标记全 `OK`；未执行线上 deploy，线上最新仍为 `b625a3d0`（12:39，仅广告配置） |
| 2026-10-18 14:59 | 线上 | 发布当前最新后端代码：移除服务端分数上限（`MAX_SCORE`） | `node tools/preflight.mjs --db`；`npx wrangler deploy`（不带 `--env`） | 预检：线上/测试库六项结构全 `OK`、待办为空；线上 version `438310f0-ff18-42a3-b5f3-7306142136e1`（回退点 `b625a3d0-7ee3-462a-a568-5d6db8227b57`）；assets 无变更，仅 Worker bundle 13.91 KiB；线上 `/api/user` 401、`/api/leaderboard?limit=2` 200、`/api/score` GET 404、`/` 200、`/json/page-ads.json` 200、`/js/config.js` 200，`/DEPLOY.md`、`/AGENTS.md`、`/wrangler.toml` 均 404；发布前 24h 免费额度实测：Workers 请求 9,872/100,000，D1 写 8,964/100,000 行、读 19,029/5,000,000 行 |
| 2026-10-18 15:01 | 线上 | 撤销误发布：小程序尚未发版，回滚到发布前版本 | `npx wrangler rollback b625a3d0-7ee3-462a-a568-5d6db8227b57 --name the-great-toad-color-challenge-web --message "撤销误发布：小程序尚未发版" --yes` | 当前线上 version `b625a3d0`（发布前版本）；`/api/user` 401、`/api/leaderboard?limit=2` 200、`/api/score` GET 404、`/` 200、`/json/page-ads.json` 200；本次未改 D1 |

| 2026-10-19 10:11 | 线上 | 发布当前最新后端代码：移除服务端分数上限（`MAX_SCORE`），配合小程序正式版上线 | `node tools/preflight.mjs --db`；`npx wrangler d1 execute milk-frog --remote --json --command "SELECT ..."`（只读复核）；`npx wrangler deploy`（不带 `--env`） | 预检：测试库六项结构全 `OK`；线上库预检那次查询瞬时失败，手动重跑同一只读 SQL 得 `has_points/has_eagle_eye/has_events/has_rank_index/has_player_stats/has_score_buckets` 全为 1，`rows_written: 0`；工作区两仓库均无未提交改动；线上 version `be0f4a4b-6b99-4ce1-a7b0-705f82785c31`（回退点 `b625a3d0-7ee3-462a-a568-5d6db8227b57`），assets 无变更，仅 Worker bundle 13.91 KiB；验证：`/api/user` 401 `{"error":"未登录"}`、`/api/leaderboard?limit=2` 200、`/api/score` GET 404 `{"error":"接口不存在"}`、`/` 200、`/json/page-ads.json` 200 且含 `gameFailure`、`/json/sticker-gallery.json` 200、`/js/config.js` 200，`/DEPLOY.md`、`/AGENTS.md`、`/wrangler.toml` 均 404；本次未改 D1 |

| 2026-10-25 14:55 | 测试 | 部署 staging：排行榜默认展示条数 20→30 | `node tools/preflight.mjs --db`；`npx wrangler deploy --env staging` | 预检：线上/测试库六项结构全 `OK`，仅提示 web/ 有未提交改动；staging version `d2bf1b2c-2cef-4a8e-902e-9716c0ad5858`；`/api/leaderboard` 返回 30 条（末位 rank=30），`/api/user` 401 `{"error":"未登录"}`；未改 D1 |
| 2026-10-25 14:55 | 线上 | 部署线上：排行榜默认展示条数 20→30 | `node tools/preflight.mjs --db`；`npx wrangler deploy`（不带 `--env`） | 预检：线上/测试库六项结构全 `OK`，仅提示 web/ 有未提交改动；线上 version `41675837-dd34-4a2d-932e-5d4f8033ba76`（回退点 `be0f4a4b-6b99-4ce1-a7b0-705f82785c31`）；assets 无变更，Worker bundle 13.91 KiB；`/api/leaderboard` 返回 30 条（末位 rank=30），`/api/user` 401 `{"error":"未登录"}`，`/` 200；未改 D1 |

| 2026-10-28 14:23 | 线上 | 部署线上：新增表情包第五弹（`json/sticker-gallery.json`） | `node tools/preflight.mjs --db`；`npx wrangler deploy`（不带 `--env`） | 预检：线上/测试库六项结构全 `OK`；提交 `258f79e` 已推送；线上 version `180ccf0e-2e36-493c-aba0-a88d22b3ce7e`（回退点 `41675837-dd34-4a2d-932e-5d4f8033ba76`）；上传 1 个静态资源 `/json/sticker-gallery.json`，Worker bundle 13.91 KiB；`/json/sticker-gallery.json` 200 且首条为「奶蛙表情包第五弹」、`/api/user` 401、`/api/leaderboard?limit=2` 200；未改 D1 |
| 2026-10-28 14:24 | 测试 | 部署 staging：新增表情包第五弹（`json/sticker-gallery.json`） | `npx wrangler deploy --env staging` | staging version `cf337bee-b817-4b7a-941a-1e9773188e68`；上传 1 个静态资源 `/json/sticker-gallery.json`；`/json/sticker-gallery.json` 200 且首条为「奶蛙表情包第五弹」、`/api/user` 401、`/api/leaderboard?limit=2` 200；未改 D1 |

| 2026-10-28 18:26 | 线上 | 部署线上：更新推荐小程序卡片与封面图 | `node tools/preflight.mjs --db`；`npx wrangler deploy`（不带 `--env`） | 预检：线上/测试库六项结构全 `OK`、无待办；提交 `08f797a` 已推送；线上 version `79f234cf-d656-4d64-b6e5-264b0e3072a6`（回退点 `180ccf0e-2e36-493c-aba0-a88d22b3ce7e`）；上传 2 个静态资源 `/json/related-mini-programs.json`、`/images/share-cover.png`；`/api/user` 401、`/api/leaderboard?limit=2` 200、`/images/share-cover.png` 200、`/json/related-mini-programs.json` 200；未改 D1 |
| 2026-10-28 18:26 | 测试 | 部署 staging：更新推荐小程序卡片与封面图 | `npx wrangler deploy --env staging` | staging version `821c9921-e71c-44d7-943e-b7f8ab41e4f9`；上传 2 个静态资源 `/json/related-mini-programs.json`、`/images/share-cover.png`；`/api/user` 401、`/api/leaderboard?limit=2` 200、`/images/share-cover.png` 200、`/json/related-mini-programs.json` 200；未改 D1 |

| 2026-10-29 14:11 | 线上 | 部署线上：降低 D1 每日写入（积分幂等改用 `players.last_round_id`、最高分同桶不搬桶、删冗余索引 `players_best_score`） | `node tools/preflight.mjs --db`；`npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-29-d1-write-reduction.sql`；`npx wrangler deploy`（不带 `--env`） | 迁移 4 条语句 / 读 50 行 / 写 3 行 / 库 3.29MB；预检线上七项全 `OK`（测试库仅缺 `last_round_id`，未迁移）；线上 version `7b388e0d-4f58-4e85-aa73-9cbe296a2962`，bundle 13.93 KiB；`/api/user` 401、`/api/leaderboard?limit=2` 200、`/` 200、`/api/stats` 404；部署后 2 分钟真实流量 53 个请求全部 200/`ok`、`exception` 0（其中 `/api/points/earn` 7 次、`/api/score` 13 次、`/api/login` 14 次、eagle-eye 1 次）；小程序未改动，旧版与审核中新版共用同一接口契约 |
| 2026-10-29 14:15 | 测试 | 部署 staging：同步 D1 写入优化（迁移 + Worker） | `npx wrangler d1 execute milk-frog-staging --remote --file=db/migrations/2026-10-29-d1-write-reduction.sql`；`npx wrangler deploy --env staging` | 迁移 4 条语句 / 读 50 行 / 写 3 行 / 库 52KB；预检线上与测试库七项全 `OK`、待办为空；staging version `bb0b69a9-bc08-45a4-af5a-a26c45b71f85`；`https://milkyfrog-dev.toolsbox.vip/api/user` 401、`/api/leaderboard?limit=2` 200（30 条）、`/` 200；结构复核 old_idx=0 / guard_ok=1 / has_col=1 |
| 2026-10-29 14:16 | 测试 | 修复 2026-10-29 优化引入的桶计数缺陷：`score_buckets_update` 守卫把首次得分 1-9 当成同桶跳过（`old=0` 与 `new=1..9` 的 `best_score/10` 都是 0），并按 `players` 全量重算 `score_buckets` | `npx wrangler d1 execute milk-frog-staging --remote --env staging --file=db/migrations/2026-10-29-fix-bucket-guard.sql` | 4 条语句 / 读 101 行 / 写 14 行；修复后 `bucket_sum=truth_ranked=42`；staging `/api/leaderboard` 200；本地 SQLite 实测 0→5 记入 bucket 0=1、5→15 换桶、15→17 不动、17→25 换桶；本次未 deploy（Worker 代码未变） |
| 2026-10-29 14:19 | 线上 | 修复同一桶计数缺陷并重算 `score_buckets`（不动 Worker） | `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-29-fix-bucket-guard.sql` | 修复前线上 `bucket_sum=7767`、`truth_ranked=7779`（差 12，且每有一个新玩家首次得 1-9 分就继续扩大）；修复后 `bucket_sum=truth_ranked=7780`、`bad_buckets=0`、`player_stats=players=13095`；4 条语句 / 读 15,731 行 / 写 326 行；远程 `sqlite_master` 已含 `AND (old.best_score = 0 OR ...)`；线上 `/` 200、`/api/leaderboard` 200、`/api/user` 401；约 60 秒真实流量 `outcome=ok`、`exceptions=[]`；未 deploy |
| 2026-10-29 约 15:53 | 线上 | 部署首页入口远程开关 JSON（只新增静态文件，未改 D1） | `npx wrangler deploy`（不带 `--env`） | 上传 1 个静态资源 `/json/home-buttons.json`；version `1d835134-dc1c-47cd-91ed-e23fee79d59f`；`/json/home-buttons.json` 200 且 `puzzle/colorMemory/colorCount/colorTrick=false`、其余 `true`；`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200 |
| 2026-10-29 约 15:54 | 测试 | 同步首页入口远程开关 JSON | `npx wrangler deploy --env staging` | 上传 1 个静态资源 `/json/home-buttons.json`；version `1b4f7e39-ad0d-4e58-b6c6-527641d87823`；`/json/home-buttons.json` 200 且内容与线上一致；`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200 |
| 2026-10-29 16:06 | 线上 | 重新部署 Worker（本次只有小程序端骨架屏改动，后端代码与静态资源均无变化） | `node tools/preflight.mjs --db`；`npx wrangler deploy`（不带 `--env`） | 预检线上与测试库七项结构全 `OK`、唯一待办为 `DEPLOY.md` 未提交；749 个资源、`No updated asset files to upload`；version `96d95a55-e3ab-41e2-a213-70f585deedb0`；`/json/home-buttons.json` 200 且内容不变（`puzzle/colorMemory/colorCount/colorTrick=false`、其余 `true`）、`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200；未改 D1 |
| 2026-10-29 16:06 | 测试 | 同步重新部署 staging | `npx wrangler deploy --env staging` | 751 个资源、`No updated asset files to upload`；version `e2bbaa32-1cee-496f-ad72-6da0e0b05cd1`；`/json/home-buttons.json` 200 且与线上逐字段一致、`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200；未改 D1 |
| 2026-10-30 13:55 | 测试 | 首页入口远程开关改为只显示「颜色找不同」，其余 10 个入口关闭（只改静态 JSON，未改 D1） | `node tools/preflight.mjs --db`；`npx wrangler deploy --env staging` | 预检线上/测试库七项结构全 `OK`，唯一待办为 `json/home-buttons.json` 未提交；上传 1 个静态资源 `/json/home-buttons.json`；staging version `7a1aa4b9-f733-4285-91c6-fba74e0f5071`；JSON 200、244 字节，唯一启用项为 `findDifference`；`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200；未改 D1 |
| 2026-10-30 13:56 | 线上 | 同步首页入口远程开关：只显示「颜色找不同」，其余 10 个入口关闭（只改静态 JSON，未改 D1） | `npx wrangler deploy`（不带 `--env`） | 上传 1 个静态资源 `/json/home-buttons.json`；线上 version `3362c8a8-c476-46b1-9bb2-696b5fbec5bb`；JSON 200、244 字节，唯一启用项为 `findDifference`；`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200；未改 D1 |
| 2026-10-31 18:29 | 测试 | 首页入口远程开关全部开启，11 个按钮均为 `true`（只改静态 JSON，未改 D1） | `node tools/preflight.mjs --db`；`npx wrangler deploy --env staging` | 预检线上/测试库七项结构全 `OK`，唯一待办为 `json/home-buttons.json` 未提交；上传 1 个静态资源 `/json/home-buttons.json`；staging version `c187a16b-9414-4417-81a2-bd18c00c67b3`；JSON 200，11 项全 `true`；`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200；未改 D1 |
| 2026-10-31 18:30 | 线上 | 同步首页入口远程开关全部开启，11 个按钮均为 `true`（只改静态 JSON，未改 D1） | `npx wrangler deploy`（不带 `--env`） | 上传 1 个静态资源 `/json/home-buttons.json`；线上 version `3444141f-5a05-4e8d-a102-8c71a41fee09`；JSON 200，11 项全 `true`；`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200、`/api/stats` 404；未改 D1 |
| 2026-10-31 21:17 | 测试 | 回退排行榜 3 分钟缓存（撤销 20:57 的 staging `8cb79046-c5b2-4b6e-a06d-676481774230`），`worker/api.js` 恢复 `HEAD` 后重新部署 staging | `node --check worker/api.js`；`node tools/preflight.mjs --db`；`npx wrangler deploy --env staging` | `worker/api.js` 与 `HEAD` 无差异；bundle 13.93 KiB；staging version `0c9f17c1-c14f-4496-9ff1-c96af5b4db56`；`/api/leaderboard` 200 且 30 条（首名 1724，末名 11）、`/api/user` 401、`/` 200、`/json/home-buttons.json` 200；线上仍为 18:30 版 `3444141f-5a05-4e8d-a102-8c71a41fee09`，未部署线上、未改 D1 |

| 2026-11-03 18:35 | 测试 | 回退误部署的贪吃蛙榜单后端：本地 `worker/api.js`、`db/schema.sql` 与迁移先恢复 `HEAD`，重发干净 staging 并删除测试库 `snake_players`、`snake_score_stats` | `node tools/preflight.mjs --db`；`npx wrangler deploy --env staging`；`npx wrangler d1 execute milk-frog-staging --remote --command "DROP TABLE IF EXISTS snake_players; DROP TABLE IF EXISTS snake_score_stats;"` | 预检线上/测试库七项结构全 `OK`、待办为空；staging version `583a3764-b8a3-427f-9f39-9e072c3bb70b`；清理前复核 `snake_players=0`、`snake_score_stats=1`，清理后 `snake%` 表查询结果为空；`/api/user` 401、`/api/leaderboard?limit=2` 200、`/api/snake/leaderboard` 404、`/api/stats` 404；线上未部署、未改 D1 |
| 2026-11-17 20:06 | 线上 | 重新部署 Worker（工作区干净、无新迁移，静态资源与代码均无变化；未改 D1） | `node tools/preflight.mjs --db`；`npx wrangler deploy`（不带 `--env`） | 预检线上/测试库七项结构全 `OK`、待办为空；752 个资源、`No updated asset files to upload`、bundle 13.93 KiB / gzip 3.70 KiB；线上 version `553328af-242e-48a7-b42e-2687ce4d033b`（Cloudflare 记录 2026-11-17T12:06:36Z）；`/` 200、`/json/home-buttons.json` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200（30 条，首名 60444）、`/api/stats` 404；未改 D1 |
| 2026-12-13 14:29 | 测试 | 推荐小程序新增“奶蛙极速滑雪”（AppID `wxafd3b77d7e33b609`，小游戏入口 `path` 为空，新增 logo `/images/milk-frog-ski.png`） | `node tools/preflight.mjs --db`；`npx wrangler deploy --env staging` | 预检线上/测试库七项结构全 `OK`、无新增迁移；上传 2 个静态资源 `/json/related-mini-programs.json`、`/images/milk-frog-ski.png`；staging version `dfcafdba-7872-4892-9393-d362a51450c9`（回退点 `583a3764-b8a3-427f-9f39-9e072c3bb70b`）；JSON 200 且含“奶蛙极速滑雪”（5 条配置、`path` 为空）；logo 200 `image/png`、1,627,969 字节；`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200；未改 D1 |
| 2026-12-13 14:31 | 线上 | 同步推荐小程序新增“奶蛙极速滑雪”（只改静态 JSON 与 logo，未改 Worker 代码或 D1） | `node tools/preflight.mjs --db`；`npx wrangler deploy`（不带 `--env`） | 预检线上/测试库七项结构全 `OK`、无新增迁移；上传 2 个静态资源 `/json/related-mini-programs.json`、`/images/milk-frog-ski.png`；线上 version `1a475bf9-917f-4ae4-83f9-c240818af896`（回退点 `553328af-242e-48a7-b42e-2687ce4d033b`）；JSON 200 且含“奶蛙极速滑雪”（5 条配置、`path` 为空）；logo 200 `image/png`、1,627,969 字节；`/` 200、`/api/user` 401、`/api/leaderboard?limit=2` 200、`/DEPLOY.md` 404；未改 D1 |

## 十二、隔久了怎么恢复上下文

三步，两分钟：

1. 读本文件，重点看第一、二、三、七、十、十三节
2. `cd web; node tools/preflight.mjs --db`——「待办」会直接告诉你线上还差哪一步
3. 需要本机级细节（wrangler 登录位置、本机踩过的坑）看记忆笔记：
   `C:\Users\blbq2\.codex\memories\extensions\ad_hoc\notes\20261014-121613-the-great-toad-envs-and-deploy.md`

**什么时候必须回来改这个文件**：改域名 / 建新库 / 加新迁移脚本 / 改上线顺序 / 每次上线跑完（追加第十一节）。

**最容易丢的几件事**：

- 迁移脚本忘了跑，新接口 500
- `deploy` 的 `--env` 带错方向，把测试发成了线上（或反过来把线上发成测试）
- 改了 `constants/wechat-login.js` 的域名映射，但没重新上传体验版，测试环境不生效
- 微信后台的 request 合法域名没加新域名（每月只有 5 次修改机会，先想清楚再改）

## 十三、接口清单与 `/api/user` 字段契约

`worker/api.js` 里的 `ROUTES` 就是全部路由，`方法 + 路径` 必须完全匹配，否则 404 `{"error":"接口不存在"}`。
鉴权=「需要」表示请求头必须带 `authorization: Bearer <token>`，缺失或过期返回 401 `{"error":"未登录"}`（客户端拿到 401 会清 token 重登一次再重试）。

| 方法 路径 | 用途 | 鉴权 | 读行数 | 写库 |
| --- | --- | --- | --- | --- |
| `POST /api/login` | `code` 换 token（有效期 7 天） | 不需要 | — | 新用户注册要写 |
| `POST /api/score` | 上报本局分数、刷新最高分 | 需要 | — | 写 |
| `POST /api/nickname` | 保存昵称 | 需要 | — | 写 |
| `GET /api/leaderboard` | 榜单前 30 名 + 自己的名次 | 可选 | 30 + 5 | 不写 |
| `GET /api/user` | **`players` 表全字段 + 总人数**，读玩家资料只走这一个 | 需要 | 2 | 不写 |
| `POST /api/points/earn` | 结算本局积分 | 需要 | — | 写 |
| `POST /api/points/spend` | 用积分换鹰眼 | 需要 | — | 写 |
| `POST /api/eagle-eye/use` | 消耗一次鹰眼 | 需要 | — | 写 |
| `POST /api/eagle-eye/reward` | 看完激励广告加一次鹰眼 | 需要 | — | 写 |

读行数一列是 2026-10-14 在本地 dev 库（2953 个玩家）实测值；榜单和名次是两条 SQL 合计，名次靠 `players_rank` 索引 + `score_buckets` 汇总才只有 5 行，没有它们会退化成全表扫描。

### `/api/user` 字段契约

`players` 表实际只有 6 列：`openid`、`nickname`、`best_score`、`points`、`eagle_eye`、`updated_at`。
`GET /api/user` 返回**除 `openid` 之外的全部 5 列**，再额外带上总人数 `players`（它来自 `player_stats`，不是 `players` 的列）：

```json
{
  "bestScore": 842,
  "bestScoreAt": 1760002856,
  "eagleEye": 3,
  "nickname": "奶蛙2856",
  "players": 2953,
  "points": 0
}
```

- `bestScoreAt` 就是 `updated_at`，表示达成当前最高分的时刻（同分排序要用）；`points` 是 `REAL`，可能带小数（本局分数 ÷ 10）
- 接口是驼峰、库里是下划线，转换只在这一处做；**`openid` 一律不出接口**
- 没有 token → 401；玩家那一行不存在时返回默认值（`eagleEye` = `EAGLE_EYE_INITIAL_COUNT`，其余 0）
- 客户端只有 `utils/player.js` 的 `requestUser()` 调它，`pages/index`、`pages/game`、`pages/result`、`pages/settings`、`components/eagle-eye-drawer` 都从这里取资料；**读接口只剩「个人资料」和「榜单」两个，其余全是写**
- 2026-10-15 删掉了 `GET /api/stats`、`GET /api/points`（新版本小程序都不再调用）：老包再调这两个路径会拿到 404 `{"error":"接口不存在"}`，客户端是静默忽略，不会报错，只是那两处数字不再刷新

### 上线顺序（四条迁移不能反）

1. `cd web; node tools/preflight.mjs --db`（只读，看「待办」）
2. `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-13-player-points-eagle-eye.sql`
3. `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-14-players-rank-index.sql`
4. `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-14-player-stats-buckets.sql`
5. `npx wrangler d1 execute milk-frog --remote --file=db/migrations/2026-10-29-d1-write-reduction.sql`
6. `npx wrangler deploy`（不带 `--env`）
7. 验接口：`curl.exe -s https://milkyfrog.toolsbox.vip/api/user` → 401，`.../api/leaderboard?limit=2` → 200，`.../api/stats` → 404
8. 小程序上传 → 提交审核 → 审核通过后发布

第 2～5 步必须早于第 6 步：新 Worker 的 `/api/user` 和带登录态的 `/api/leaderboard` 要读 `player_stats`、`score_buckets`，表不在就是 500；`/api/points/earn` 要写 `players.last_round_id`，列不在同样 500。
详细清单和重复执行注意事项见第十节。

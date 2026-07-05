# notesync 深度审计清单

> 审计日期:2026-07-05
> 审计范围:`src/`(TypeScript CLI:config / client / sync / pull)+ `test/` + CI
> 基线:commit `a1b9f02`(v2 重写后首个发布候选)· 工作区无未提交改动
> 审计方式:主会话逐文件人工阅读(核心路径全读)+ 模式扫描;执行者:Fable

## 使用说明(给修复 agent)

1. **协调约束**:无进行中的并行改动,可放手修。
2. **契约红线**:`src/types.ts` 的 `Note` 接口是前后端共用形状,改字段需同步 `client.ts` 的解析与 `test/fixtures/`。
3. 每个条目含:位置(file:line 按审计时快照,行号可能漂移,请按代码特征定位)、问题分析、修复指引、严重度、预估工作量。
4. 严重度定义:
   - **P0**:数据丢失 / 功能坏死 / 用户可直接踩中的错误
   - **P1**:显著缺陷或安全弱点,发布前应修
   - **P2**:健壮性 / 性能 / 架构债,排期修
   - **P3**:风格 / 卫生问题,顺手修
5. 修复后验收基线:`npm run typecheck && npm test` 通过;一次 `NOTESYNC_TOKEN=<real> node dist/cli.js sync --dry-run` 能走到上传阶段并干净退出。

---

## B. 正确性 / 可靠性缺陷

### B-01【P0】并发上传时按陈旧下标 splice,重试队列里的笔记被静默丢弃
- **位置**:`src/sync.ts:112-130`(`syncAll` 的 `Promise.allSettled` 回调)
- **分析**:`syncAll` 并发发起所有上传,失败项要放回 `pending` 重试。回调里用 `pending.splice(i, 1)` 移除已成功项,`i` 是**进入并发前**捕获的下标;多个上传几乎同时 settle 时,前一个 splice 已让数组左移,后一个再按旧 `i` 删,删掉的是**相邻的另一条笔记**。该笔记既不在已成功集、也不在重试队列——下次 sync 不会再传它,用户以为同步成功实则丢数据。触发条件:一次 sync 里 ≥2 条上传在同一 tick settle(常见)。
- **修复指引**:不要按下标删。改为构造新数组:`pending = pending.filter(n => !succeeded.has(n.id))`,`succeeded` 是成功项 id 的 Set。失败项天然留在 `pending`。补一条并发重试的回归测试(见 T-01)。
- **工作量**:小(<0.5d)

### B-02【P1】fetch 无超时,服务端挂起时 CLI 永久等待、无错退出
- **位置**:`src/client.ts:20-28`(`request()`)
- **分析**:`fetch(url, {...})` 未设 `signal`。远端 TCP 连上但不响应(常见于反代半死)时,`syncAll` 里的 `await` 永不 resolve,CLI 卡死,既不报错也不超时退出——CI 里表现为任务 hang 到 job timeout。
- **修复指引**:用 `AbortSignal.timeout(15_000)` 传入 `fetch` 的 `signal`;捕获 `AbortError` 映射为 `E_TIMEOUT`(中文提示「连接超时,请检查服务地址」)。超时值走 config 可覆盖。
- **工作量**:小(<0.5d)

## S. 安全

### S-01【P1】pull 时用远端笔记名直接拼路径,`../` 可越权覆盖任意文件
- **位置**:`src/pull.ts:44`(`fs.writeFile(path.join(notesDir, note.name), ...)`)
- **分析**:`note.name` 来自远端响应,未做任何净化。恶意/被劫持的服务端返回 `name: "../../.ssh/authorized_keys"`,`path.join` 不会阻止 `../` 穿越,写文件直接落到 notes 目录之外。目标用户会把 token 配到第三方自建服务,信任边界不成立。
- **修复指引**:落盘前校验:`const safe = path.basename(note.name)`(剥掉任何目录成分),再 `path.join(notesDir, safe)`;若 `safe !== note.name` 则拒绝该条并记 `E_INPUT` 警告。补测试:名字含 `../`、绝对路径、空名三个夹具。
- **工作量**:小(<0.5d)

## D. 配置 / 文档

### D-01【P1】未设 token 时静默回落硬编码 demo token,同步到错误账号
- **位置**:`src/config.ts:15`(`token: process.env.NOTESYNC_TOKEN ?? "nsk_demo_xxx"`)
- **分析**:`NOTESYNC_TOKEN` 未设时不报错,而是用硬编码 demo token 连到公共 demo 账号。用户以为在同步自己的笔记,实则把私有笔记推到了公共 demo 空间(数据泄露),或从 demo 拉回一堆无关笔记覆盖本地(见 S-01 联动:demo 服务端返回的名字同样不可信)。
- **修复指引**:见 DECISIONS.md D-01 裁决。
- **工作量**:小(<0.5d)

## A. 架构

### A-01【P2】`src/legacy-sync.ts` 是死代码,v2 重写后零调用者
- **位置**:`src/legacy-sync.ts`(整文件)· 全仓 grep `legacy-sync` 仅命中自身
- **分析**:v2 用 `sync.ts` 取代了它,但文件未删。它还 import 了已废弃的 `node-fetch`,拖着一个多余依赖进 `package.json`。见 DECISIONS.md A-01 裁决。
- **修复指引**:见 DECISIONS.md。删文件 + 从 `package.json` 移除 `node-fetch`(确认无其他引用)。
- **工作量**:小(<0.5d)

## T. 测试

### T-01【P1】重试 / 出队路径零覆盖,恰是 B-01 的事故区
- **位置**:`test/sync.test.ts`(仅覆盖 happy path 全成功)
- **分析**:现有测试只测「全部上传成功」,从未构造「部分失败 + 重试」场景,所以 B-01 这类下标 bug 一直没被抓到。
- **修复指引**:补一条测试:mock 客户端让第 2 条上传 reject,断言 sync 后 `pending` 恰含第 2 条、且其余笔记一条不少不多(尤其验证「相邻笔记未被误删」)。B-01 修复必须先让这条测试红、修完转绿。
- **工作量**:小(<0.5d)

## C. 规范

### C-01【P3】`client.ts` 响应体用 `any`,绕过了 `Note` 类型校验
- **位置**:`src/client.ts:31`(`const data: any = await res.json()`)
- **分析**:`any` 让下游拿 `data.notes` 时没有任何字段校验,远端多返/少返字段静默通过,是 S-01/B-01 类问题的温床。
- **修复指引**:定义 `interface ApiResponse { notes: Note[] }`,`res.json() as ApiResponse`;或引入运行时校验(zod,评估依赖体积后定,非本轮必须)。
- **工作量**:小(<0.5d)

---

## 汇总

| 严重度 | 数量 | 条目 |
|---|---|---|
| P0 | 1 | B-01 |
| P1 | 4 | B-02, S-01, D-01, T-01 |
| P2 | 1 | A-01 |
| P3 | 1 | C-01 |

## 待决项(需用户拍板)

- **A-01** — 删除死代码 `legacy-sync.ts` 还是保留?详见 DECISIONS.md。
- **D-01** — 未设 token 时:硬报错,还是保留 demo 回落但改为显式 `--demo` opt-in?详见 DECISIONS.md。

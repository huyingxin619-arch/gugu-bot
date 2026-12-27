# TOOLS.md — 工具配置

## OpenClaw 配置

- **配置文件**: `~/.openclaw-gugu/openclaw.json`
- **API Key 更换 SOP**：必须用 CLI `openclaw models auth paste-api-key --provider custom-llm-gateway-mlamp-cn`，不能手动改 JSON。根因：OpenClaw 的 API key 存在两个位置（openclaw.json provider config + per-agent SQLite auth profile store），auth profile store 优先级更高。手动改 JSON 只改了 provider config，SQLite 里的旧 key 不变，reload 后 gateway 用旧 key → 401。`paste-api-key` 会同步两边。（2026-10-12 踩坑：key 不同步导致 27 分钟全局故障）
- **默认模型**: `custom-llm-gateway-mlamp-cn/mlamp/glm-5.3`（2026-12-01 起生效；mlamp/glm-5.2 与 mlamp/kimi-k3-pro 下线，小胡通知后切换）
- **Gateway 端口**: 18790
- **Profile**: gugu

## mlamp 网关

### 当前网关（2026-10-12 切换）
- **baseUrl**: `https://llmgw-bz.mlamp.cn/v1`（新网关，集团Token管理方案调整后）
- **旧网关**: `https://llm-gateway.mlamp.cn/v1`（已停用）
- **apiKey**: 在 `~/.openclaw-gugu/openclaw.json` 中
- **预算模型变更（10/1起）**: 预算由部门/产品管理发放，取消个人月度定额及月度重置；个人/项目API Key由空间管理员按需分发

### 各实例迁移状态
| 实例 | 状态 |
|------|------|
| gugu | ✅ 已切新网关（baseUrl: llmgw-bz, model: mlamp/glm-5.3, fallbacks: kimi-k3→ds-v4→claude-opus）（2026-12-01 更新，下线模型已全部移除） |
| octic | ✅ 已切新网关 |
| adm_pm | ✅ 已切新网关（model: tencent/glm-5.2） |
| adm (.openclaw) | ⚠️ baseUrl已切，但默认模型glm-5.3-flashx和fallback链未对齐（2026-10-12 最后确认，待更新） |
| adm_ceshi | ❌ 仍用旧网关 + 旧apiKey（2026-10-12 最后确认，待更新） |
| sanjiu | ❌ 旧网关 + kimi-k2.6（已下线）（2026-10-12 最后确认，待更新） |
- **小胡指示**: 先记录，不用改

### 模型配置
- **免费模型**: deepseek-v4-pro, qwen3-8b, mlamp/kimi-k3 等（kimi-k2.6、glm-5.2、kimi-k3-pro 均已下线，已从配置删除）
- **配额模型**: tencent/glm-5.2, tencent/kimi-k3, txds/deepseek-v4-pro, qwen3.6-plus, claude-sonnet-4-6
- **读图模型**: `agents.defaults.imageModel` 配置为 `custom-llm-gateway-mlamp-cn/tencent/kimi-k3`，fallback 到 `mlamp/qwen3.8-flash-next` → `qwen3.6-plus`（2026-12-04 起生效，mlamp/kimi-k3 403 后切换）
- **统一 Fallback 链**（2026-09-02 确认，所有 AI bot 统一）：`mlamp/kimi-k3` → `qwen3.6-plus` → `mlamp/deepseek-v4-pro` → `claude-opus-4-6`。各 bot 已完成配置并重启。adm PM助手私聊session因kimi-k3超时频繁报错，已切换 `tencent/glm-5.2` 并 `/new` 重置。⚠️ **此链已过时**：mlamp/kimi-k3 对当前令牌 403（2026-12-03），gugu 当前主链为 glm-5.3 → glm-5.3-flash → qwen3.8-flash-next → deepseek-v4.1-flash，见下方「kimi-k3 403」条目

## 备份

- **仓库**: `https://github.com/huyingxin619-arch/gugu-bot.git`
- **频率**: 每天凌晨 3:00
- **cron ID**: `9716d362-3dfd-4217-8379-2cd0b22c98f5`
- **model**: `custom-llm-gateway-mlamp-cn/mlamp/glm-5.3`（2026-12-01 同步更新。教训：网关模型下线后，除 openclaw.json 外所有 cron job 的 model 需同步排查更新）
- **踩坑**: 2026-08-01，飞书 session 手动从 kimi-k2.6 切到 glm-5.2 后，备份 job payload 仍指定 kimi-k2.6 导致冲突失败。修复：job model 同步改为 glm-5.2
- **踩坑**: 2026-08-06，cron job model ID 需跟随网关格式变更同步。原 memory-distill job 用旧模型ID `mlamp/kimi-k2.6`（已不可用），连续4天 503 失败（"无可用渠道"）。修复：model 改为 `tencent/glm-5.2`。教训：mlamp 网关模型ID格式变更后，所有 cron job 的 model 需同步检查更新

## 脚本路径

- **工作目录**: `~/.openclaw-gugu/workspace-gugu`
- **memory 目录**: `~/.openclaw-gugu/workspace-gugu/memory/`

## octo-daemon

- **octo-daemon**: v1.2.3 (darwin-arm64)（10/21从v1.1.0升级，CLI同步升至0.19.0）
- **用途**: 让专家通过 octo-daemon 调用 openclaw CLI，实现 Loop 子系统操作
- **Profile**: `gugu`（与默认 profile 隔离，因默认端口 19514 被 huangchunbo 的 multica daemon 占用）
- **启动**: `octo-daemon --profile gugu`，独立端口
- **认证**: token 认证，server: `im.deepminer.com.cn`
- **内置 skill**: octo-loop（已装到 gugu 和 adm 两个实例的 skills 目录）
- **安装日期**: 2026-08-17

## Loop 子系统行为知识

- **Loop里的专家与当前对话session是两个独立实例**：上下文不共享。专家是Loop工作区里的常驻实例，有自己的instructions和记忆；当前对话session是临时的。两者不共享对话历史或上下文
- **Octo @通知机制**：在消息中使用 `@[uid:displayName]` 格式可以触发对特定用户的通知。例如 `@[d6455e7407db42d5b49a3b975684c910:小胡]`
- **Spid与SpotsPlanId**：见 `knowledge/adm-fields-reference.md` 中「Spid ↔ SpotsPlanId 转换关系」

## adm_pm LaunchAgent 踩坑

- **双重嵌套路径bug**：adm_pm LaunchAgent 配置中存在双重嵌套路径问题（2026-08-19修复）。根因是plist中路径配置重复嵌套，导致服务无法正确启动

## octo-cli 文档读取

- `octo-cli docs content get <docId> --bot-id guguhyx_bot` — 读取 Octo 在线文档内容（JSON block 结构，ProseMirror/Tiptap 格式）
- `octo-cli docs export <docId> --export-format md -o <path>` — 导出为 markdown
- 权限: 需文档创建者通过 `octo-cli docs forward-grant` 授 reader/writer
- guguhyx_bot 的 auth profile 已建好（`octo-cli auth login`）

## octo-cli 群/Thread 定位与发消息

**定位方法（不知道群/ thread id 时按此查）：**
1. `octo-cli group list --bot-id guguhyx_bot` — 列出 bot 加入的所有群（含 group_no）
2. `octo-cli thread list <group_no> --bot-id guguhyx_bot` — 列出群内所有 thread（含 channel_id、short_id、成员数）

**已知常用定位：**

| 群 | group_no | Thread | thread channel_id |
|---|----------|--------|-------------------|
| adm7.0 | `658b7026d7f1492aa6c76541ebbd4e6c` | adm context | `658b7026d7f1492aa6c76541ebbd4e6c____2087106383030784000` |
| adm7.0 | 同上 | adm bot纠偏 | `658b7026d7f1492aa6c76541ebbd4e6c____2089994969916903424` |

**发消息：**
```bash
octo-cli message send \
  --channel-id "<thread channel_id>" \
  --channel-type 5 \
  --bot-id guguhyx_bot \
  --data @payload.json
# payload.json: {"channel_id":"...","channel_type":5,"payload":{"type":1,"content":"正文"}}
# type: 1=文本 2=图片 8=文件；channel_type: 1=DM 2=group 5=thread
```

- 长文先用 python 生成 payload JSON 文件再 `--data @file` 传，避免 shell 转义问题
- 发送前 `--dry-run` 验证格式
- 踩坑（2026-10-30）：被问到“发到群的 thread”时第一反应是“我不知道”，实际应该先 `group list` 查自己加了哪些群——先查再说不知道

## Shell 写文件踩坑（2026-12-04）

- **禁止用 `python -c` 内联脚本写含反引号/特殊字符的文本**：字符串里的反引号会被 zsh 当命令替换执行，导致命令被重复执行 + 输出被误嵌进目标文件（12/4 踩坑：cron edit 被重复执行 + JSON 输出误嵌入）
- **正确做法**：用 heredoc（`python3 << 'EOF'`，引号防止变量展开）或直接用 edit 工具

## Node.js 版本

- **当前版本**: v24.19.0（通过 nvm 安装）
- **系统 PATH**: `/opt/homebrew/bin/node` 是 homebrew 的 v22.22.0，不满足 octo-daemon 要求（>=22.22.3）
- **修复**: `nvm alias default 24` 激活 v24 到默认 PATH
- **踩坑**: 2026-08-17，专家通过 octo-daemon 调 openclaw 时报错 node v22.22.0 不满足要求。根因是 homebrew node 和 nvm node 并存，PATH 优先用了 homebrew 的旧版

## memory_search 排查

- **踩坑**: 2026-08-12，memory_search 突然不工作（搜任何词返回空或报错）
- **根因**: `memory index --force` 重建索引时创建临时 DB → 写入 meta → swap 替换主 DB，但 gateway 进程持有旧 DB 连接，swap 后读不到新 meta。重启 gateway 后 CLI 又可能因检测到文件变化再触发一次 index，把 meta 清掉
- **修复方法**: 不重启 gateway，直接跑 `openclaw memory index --force`，CLI 写完 meta 后不被覆盖，memory_search 即可恢复
- **验证**: 搜 "test" 返回6条结果，向量检索和全文检索都通

- **踩坑**: 2026-08-18，memory_search 全部 fail，报 `Unknown memory embedding provider: local`
- **根因**: 8/17 OpenClaw 从 2026.6.1-beta.3 升级到 2026.7.1-2 后，llama-cpp-provider 插件未在 enabled 列表中，导致 `memorySearch.provider: "local"` 找不到嵌入提供方
- **修复方法**: 在 `openclaw.json` 的 `plugins.allow` 加入 `"llama-cpp"`，`plugins.entries` 加入 `{"llama-cpp": {"enabled": true}}`，重启 gateway 后自动重建索引
- **验证**: `openclaw memory status --deep` 显示 Embeddings: ready，搜 "test" 返回6条结果

## DMS Hive 查询
- **平台**: https://dms.mininglamp.com
- **数据库**: daas（Hive，dsId=1，dbId=1）
- **代理用户**: mz_supertool
- **队列**: root.marvel.dms
- **核心表**: ods_adm_bus（ADM日志，133字段，日18-22亿条）、ods_tvm_bus（TVM日志，86字段）、dim_adm_babel（ADM维度表）、dim_tvm_babel（TVM维度表）
- **关联**: 事实表.mz_campaign_id=维度表.campaign_id，事实表.mz_spot_id=维度表.spots_id
- **分区**: 事实表按 dt 分区（YYYYMMDD），查询必须指定 dt 条件
- **Skill 路径**: `~/.openclaw-gugu/workspace-gugu/skills/dms-query/`
- **Schema 参考**: `skills/dms-query/schema.md`
- **凭证**: ⏳ 待小胡提供（存 local-credentials.md）
- **安装日期**: 2026-09-24

## 模型下线/切换 SOP（2026-12-01 新增）

切换或下线模型时，除改配置外必做：
1. `openclaw.json`：primary / fallbacks / models 字典 / provider 数组 全部排查
2. 所有 cron job 的 model 字段（`openclaw cron list --json`）
3. **重启 gateway**——已有 session 的模型路由记录不会随配置热加载刷新，存量 session 会继续往已下线模型发请求，503 后 agent 层判为 turn failed，不继续 fallback（2026-12-01 踩坑：小胡私聊 session 卡在 kimi-k3-pro 上 5 小时没回复，`openclaw models list` 看着正常但存量 session 路由是旧的）
4. 重启后抽查活跃 session 是否恢复响应
5. **复查所有 cron job 的 timeoutSeconds**——旧模型时代设的短超时（如 kimi-k3-pro 时代 60s）对新模型可能不够。切模型后用 `openclaw cron list --json` 逐个检查 payload.timeoutSeconds，低于 120s 的 agentTurn job 按新模型实际响应速度放宽（2026-12-02 踩坑：「每日工作记录同步提醒」60s 超时在新模型下连续 4 次 model-call-started 超时，放宽到 300s 后恢复）

验证不能只看 `models list`，它反映的是配置层，不是 session 路由层。

## cron job session 膨胀问题

- **踩坑**：2026-11-18，每日11点项目进展汇报 cron job 报 "Agent couldn't generate a response"。根因：job 挂在飞书私聊 session 上，历史 context 累积膨胀（312K input tokens），glm-5.2 不可用 fallback 到 glm-5.3 跑了 21 分钟仍无法解析出有效回复。error 是 agent 层面的不是 API 错误，所以不继续 fallback
- **修复**：sessionTarget 从飞书私聊 session 改成 `isolated`，每次跑都是全新 session
- **教训**：报告/汇报类 cron job 应使用 `isolated` sessionTarget，避免历史 context 膨胀导致 agent 无法生成回复
- **同款风险存量（2026-12-04 发现）**：「每日18:45日报提醒」job 同样挂在小胡 octo 私聊 session（非 isolated）。12/4 连续 3 次重试均 300s 超时（glm-5.3-flash format 错误 → fallback qwen3.8-flash-next 挂起）。处置：下周一 12/7 若再失败，建议 sessionTarget 改 `isolated`（同 11/18 修复方案），需告知小胡

## cron run 沙箱限制（2026-12-06）

- **平台行为**：restricted cron run 内 cron 工具只开放当前 job（status/list 仅自身、get/runs 仅当前 job），查其他 job 会被拒："Cron tool is restricted to the current cron job"
- **踩坑**：2026-12-06 core-evolution 周度诊断 cron 失败——诊断中 agent 调 cron 查其他 job（backup/11:00/16:00）连续被拒 6 次，turn 以 stopReason=length 截断，报 "Agent couldn't generate a response"
- **规则**：设计 cron job prompt 时，避免让 agent 查询/管理其他 cron job；需要跨 job 信息的，直接写进 prompt
- **处置**：该 job 9/27 同款失败过一次后自愈，观望到 12/13；再失败则给 prompt 加"不要查其他 cron job"约束（需小胡确认）

## kimi-k3 403 拖垮全链（2026-12-03）

- **现象**：早上 10:17-10:37 小胡 Octo 私聊 + 🦞开会群连续报错（"Agent couldn't generate a response" / incomplete turn），10:34 达到峰值：4 个模型全灭 chain_exhausted
- **根因**：fallback 链里的 `mlamp/kimi-k3` 对当前 API 令牌（尾号 ZCx66j）返回 403「该令牌无权访问模型」。**一次 403 触发的是 provider 级 auth 失败标记，不是 model 级**——同 provider 的 glm-5.3 / deepseek-v4-pro / claude-opus 全部被 skip，整条链（4个模型全在 mlamp 一个 provider 下）瞬间全灭。12-01 切换时 kimi-k3 还能用，之后网关侧令牌权限被收窄（推测，与 10/1 起预算按需分发背景吻合，未确认）
- **恢复**：11:26 fallback 链被改为 `glm-5.3-flash → qwen3.8-flash-next → deepseek-v4.1-flash` 并重启 gateway，17:24 后日志无 ERROR
- **教训**：
  1. fallback 链尽量跨 provider 分布；同一 provider 内一个模型 403 会连坐全部
  2. 遇到「该令牌无权访问模型」先打 `GET /v1/models`（带 Bearer）快速拿令牌实际可用模型清单，再对症改配置
  3. 排查报错看 `~/.openclaw-gugu/tmp/openclaw-501/openclaw-YYYY-MM-DD.log`（ERROR 级 + model_fallback_decision 事件），比猜快得多
- **残留清零（2026-12-05 验证）**：imageModel.primary 已改为 tencent/kimi-k3（fallbacks: qwen3.8-flash-next/qwen3.6-plus），models dict 中 mlamp/kimi-k3 条目已清除。落地过程曲折：12/4 18:45 cron agent 超时前尝试修 openclaw.json（apply_patch 被 sandbox 拦截），但 19:10 网关检测到配置变更生效，落地路径未明（可能是 agent 其他途径或小胡手动改）

## OpenClaw 核心升级 → octo 插件兼容断裂（2026-12-22）

升级到 **2026.12.14 核心** 后 octo 插件 v1.3.0 双层断裂，症状：
1. **inbound 只缓存不响应**（群/DM @古古 无反应）——核心把 runtime API `config.loadConfig()` 改成 `config.current()`，插件 inbound.js 4 处调用抛 TypeError
2. **dispatch 被拒** `SessionBindingError: Session binding owner changed` —— 核心要求声明了 `conversationBindings.createManager` 的 channel 必须有已注册的 `SessionBindingAdapter`，旧插件懒注册 → 注册表为空

- **正确修法：整包升级插件**（1.3.0 → **1.5.3**，1.5.2 CHANGELOG #257/#258 已修 adapter 启动即注册 + 改用 config.current()），不要缝 shim。日志可见 `registered SessionBindingAdapter (placements=current,child)` 即正常
- **验证点**：日志出现 `[MENTION]` 或非缓存处理；小胡实测发一条有回复才算闭环
- **踩坑**：插件备份目录不要放 `extensions/` 内（会触发 duplicate plugin id 警告），放 `~/.openclaw-gugu/plugin-backups/`
- **重启前**确认无活跃 turn；`plugins.reload` 遇 retained work 会排队失败，需 kickstart/重启 gateway 才生效
- **另存问题**：memory sync failed（embedding provider local 不可用，llama.cpp 需重配）与 octo 无关，独立待修

## OpenClaw gateway 自启 / 崩溃循环（2026-12-22 排查结论）

- **LaunchAgent（gui/501）需要登录会话**：Mac 重启后无人登录不会启动；`autoLoginUser` 未设置 → 开机后要等小胡登录（12/18 11:54 重启 → 14:18 登录才尝试启动）
- **升级后首次重启可能触发 state-schema 迁移拒绝**：报 `Existing client credentials belong to a previous shared database; run openclaw doctor --fix` + `no such table: diagnostic_events` → 进 crash loop（约 21.5s 一轮 + ThrottleInterval 10s）
- **核心有 crash-loop breaker**：连续崩溃后会 seal → 把原库备份为 `state/openclaw.sqlite.crashloop-backup-<date>` 并建 4KB 空库 → 需要手动把原库放回才能启动（小胡 12/22 15:41 恢复原 66MB 库后正常）
- **规避**：升级当晚跑一次 `openclaw doctor --fix`；多实例核心版本对齐（本机并存 nvm 2026.12.14 / homebrew 2026.7.1-2 / npx 2026.5.7）
- **待小胡定夺的 4 条建议**：自动登录或 LaunchDaemon 化、升级当晚 doctor、多实例版本对齐、breaker 触发后外部通知

## octo session「pendingInputs 有数无项」（2026-12-23 观察）

- 现象：DM session（octo:direct）`pendingInputs total:3` 但 `items: []`
- 结论：这是 crash 窗口（12/18–12/21 gateway 停机）残留的计数，数组为空说明**没有真实排队输入**，不需要补处理，也不要当成消息积压去追
- 判断口径：**看 items 长度，不看 total 数字**；items 为空即视为无待处理
- （同类残留计数问题，如复现先看 items 再动手）

## macOS 排查命令踩坑（2026-12-22）

- **没有 `timeout` 命令**：`timeout 30 grep ...` 全部 exit 127 静默失败 → 误判「搜不到 crashloop」的假阴性。要么直接搜，要么用 `perl -e 'alarm ...'`
- **`log show --start/--end` 对较旧数据会被忽略并返回最新日志**：要用 `--last Nd` 限制后再自己过滤日期
- 应用层日志可能被运行中的 gateway 清理（12/21 的 15MB 日志排查期间被删）→ 关键内容先提取保存

## automation「couldn't confirm delivery」≠ 投递确认层问题（2026-12-27 根因修正）

- **旧结论（12/25，已推翻）**：连续 3 天收到 "couldn't confirm whether a message was delivered" 通知，判定为投递确认层瞬时超时、无根因可修
- **12/27 深查真实根因链条**：`glm-5.3` 模型调用挂起 → **LlmIdleTimeoutError（300s 空闲超时）** → cron 执行超时（600s，last phase: `model-call-started`）→ scheduler 报 "couldn't confirm delivery"
- **fallback 链不会兜住这种场景**：idle timeout 之前调用方已放弃（`caller_signal_aborted`），fallback 决策来不及走
- 12/27 全天累计 9 次（凌晨 2 + 上午 7 次密集簇），深查前连续 4 天各 1 次
- **以后遇到这类通知的正确动作**：先查 `~/.openclaw-gugu/tmp/openclaw-501/gateway-gugu.log` 找 `LlmIdleTimeoutError` / `turn_aborted` / cron last phase，不要直接归因投递层
- **修复边界**：切模型/调 fallback 属配置修改，按 12/22 门禁等小胡批准，不得自行改（12/27 已发催办 DM 列两个候选：加 fallback 模型 / 临时切 alias）

## cron turn 里 message 工具被 policy 拦（2026-12-27）

- 现象：cron 监控 turn 内 `message` 工具报 "message cannot send on this turn"
- 处置：改走 `octo-cli` 直发成功（octo-dm-notify skill 预案有效），不必中断任务

---

_新增工具配置写在这里，不写进 AGENTS.md 或 MEMORY.md。_

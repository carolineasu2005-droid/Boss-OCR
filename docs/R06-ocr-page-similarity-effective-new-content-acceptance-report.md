# R06 OCR 页面相似度与有效新增量 — Change 7 独立最终验收

## 1. R06 automated acceptance

**R06 automated final acceptance: BLOCKED.**

本轮从 corrective 后的提交重新执行了回归、三项 benchmark、编译、依赖
检查、R06 fail-open 注入及 Store 生命周期审计。最后一项确认了新的生产
缺陷；按 Change 7 停止条件，本报告不实施修复，也不作 PASS 宣告。

## 2. Git 基线与范围

- branch: `main...origin/main [ahead 7]`
- HEAD: `a9674d847ff3bc58cd18d59a7bee15c1a63e44e3`
  (`fix(ocr): fail open on R06 summary finalization`)
- R05 implementation: `f02209c`; R05 stability corrective: `ac3d7d4`.
- R05 waiver: `c5ac8dc`（已 Git 跟踪）。
- R06 Changes 2--5: `0e0deca`; Change 6: `ce33f34`; summary corrective:
  `406f315` / `a9674d8`。
- 初始无 tracked diff，`git diff --check` 通过。既有未跟踪文件为
  `README.md`、`docs/project-review.zip`、`venv-packages-before-reinstall.txt`；
  均未修改，后两者未读取。

本验收未修改生产代码、Schema、配置、算法、阈值、默认模式、依赖、构建、
workflow 或真实数据。仅重写本验收报告。

## 3. R05 prerequisite 与生产状态

| 项目 | 状态 |
| --- | --- |
| R05 formal final Acceptance | **BLOCKED**；历史严格门槛仍为 `8x64_unique_pure p95=22.0040 ms`，gate 20 ms。 |
| R05 prerequisite | **Satisfied through maintainer waiver**，仅限 synthetic R06 集成前置。 |
| R05/R06 默认 | 均为 `disabled`。 |
| Production activation | **NOT APPROVED**。 |

本报告不将 R05 记为 formal PASS，也不声称真实页面或生产 record 已验证。

## 4. 已修复的 summary-finalize corrective 复验

`a9674d8` 的 Builder 外层 `try/finally`、纯 count fallback 和固定脱敏日志
均经代码审计和合成注入复验：

- `recompute_similarity_summary()` 异常不再传播；primary 函数只调用一次。
- fallback 与正常 `recompute_similarity_summary(document.screens)` 逐字段相等。
- R03/R04/R05 投影及每个 screen 的 `similarity_result` 保持不变。
- 成功、summary 异常、及 `CandidateOcrDocument` 构造异常后，screens、R05
  aggregator、R06 evaluator 均释放；构造异常仍按既有合同传播。
- A 候选人 summary 注入异常后，真实主循环的合成两候选人路径仍处理 B：
  `views=[0,1]`、保存两个 sequence `1,2`、返回码 0。
- 日志是固定、无异常正文的
  `event=r06_candidate_summary_failed warning_code=evaluation_failed`。该事件是
  candidate-level operational log，不写入 screen result；候选人持久化 summary
  仍是 screen-result-only 纯重算，未错误计入 `evaluation_failed`。

## 5. 新生产缺陷：Store digest 验证失败不释放

`JsonlOcrRecordStore.save_candidate()` 在 digest 验证失败时（
`ocr_store.py:559`）由 `except` 直接 `return False`（:561），而 digest 的
释放循环只位于之后的成功验证路径（:573）。因此候选人内嵌 screen 与已写
`screens.jsonl` 不一致时，已缓存的 screen digest 永久保留在 Store 中。

最小合成复现使用临时目录：先保存合法 record-mode screen，再只更改 candidate
内嵌 screen 的 `captured_at`，使其仍是合法 screen 但 JSON digest 不同，然后
调用 `save_candidate()`。结果为：

```text
screen_saved=True
candidate_saved=False
digests_after_validation_failure=1
retained_ids=('audit-store-screen',)
```

这违反 TID/Change 7 的 Store digest “保留、验证后立即释放”生命周期，并会在
持续发生 candidate validation failure 时按 screen 数累积内存。该失败没有写入
candidate JSONL，但 Store 对象仍保留该 digest；R06 自动验收因此 BLOCKED。

## 6. 设计边界、Schema、reference

在停止前的只读审计确认：R03 persisted exact hash 仍是唯一 exact 权威；R06
没有第二 normalizer、R05 diff 或 screen model；nested `similarity_result` 是
权威，旧顶层仅兼容投影；reference 按 run/candidate/index/显式 link 解析，
不依赖 JSONL 或容器顺序。Schema 1.0--1.3、additive field、identity、null/false/0、
projection 和 summary 会计的既有模型/Replay 回归均通过。

## 7. 主相似度、SimHash、accounting、effective-new 与 class

已审计/回归的实现仍使用 `(2,3,4)` multiset Dice 和 0.20/0.30/0.50 可用权重
归一化；64-bit SHA-256 前 8 bytes big-endian SimHash；100001 在 Counter 前拒绝；
无 Python `hash()`。R05 三分仍是 count 权威，三个 ratio 同分母，uncertain
保守，split/merge 仍由 R05 独占且 r06-v1 不输出 `split_merge_artifact`。短文本
保护、无 UI 文案黑名单、及中性 class 优先级均由现有 synthetic 回归覆盖。

## 8. Builder、Store/JSONL、Replay、Sidecar

Builder 的 R05 后单次 evaluator 接入、normal summary 纯重算、screen/candidate
JSON 等价和 manifest identity 均在目标 578 项及全量 681 项回归中通过。Replay
1.3/disabled/legacy 及 strict/tolerant、Sidecar exclusive create/排序/override/
source 不改写的既有 synthetic 回归通过。

额外注入证明 reference、n-gram、SimHash、accounting、effective-new 任一异常均
只调用一次并投影固定 `evaluation_failed`，保留 R05 `completed`，finalize 后释放
上下文。Replay 注入严格模式返回脱敏 `OcrReplayError`，tolerant 返回结构化
`RuntimeError` issue；Sidecar tolerant 只写 manifest 行且 source run hash 不变。
但 Store validation-failure digest release 如第 5 节失败，不能通过本节验收。

## 9. Fail-open、页面行为与 determinism

summary、evaluator 子阶段、Store、Replay、Sidecar 注入均使用 temporary/synthetic
fixture。summary fail-open 不触发 OCR、截图、等待、滚动、点击、refresh、next、
规则、收藏、转发、ESC 或 timer 的额外调用；原 stage0/simple_brush spy 回归也
通过。静态搜索确认 R06 字段只进入 Builder/Store/Replay/sidecar 持久化和派生，
未进入滚动、停止、切换、收藏、转发或规则控制流。

确定性、candidate-local bounded context、online/Replay equality、以及正常
reference/context release 均通过；第 5 节的 Store failure release 不通过。

## 10. 性能与全量验证

| 验证 | 本轮结果 |
| --- | --- |
| 指定十模块 unittest | 578 passed |
| `unittest discover -s tests -q` | 681 passed |
| R04 benchmark | PASS，所有行 deterministic |
| R05 benchmark | `required_performance_gates_pass=true`；本轮 8x64 p95 16.4968 ms，无新的非豁免失败 |
| R06 20k gates | exact 7.5304 ms、50% changed 10.6242 ms、repeated 6.5638 ms，均 <=15 ms |
| R06 8-screen | 15.1800 ms，<=100 ms |
| R06 peak | 最大 592.38 KiB，<=16 MiB |
| 组合路径 p95 | R05-only 3.0546、R06-only 3.7250、R05+R06 7.0355、Replay 4.1356、Sidecar 18.8043 ms；均为观测值，无自创新 gate |
| compileall / pip check / diff check | PASS / `No broken requirements found` / PASS |

R06 benchmark 清楚区分其 synthetic integration fixture 与 R05 正式
`8x64_unique_pure` fixture；未将组合数值当作 R05 formal PASS。

## 11. 隐私与平台

所有新注入使用合成 OCR 文本和 `TemporaryDirectory`。仅在开始和结束读取了
`logs/simple_brush.log` 与 `data/ocr_runs` 的 filename、size、mtime、SHA-256/
inventory；前后完全一致：log 为 7,372,745 bytes，SHA-256
`1BE253B07B246AA1B9F3F207F5C22876FA8116A13DA13959221ECCC2AC62AF96`，四个 run
文件仍为 0 bytes 且 SHA-256 为 empty digest。

- Windows 真实 BOSS 页面：**NOT RUN**。
- 真实候选人数据：**NOT USED**。
- macOS GUI/browser/package：**NOT RUN**。

## 12. Corrective、R07 与 production record

必须另开 Corrective：在 `save_candidate()` 的 validation-failure 路径也释放该
candidate 所属的 `_saved_screen_digests`，并补充合成回归，证明 validation failure、
append failure、success 三条路径均不保留 digest，同时不得放宽 JSONL 一致性验证。
不得在本验收中修复。

R07 **不放行**，R05/R06 production record **NOT APPROVED**。待该独立
Corrective 完成并提交后，必须重新从头执行独立 Change 7 验收。

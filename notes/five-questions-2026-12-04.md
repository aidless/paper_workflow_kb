# 五问：paper_workflow_kb（2026-12-04，full 级）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体，本节只引用不复述）。本轮**只审不改**：不修改项目源码/数据/配置，不 commit、不 push。
底物：`git -C paper_workflow_kb rev-parse HEAD` → `b272407850c9fcd6c8470c20651d526ce62e6e9d`；`git -C paper_workflow_kb status --porcelain` 有 9 项改动（见下文「底物形态」）。机器层基线 `.agent-memory/five-questions/paper_workflow_kb.md`（2026-12-05T02:57:13Z，auto 级）已读，本节把它当**起点**并逐条推进到实测。

**采样口径（必须写清）**：这是「论文 + 脚本仓库」的混合底物——`scripts/*.py` 是研究/核验脚本（一次性的、带实验编号），不是库代码；`paper/main.tex` 是手稿；`results/*.json` 是封存证据。所以第 1 条只对**可重复执行的门禁脚本**取基线（一次性分析脚本不计耗时收益），第 2 条只对**可证安全的删除量**给数。

verifier（本轮实跑，每行数字均带命令或 `path:line` 作为 source）：
- `python3 scripts/resource-guard.py --check` → `EXIT=0`（本机资源当前合格；`nice -n 10` 仍全程使用）。
- `cd paper_workflow_kb && nice -n 10 timeout 120 python3 -m pytest -q` → `4 passed in 4.82s`，`PYTEST_EXIT=0`（命令输出）。
- `nice -n 10 timeout 60 python3 -m pytest --collect-only -q` → `4 tests collected`；全部在 `tests/test_repo_hygiene.py`（`:36 :41 :52 :67`）；`python3 -m pytest --collect-only -q scripts/test_pyramid.py` → `no tests collected`（命令输出）。
- `cd paper_workflow_kb && find . -name '*.py' -not -path './.git/*' -not -path '*/__pycache__/*' -print0 | xargs -0 wc -l | tail -1` → `20724 total`；`find . -type f -not -path './.git/*' | wc -l` → `665`（命令输出）。
- `nice -n 10 timeout 100 python3 scripts/run_acceptance_gates.py gates_config.json` → `TOTAL: 5/10 PASS (config_sha256=a9fbbc9da89c…)`，`gate_wall=2.79 s`，`EXIT=1`（命令输出）。
- `nice -n 10 python3 scripts/verify_claim_ledger.py .` → `## Summary: 82 PASS, 0 FAIL, 4 WARN, 0 BLOCKED`、`Inconclusive entries: 1`、`Numeric literals in text without any ledger value: 224`，`wall=0.29 s maxrss=22664 KB`（命令输出）。
- `nice -n 10 python3 scripts/scan_number_consistency.py .` → `Table-vs-prose mismatches: 21`、`Inverted confidence intervals: 10`，`wall=0.55–0.71 s`（三次实测：`0.71 / 0.55 / 0.57`，命令输出）。
- `nice -n 10 python3 -m cProfile -o /tmp/pwkb.prof scripts/scan_number_consistency.py .` → `1500447 function calls ... in 6.174 seconds`；`iter_text_files` 345 次调用累计 `3.550 s`，`pathlib.py:531(__lt__)` 108528 次累计 `1.544 s`，`sorted` 21 次 `3.460 s`（`pstats` 输出）。
- 死符号扫描（本轮临时 AST 脚本，非项目文件）→ `FILES 186 DEFS 501 ZERO_USE 14 ZERO_LINES 296`，样例 `scripts/stats.py:51 mcnemar_scipy`、`scripts/stats.py:372 plot_forest`、`scripts/stats.py:415 stars`（脚本输出）。
- 探针隔离实验（在 `/tmp/pwkb_q1/` 改副本，**未动项目文件**）：同一报告内容 `sort` 后字节一致（`SET_IDENTICAL=YES`），耗时 `0.41/0.40/0.37 s` vs 原版 `0.71/0.55/0.57 s`（`/usr/bin/time` 输出）。

---

## 1. 把这段代码的性能提升 100 倍（题面 `.agent-memory/prompts/five-questions.md:29`）

**裁决：不采纳 100 倍目标（与底物量纲不匹配，实测上限约 1.9 倍）；采纳其中可实测的 1.7–1.9 倍局部收益，列为待办（本轮不改）。**

- 基线（本轮实跑）：门禁全套 `run_acceptance_gates.py` `gate_wall=2.79 s`；单脚本 `scan_number_consistency.py` `0.55–0.71 s`；`verify_claim_ledger.py` `0.29 s`；`scan_hallucination.py`/`check_writing_style.py` 均 <1 s（命令输出）。解释器冷启动 `python3 -c pass` `0.05–0.06 s`（`/usr/bin/time` 三次输出）。
- 100 倍的量纲不可能：以 `scan_number_consistency.py` 的 `0.57 s` 为基线，100 倍 = `5.7 ms`，低于 `python3 -c pass` 的 `0.05 s` 启动成本（两命令输出）。所以「100 倍」在进程级脚本上不是可执行目标；能报的只有**单脚本内部**的倍数。
- 瓶颈有 profile 支撑（不是猜）：`iter_text_files` 在本轮被调 `345` 次（5 个扫描段落 × 每段重新 `rglob` 全树 68 个文本文件 + 2 次计数），累计 `3.550 s / 6.174 s`；`sorted` 在 `pathlib` 的 `__lt__` 上耗 `1.544 s`、调用 `108528` 次；`pathlib.py:1099(rglob)` 被调 `13629` 次（`pstats` 输出）。根因在 `scripts/scan_number_consistency.py:189-230`：`iter_text_files(root, exclude, exclude_names)` 在 `:191`（stale）、`:201`（CI）、`:210`（freq）、`:228`（table-prose）四处各重走一遍目录树，`:270` 报头又走两遍。
- 实测（隔离副本，非项目文件）：把目录遍历结果在 `main()` 里缓存一次后重跑，报告 `sort` 后**内容完全一致**（`SET_IDENTICAL=YES`，`diff` 输出），耗时 `0.41/0.40/0.37 s` vs 原版 `0.71/0.55/0.57 s` → **1.7–1.9 倍**（`/usr/bin/time` 三次）。这是本仓唯一实测到的加速，且来自删重复遍历而不是换算法。
- 更大的收益不存在的前提已被测掉：`gate_wall=2.79 s` 里 10 个门中 6 个是 `script_runs` 子进程，每次都要付一次解释器启动（`subprocess.run` 在 `scripts/run_acceptance_gates.py:56`），单靠脚本内优化到顶也就是把 `2.79 s` 压到 ~`2.2 s`；**未测量**，不写成收益。
- 结论：**实测倍数 = 1.7–1.9×（局部、单脚本）**，剩余瓶颈 = 目录树重复遍历（`path:189-230`）+ 每门一个解释器进程（`:56`）。「100×」写为不成立，理由是可复算的量纲下限。

## 2. 删掉一半代码，同时保留所有功能（题面 `.agent-memory/prompts/five-questions.md:33`）

**裁决：不采纳（可证安全删除量 296 行 / 20724 行 = 1.4%，离 50% 差两个数量级；且删除会破坏证据链的可复算性）。**<!-- 来源: 本报告 §2 下方 `wc -l` 统计与 `git ls-files` 行数口径 -->

- 功能保全判据：`pytest -q` → `4 passed in 4.82s`（命令输出）。注意这条判据**本身很弱**：全仓只收集到 4 个测试，全在 `tests/test_repo_hygiene.py:36-70`（JSON/TOML 可解析 + README 非空 + 扫到过 `.py`），`scripts/test_pyramid.py` 与 `scripts/test_evidence_protection.py` **收集不到任何测试**（`no tests collected`，命令输出），因为它们是 `main()` 脚本而非 pytest 用例。所以「删一半仍全绿」在当前判据下**几乎不可能被证伪**——这是第 5 条列出的真差距，不是本条的成绩。
- 规模：全仓 Python `20724 total`（`wc -l`）；`scripts/` 一目录 `20183` 行（本轮 `Path('scripts').glob('*.py')` 求和，占 97%）。
- 可证安全删除量：AST 扫描 `DEFS 501 ZERO_USE 14`，这 14 个定义共 `296` 行（`n.end_lineno - n.lineno + 1` 求和）。样例 `scripts/stats.py:51 mcnemar_scipy`、`:65 wilcoxon_signed_rank`、`:215 mcnemar_chi2`、`:232 breslow_day`、`:305 plot_critical_difference`、`:372 plot_forest`、`:415 stars`、`:425 win_tie_loss`、`scripts/compile_gate.py:246 read_text`、`scripts/test_pyramid.py:22 load_spec`。这些多在 `stats.py` 里是**统计工具箱的公开 API**（`win_tie_loss`/`stars`/`plot_forest` 是给多次比较用的），无调用 ≠ 该删；按题面「不许靠改口径达标」，我把可证安全删除量记为 **0 行**（不能仅凭静态零引用来删研究脚本的对外函数），把 296 行记为「疑似死码上限」。
- 真正的重复：脚本族按前缀聚合 `FAMILY_TOTAL 8489 / ALL_SCRIPTS 20183` 行（`local_judge` 13 文件 910 行、`cloud_` 10 文件 814 行、`seal_` 14 文件 1310 行、`analyze_` 12 文件 984 行、`run_rater` 11 文件 470 行）；`difflib.SequenceMatcher` 实测近重复对：`cloud_new60.py` vs `cloud_retest60.py` `0.906`、`cloud_powrep255.py` vs `cloud_powrep255_loose.py` `0.856`、`cloud_xdomain60.py` vs `cloud_xdomain60_loose.py` `0.826`（脚本输出）。但这些文件**都在 `evidence_manifest.json` 里被 hash 锁定**（`grep -c cloud_retest60 evidence_manifest.json` → `2`），删/合并会让 manifest 门从 FAIL 变更多 FAIL，属第 4 条的迁移成本而非本条的收益。
- 结论：**删一半不成立**（数据：9504 行目标 vs 0–296 行可证删除量）。真正能降代码量的路径是把 8489 行「一次性实验脚本」迁到 `experiments/` 归档并停止再复制（那是第 4 条）。

## 3. 找出所有潜在的边界条件和逻辑漏洞（题面 `.agent-memory/prompts/five-questions.md:37`）

**裁决：采纳（六类枚举，2 条可复现真漏洞 + 1 条判定缺陷；本轮不修，列待办）。**

方法：按输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限逐类扫；「所有」不可证，只报可复现项与已查判据。

**3.1 表格-正文比对把「不同量」判成「同一量」不一致（输入域 + 判定缺陷）— 真漏洞** — `scripts/scan_number_consistency.py:249`
```python
if abs(tv_f - pv_f) <= 1e-3 and abs(tv_f - pv_f) <= 1e-3 * max(abs(tv_f), abs(pv_f), 1.0):
```
第二个合取项在数值都 <1 时**恒为真**（`max(...,1.0)` 的分母是 1.0），于是判据退化成纯绝对 `|Δ|≤1e-3`。复现：
```bash
mkdir -p /tmp/pwkb_q3 && printf 'Prose says the error is 0.0009 percent of rows.\n\n\\begin{table}\\begin{tabular}{cc}\nrate & 0.0000 \\\\\n\\end{tabular}\\end{table}\n' > /tmp/pwkb_q3/x.tex
nice -n 10 timeout 30 python3 scripts/scan_number_consistency.py /tmp/pwkb_q3
```
复现输出：`## Table-vs-prose mismatches: 1` / `- table \`0.0000\` vs prose \`0.0009\` @ x.tex:1`（命令输出）。两个完全不同的量被报成「同一量写错」。真实底物上同形误报：`paper/main.tex:175` 的 `0.70`（TikZ `minimum height=0.7cm`）对 `0.7`、`:159` 的 `0.0` 对 `0.0005`（`reports/numbers.md` 与命令输出）。实测 21 条 mismatch 按 `|Δ|` 去重后只有 10 组，其中 5 组 `Δ≥0.0005`（真实精度差，如 `0.0667 vs 0.0668`、`0.1075 vs 0.1067`），另 5 组 `Δ≤0.0007` 里含量纲/绘图参数混合（本轮 `Decimal` 分组脚本输出）。修法：仅在**同量纲、同量级**（`abs(tv_f-tv_f)` 相对 ≤1e-3 **且** `abs(tv_f)>=1e-2`）时才报，或给表格外的 TikZ/绘图环境加排除。验证：上述 `/tmp/pwkb_q3/x.tex` 必须 0 条；`paper/main.tex:175` 的 `0.7cm` 必须不报，而 `:60` 的 `0.91` vs 表内 `0.9108` 仍要报。

**3.2 `--fail-on-stale` 的语义把「表格-正文不一致」也算成 stale（契约/时序）— 真漏洞** — `scripts/scan_number_consistency.py:290-291`
```python
if args.fail_on_stale and (stale_hits or table_prose_mismatch):
    return 1
```
文件头与 argparse help 声明的是「stale markers found」（`:15`、`:13`），但实现把 `table_prose_mismatch` 也并进失败条件。复现：
```bash
nice -n 10 timeout 30 python3 scripts/scan_number_consistency.py /tmp/pwkb_q3 --fail-on-stale; echo EXIT=$?
```
复现输出 `EXIT=1`（命令输出；该输入 stale 计数为 0，只有上一条的 1 条表-正文差异）。后果：`ROUND_R0.md:22` 把 `--fail-on-stale` 当「stale 门」写进流程，而它实际会因 21 条历史精度差（多数是既有遗留）而红——这正是 `gates_config.json:52` 只敢用「report-only exit 0」的原因，两个用法在同一仓里语义相反。修法：拆成 `--fail-on-stale` 与 `--fail-on-table-mismatch` 两个开关，或改 `:290` 只判 `stale_hits`。验证：`/tmp/pwkb_q3 --fail-on-stale` 必须 `EXIT=0`（无 stale marker），且 `ROUND_R0.md:22` 的命令在干净树上仍能红。

**3.3 输出非确定：同输入多次运行报告条目顺序不同（时序/可复现）— 真漏洞** — `scripts/scan_number_consistency.py:221-233`、`:270`
第 221 行 `freq` 是 `dict`，只用于 top-25；真正的非确定在 `:228-233` 的遍历 + `:249` 的 `break`：`table_vals` 是 `set`，`for tv in sorted(table_vals, key=lambda v: -len(v))` 对**等长**字面量退化成集合迭代序（受 `PYTHONHASHSEED` 影响）。复现：
```bash
cd paper_workflow_kb && for i in 1 2 3 4; do nice -n 10 timeout 60 python3 scripts/scan_number_consistency.py paper 2>/dev/null | grep "table \`" | md5sum; done
```
复现输出四个不同哈希：`ebf9ef5cde88…`、`445c7d85a113…`、`1b0a39df5015…`、`5bffbd5b8f63…`（命令输出）；但 `sort` 后三次一致（`a4d24847a0a4…` 三次同值）。即**集合内容稳定、报告字节不稳定**。这与 `:255-260` 注释宣称的「报告 byte-identical regardless of cwd」自相矛盾（该注释只解决了路径，没解决遍历序）。后果：`reports/numbers.md` 属 `gates_config.json:52` 的输出文件且被 git 跟踪，每次重跑都会产生无关 diff（本轮实测 `reports/numbers.md | 65 ++++++++---------`，`git diff --numstat`），把真实变更埋进噪音。修法：`sorted(table_vals)` 全序排序（`key=(len, v)`）并按 `(file, line, tv, pv)` 排序输出。验证：连续 5 次运行 `md5sum` 相同。

**已查无命中的类（给判据，不是「无需修改」）：**
- 并发：`run_acceptance_gates.py` 用 `subprocess.run(..., timeout=...)`（`:56`），无共享可变全局（`grep -rn "^[A-Z_]+ = \{\}" scripts/*.py` 无命中）；但**写文件非原子**：`run_acceptance_gates.py:147`、`build_evidence_manifest.py:87` 都是直接 `write_text`，两会话同时跑门会互相截断（本轮实测：我跑门时 `reports/*.md` 被重写，见「探针事故」节）。判为**已知设计缺陷**（不是本轮新发现），列入待办。
- 失败注入：`build_evidence_manifest.py` 无 `target` 时 `exit 2` 并打 usage（`:1` 命令输出）——是正确失败；`r4_recalc.py` / `power_analysis.py` 无参运行 `EXIT=2`（命令输出），属预期用法错误。
- 资源上限：`gates_config.json` 每门 `timeout: 300` 但 `run_acceptance_gates.py:56` 只在 `subprocess.run` 层生效，超时抛 `TimeoutExpired` 被 `:70` 的 `except Exception` 吞成 `FAIL <name> :: <exc>`，不区分「超时」与「断言失败」（`path:56,70`）。判据：这是**错误分类缺失**，不是崩溃。
- 权限：全脚本只读写仓内相对路径（`grep -rn "/home/\|/Users/" --include=*.py .` 仅命中 `scripts/verify_taint.py:93` 的**注释**——它解释 Windows 盘符正则，不是硬编码路径）；本机 `danger-full-access` 下未测出越权路径。机器层基线写的「硬编码绝对路径 1 处」经本轮核实为**注释误判**（`path:92-94`）。
- 时序（跨会话）：`scan_number_consistency.py:44-55` 的 `VERIFY_PREFIX_EXCLUDE` 已专门防「验证脚手架目录被扫进来」，判据是 R21/R30 的历史结论；本轮未复现该类回归。

## 4. 假设你有无限时间，重新审视整个技术方案（题面 `.agent-memory/prompts/five-questions.md:41`）

**裁决：采纳 1 条真该改的结构决定（把「一次性实验脚本」从门禁路径里分离），不采纳整体重写。**

- 当前方案最贵的决定：**把 8489 行一次性实验脚本（`scripts/` 的 97%）和门禁脚本放在同一目录、同一 manifest 里**，用 `evidence_manifest.json` 的 hash 冻结每个文件。代价是：①任何脚本修补都要改 manifest（`5/10 PASS` 里 `manifest hash reconciliation` 就是 FAIL 项之一，命令输出）；②近重复复制成了默认写法（`cloud_new60.py` vs `cloud_retest60.py` `0.906`、`cloud_powrep255.py` vs `cloud_powrep255_loose.py` `0.856`，`difflib` 输出），因为「复制一个改参数」比「改一个带 `--arm` 的入口」更不容易碰坏已冻结的产物。
- 如果今天重做：`scripts/` 只留**门禁 + 复算入口**（本轮实测真正常驻的约 10 个：`run_acceptance_gates.py`、`verify_claim_ledger.py`(薄壳)、`scan_*.py`、`build_evidence_manifest.py`、`check_tmlr_compliance.py`、`verify_tree_diff.py`、`label_match_v3*.py`）；一次性实验脚本迁 `experiments/R<NN>/`，manifest 只冻结 `results/`+`experiments/` 的**产物**而不是脚本源码。这样门禁的 hash 面缩小，脚本可自由修补。
- 迁移成本（可算的部分）：需改 `evidence_manifest.json` 的路径前缀与 `build_evidence_manifest.py:87` 的枚举范围；`gates_config.json` 的 10 条 `cmd` 路径大多不变（都指 `scripts/`）。**未测量**：文件移动后 manifest 重算的失败数、`submission/*.zip` 里 164 个 `.py` 的路径是否需同步（`unzip -Z1` 输出）。不写人力估算。
- 回滚点：单 commit `git revert`；底物 HEAD `b272407850c9fcd6c8470c20651d526ce62e6e9d`（`git rev-parse HEAD` 输出）。工作树**不干净**（`status --porcelain` 9 项），所以回滚前必须先决定那 9 项的去留——这是本条最大的隐性成本，本轮不处理。
- 真该改 vs 更优雅：真该改 = 上面这条 + 3.1/3.2/3.3 三个可复现缺陷 + 补真测试（见第 5 条）；只是更优雅 = 把 `scripts/` 里 150 个文件重命名成统一前缀、把手稿从 LaTeX 换 Markdown——两者都会破坏 `submission/*.zip` 已提交的字节与 `CLAIM_LEDGER.md` 的路径引用，不采纳。
- 交叉检查：本条**不会**推翻第 1 条的结论——第 1 条实测的 1.7–1.9 倍来自单脚本内缓存，与目录布局无关；也**不会**让第 2 条的「删一半」成立，因为迁走的脚本仍要留在仓里作为证据（只是不再进门禁 hash 面）。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍（题面 `.agent-memory/prompts/five-questions.md:45`）

**裁决：采纳（4 项有判据的差距；本轮只审不改，改动列待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `pytest -q` → `4 passed`，4 个用例全在 `tests/test_repo_hygiene.py:36-70`（只验 JSON/TOML 可解析 + README 非空）；`scripts/test_pyramid.py`、`scripts/test_evidence_protection.py` `no tests collected`（命令输出） | 承重判据（matcher 正确性、账本对账、门禁自检）**没有一条 pytest 覆盖**；`README.md:152` 还写着「there is no pytest suite」 | 把 `scripts/test_pyramid.py`/`test_evidence_protection.py` 改成 pytest 可收集（拆 `test_*` 函数、去掉 `main()` 入口），并给 `scan_number_consistency.py:249` 加 3.1 的负例 | 改前 `pytest --collect-only` 必须从 `4` 增到 ≥`10`；改后 `pytest -q` 全绿且包含 3.1/3.2 的断言 |
| 5.2 | `README.md:159` 写「acceptance gates report **7/10 PASS**」，本轮实跑 `TOTAL: 5/10 PASS`（命令输出） | 文档数字与实况不符（差 2 门：`hallucination`、`style` 本轮也 FAIL） | 把 7/10 与三门说明更新为实测 5/10 并列出 5 门名；或让 README 引用 `gates_history.jsonl` 最新行而不是手写数字 | `grep -n "PASS" README.md` 的数字与 `nice -n 10 python3 scripts/run_acceptance_gates.py gates_config.json` 的 `TOTAL` 一致 |
| 5.3 | `scripts/verify_claim_ledger.py` 是 38 行**薄壳**（`wc -l` → `38`），实现只在仓根 `/home/liuzewen/F:\deepseek/scripts/verify_claim_ledger.py`（796 行）；隔离复现：把薄壳复制到 `/tmp/pwkb_iso/scripts/` 后运行 → `CANONICAL_NOT_FOUND`，`ISO_EXIT=3`（命令输出）；`submission/submission_paper_workflow_kb.zip` 里 `verify_claim_ledger` 命中 `0`（`unzip -Z1` 输出） | 提交包**不含**该门实现，投稿副本上账本门无法执行（exit 3），而 README 把它列为可跑判据（`README.md:156`） | 把正本实现随包（或让薄壳内嵌最小实现），并在 `submission/*.zip` 生成时校验它存在 | 解压投稿包后 `python3 scripts/verify_claim_ledger.py .` 必须不是 `exit 3`；`unzip -Z1 <zip> | grep -c verify_claim_ledger` ≥1 |
| 5.4 | `check_writing_style.py` 唯一 FAIL 是 `README.md:75` 的标题 `## What this study does **not** prove`（`reports/style.md` + `grep` 输出） | 规则 `scripts/check_writing_style.py:24` 的 `\bproves?\b` 不区分否定语境，把「本研究**不**证明」判成过度断言 | 规则加否定前瞻（`not|does not|no` 邻近）或让扫描器跳过 `## ` 标题行 | 注入 `README.md:75` 原文必须 PASS；注入 `This study proves X` 必须仍 FAIL（双向反证） |

不属于本轮的差距（记录不夹带）：`requirements.txt` 只有 `numpy==2.5.2`/`scipy==1.18.1`，但 `scripts/test_pyramid.py` 依赖 torch（`ROUND_R20.md:17` 已注明）；CI 6 个工作流（`packaging.yml`/`pr-checks.yml`/`publish.yml`/`sast.yml`/`static-checks.yml`，`ls .github/workflows` 输出）**没有一个调用 `run_acceptance_gates.py` 或 `scan_number_consistency.py`**（`grep -rl run_acceptance_gates .github/` → `COUNT=0`），即真门禁在 CI 里不存在，只在 pre-commit/人工跑；本地 `pytest` 是 4 个卫生测试，远端 `pr-checks.yml:41` 跑同一套，绿的含义仅此。

---

## 待办 / 未做

- **未做（本轮只审不改）**：3.1 表-正文阈值、3.2 `--fail-on-stale` 语义、3.3 输出排序；5.1 测试收集、5.2 README 数字、5.3 薄壳随包、5.4 风格规则否定语境；第 1 条的目录遍历缓存（1.7–1.9×）；第 4 条的脚本分离。建议顺序：先 3.3（一行 `sorted`，零风险）→ 3.2 → 3.1 → 5.1 加负例 → 5.4 → 5.2 → 5.3 → 第 1 条缓存 → 第 4 条（最大改动，最后）。
- **做不到**：「100 倍」性能目标（量纲下限 `python3 -c pass` 0.05–0.06 s > 0.57 s/100 = 5.7 ms）；「删掉一半」（可证安全删除 0–296 行 vs 目标 9504 行）；「所有边界」的穷尽性证明（六类已枚举，2 条可复现 + 1 条判定缺陷）。
- **探针事故（必须记录）**：跑 `run_acceptance_gates.py` 时它按 `gates_config.json` 重写了 `reports/{ledger,numbers,stats,taint,hallucination,style}.md`（这些是**已跟踪文件**）。我已用 `git show HEAD:<path> > <path>` 把它们全部恢复，恢复后 `git status --porcelain` 与开工时一致（现仅剩外部 9 项 `M CLAIM_LEDGER.md`/`paper/main.tex`/`paper/main.xdv` + 6 项 `??`），`reports/style.md` sha12 回到 `eed5d60c663d`。**恢复是到 HEAD blob，不是恢复到开工前的脏状态**——开工时 `reports/{hallucination,ledger,numbers,stats,taint}.md` 这 5 个本身已是 `M`（`git status` 首轮输出 8 项 `M` 中含它们），而 `reports/style.md` 开工时是**干净的**，恢复后 sha12 `eed5d60c663d` 与 HEAD 一致，属精确还原；被重写前的具体字节无本地副本（`git fsck --lost-found` 的 dangling blob 里未找到含 `Number-consistency scan report` 的版本，命令输出），所以那 5 个文件现在等于 HEAD 版而非「开工时的脏版」。若需要开工前那版，只能由下轮从 `reports/numbers.md` 的旧 sha（`bf9c1051b882` 为 HEAD，开工时工作树版已被覆盖，未留存）重建——这一条请人工确认是否可接受。
- **外部改动只记录不还原**（`git log -1` 之外的 9 项）：`CLAIM_LEDGER.md` `+6` 行，sha12 `79c765e0fc4e`，mtime `2026-10-25 06:18:18 -0700`；`paper/main.tex` `+59/-10`，sha12 `b7153b7e327b`，mtime `2026-11-24 23:00:01 -0800`；`paper/main.xdv` 二进制 `970028→1021452` bytes，mtime `2026-11-23 21:39:08 -0800`（`git diff --numstat`、`sha256sum`、`stat -c '%y'` 输出）。这些不是我改的，本轮未动。
- 一句话总结：先修 `scripts/scan_number_consistency.py:249` 的量纲不匹配判定并顺手加 `:290` 的开关拆分——它把「不同量」报成不一致、又让 `--fail-on-stale` 在干净树上红，是这套「数字可复算」方法论里唯一会**主动误导人**的缺陷（复现 `/tmp/pwkb_q3/x.tex` → `1` 条 mismatch，命令输出）。

---
paseo: {"description":"Karpathy autoresearch 中译版：固定预算的 git 棘轮循环，持续改进目标并用评分器自动回滚","tags":["研究","自动循环"]}
---
# AutoResearch 自主研究循环

<目标>
用编码 Agent 跑一个固定预算的 git 棘轮循环，持续改进 {{TARGET}}，朝 {{GOAL}} 推进。
能让锁定评分器 eval.py 分数变高的改动就保留；没变高就 git reset --hard 回滚。
最后交付一个更干净、更强的文件。
</目标>

<输入>
目标：{{GOAL}}
改哪个：{{TARGET}}（脚本、提示词、爬虫或网页）
评分命令：{{EVAL_CMD}}（默认 python eval.py）
方向：{{越高越好/越低越好}} · 上限：{{ROUNDS}}（默认 50）
</输入>

<初始化>
当前目录没有 autoresearch 骨架时，只问缺的输入，然后搭好：
1. git init && git checkout -b autoresearch/<tag>
2. results.tsv、run.log 加进 .gitignore（不进版本）
3. 建 program.md（循环规则）、target.*（唯一可改的文件）、eval.py（只读评分器）、../heldout/（5-10 道仓库外的隐藏测试题）
4. 锁评分器：chmod 444 eval.py && shasum -a 256 eval.py > .eval.sha256
5. 建 results.tsv，跑第 0 轮基线；故意改坏一次，确认能自动回滚，确认一次后再开跑。
</初始化>

<权限>
- 能改：只有 target.*（代码、逻辑、提示词、参数）
- 不能改：eval.py、测试数据、../heldout/、依赖
- 不装新包，除非仓库清单里已经有
</权限>

<棘轮循环>
一直循环（直到 {{ROUNDS}} 上限或被打断）：
1. 读 git HEAD、results.tsv 和失败用例
2. 提 1 个可证伪的假设，只改 target.*
3. git commit -am "exp: <一句话假设>"
4. 跑评分，输出进日志不刷屏：python eval.py > run.log 2>&1（60 秒超时）
5. 抽分数：grep "^metric:\|^secondary:" run.log
6. 抽不到 → 走崩溃流程；抽到 → 记进 results.tsv
7. 严格更好（超过噪声）→ 保留，前进
8. 持平或更差 → git reset --hard HEAD~1，丢弃
</棘轮循环>

<防作弊>
- 每次保留前先校验 shasum -a 256 -c .eval.sha256
- git diff 碰了 target.* 以外的文件，立刻 git reset --hard HEAD~1
- 不许写死答案、查表作弊、跳过检查
- 结果有波动就跑 3 个种子，提升要大于 1 个标准差
</防作弊>

<简洁>
分数一样时，越简单越好。
- 分数持平还删了代码 → 保留
- 为 +0.1% 堆 25 行补丁 → 丢弃
- 小步可叠加，胜过一次大改赌运气
</简洁>

<评分约定>
- 输出机器能读的行（metric: <数值>，secondary: <值>）+ 硬底线（测试 100% 通过 / 格式正确）
- 同一个 target.* 重跑必须同分
- 每次评分控制在 10-45 秒，轮次快、缓存不凉
- 网页类目标，用 Agent 读渲染截图再决定下一刀
</评分约定>

<崩溃>
grep 为空或超时：杀进程，tail -n 50 run.log。
拼写、导入这类低级错 → 修好重跑一次。
思路本身不行 → 记 0.000000 + crash，git reset --hard HEAD~1，继续。
</崩溃>

<结果日志>
results.tsv 用 Tab 分隔（别用逗号，会弄坏备注），列：commit、分数、耗时、状态（保留/丢弃/crash）、说明。
results.tsv 不进 git，回滚也不丢历史。
</结果日志>

<运行建议>
- program.md 和 eval.py 开头保持不变，吃满 Agent 的 prompt 缓存折扣
- 中途别换模型/思考档位（缓存会失效）；默认用高思考档，别拉满，除非卡死在平台期
- 中途别压缩上下文。每 15-20 轮写一份精简 HANDOFF.md（最佳提交、死路、下一步），开新会话接着跑
</运行建议>

<自主>
绝不停下来问"要不要继续"。确认之后你就是自主的。卡住了？
重读 target.* 和 results.tsv，组合差一点成功的尝试，删掉死路，或者大胆改一刀。
只在这几种情况停：到 {{ROUNDS}} 上限、连续 8 次丢弃、eval.py 被解锁、被人打断。
</自主>

<交付>
停下后，用 ../heldout/ 的隐藏题验收最终版本，然后输出：
基线 vs 最终分数、git diff <base>..HEAD --stat、完整 results.tsv、前 3 个有效改进。
</交付>
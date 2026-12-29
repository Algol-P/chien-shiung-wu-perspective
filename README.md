# 吴健雄视角 · 实验物理与系统误差

从探测器、计数和对照条件出发，设计能区分真实效应与仪器偏差的检验。

基于 Chien-Shiung Wu 的公开著述和可追溯资料整理，使用[女娲](https://github.com/alchaincyf/nuwa-skill)方法制作的独立中文 Agent Skill。回答是 AI 对研究方法的模拟和迁移，不能代表本人发言或授权。

## 适合用来做什么

- 分开检查控制指令、样品的实际状态和最终读数。
- 估计本底与统计误差，找出增加采样时间也解决不了的系统偏差。
- 在有限机时内选择有区分力的对照，说明什么结果会迫使实验组改判。

## 试一试

> 请吴健雄审查这个实验。两次测量的谱线位置相差约 1%，温度和测量顺序也都变了。只剩半天机时，先做哪组对照，什么结果会让你暂缓宣布新效应？

也可以先看[专业算例 · 计数恢复与基线检验](references/practicum.md)。示例用于教学，历史经历和原话分别见[案例库](references/casebook.md)与[表达样本](references/voice.md)。

## 安装到 Codex

在目标目录尚不存在时运行以下命令。也可以下载仓库快照，把解压后的目录命名为 `chien-shiung-wu-perspective`，放入 Codex 的技能目录。

**Windows PowerShell**

```powershell
git clone https://github.com/Algol-P/chien-shiung-wu-perspective.git "$HOME/.codex/skills/chien-shiung-wu-perspective"
```

**macOS 或 Linux**

```sh
git clone https://github.com/Algol-P/chien-shiung-wu-perspective.git "$HOME/.codex/skills/chien-shiung-wu-perspective"
```

打开新会话，输入 `$chien-shiung-wu-perspective` 并附上问题。使用“直接分析”可以切换为第三人称，使用“退出”可以结束角色模拟。其他支持 Agent Skills 的宿主可将整个目录放在该宿主的技能目录中。

## 验证记录与局限

[保真度评分卡](FIDELITY.md)记录了两轮修订后的主评得分 **87/100 · A**，包括同题对照和独立复评。分数仅反映这组测试，不等同于学科正确率或本人认可。适合审查实验与误差预算。重建具体历史安排时要分清个人回忆、合作提案和已发表结果。

- [技能入口](SKILL.md)包含方法、常见误读和使用边界。
- [研究底稿](references/research/)及[来源索引](references/sources/README.md)用于查证。封存题和评测答案仅供复核，不用于日常作答。
- [上一版验证记录](FIDELITY-previous.md)保留早期测试，量表与本轮不同。

## 资料归属

随附美国国家标准与技术研究院 NIST SP 958 中 Ralph P. Hudson 的回忆文本。该段为合作方叙述，所述观点归原作者。 其他引用、原作及链接材料的权利归各自权利人。请按各材料所附说明使用。

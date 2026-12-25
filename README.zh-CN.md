# Loop-JEPA · 雷达世界模型

**Loop-JEPA: Training Large Language Models as Predictive Radar World Models**

Yicheng Huang, Feng Ke, Linhan Chen, Ziyi Jiang, Xiu Yin Zhang

[**打开中文互动演示 ↗**](https://heute2004.github.io/loop-jepa-site/?lang=zh) · [English demo](https://heute2004.github.io/loop-jepa-site/) · [English README](README.md) · [离线回放页](replay.html?raw=1)

**[阅读 arXiv v3 ↗](https://arxiv.org/abs/2611.32113v3)** · [论文 PDF](https://arxiv.org/pdf/2611.32113v3) · [BibTeX](https://arxiv.org/bibtex/2611.32113v3) · [版本记录](https://arxiv.org/abs/2611.32113)

最后一帧雷达回波消失后，语言模型还能预测多远？Loop-JEPA 先从三秒回波中估计当前状态，再把预测状态送回同一个语言模型，每次向前推演三秒。训练时，每步都与实测物理量比较，指数移动平均教师还为当前状态和第一步预测提供潜态目标。

## 指标总览

在 18 个底座上，闭环递推相对同权重直出都降低了三项平均误差。每个底座分别与三种外部训练方法对比，**54 组中有 44 组三项误差同时更低**。递推需要额外调用主干。

| 正式测试 · 18 个底座均值 ↓ | 同权重直出 | **Loop-JEPA · 递推** | 误差降幅 |
|:--|--:|--:|--:|
| [行人 · 6 秒终点误差](https://heute2004.github.io/loop-jepa-site/?lang=zh#results) | 1.5313 m | **1.4078 m** | 8.1% |
| [躯干 · 3 秒倾角平均绝对误差](https://heute2004.github.io/loop-jepa-site/?lang=zh#results) | 4.9071° | **2.7563°** | 43.8% |
| [无人机 · 6 秒终点误差](https://heute2004.github.io/loop-jepa-site/?lang=zh#results) | 3.0339 m | **2.8006 m** | 7.7% |

| 指标 | Loop-JEPA | 参考值 | 评测范围 |
|:--|--:|:--|:--|
| [粗类动作 · 宏 F1](https://heute2004.github.io/loop-jepa-site/?lang=zh#recognition) ↑ | 0.6267 | **0.7044** · LoFT | 正式测试 · 18 底座 |
| [虚拟 RIS · 动作判断一致率](https://heute2004.github.io/loop-jepa-site/?lang=zh#recognition) ↑ | **69.61%** | 19.71% · LoFT | 正式测试 · 7 轨 · 476 对观测 |
| [无人机 · 12 秒终点误差](https://heute2004.github.io/loop-jepa-site/?lang=zh#drone12) ↓ | **3.7866 m** | 3.8742 m · 独立查询 | 正式测试 · 四步训练 · 108 窗 |
| [雷达问答 · 数值匹配率](https://heute2004.github.io/loop-jepa-site/?lang=zh#qa) ↑ | **18.63%** | 16.36% · LoFT | 18 底座 · 982 题 · 六类等权 |
| [雷达问答 · 词元宏 F1](https://heute2004.github.io/loop-jepa-site/?lang=zh#qa) ↑ | 0.4431 | **0.4482** · MoLF | 18 底座 · 1,099 题 |
| [3 秒换手 · 6 秒额外误差](https://heute2004.github.io/loop-jepa-site/?lang=zh#handoff) ↓ | **1.86 cm** | 24.48 cm · 当前态对齐 | 验证集 · 306 个有向组合 |
| [ETH/UCY · 3 秒终点误差](https://heute2004.github.io/loop-jepa-site/?lang=zh#coordinates) ↓ | 0.790 m | **0.619 m** · 卡尔曼滤波 | 外域 · 完整坐标 · 5 个场景 |
| [Harvard · 动作准确率](https://heute2004.github.io/loop-jepa-site/?lang=zh#rehabShow) ↑ | **87.87%** | 85.32% · PointNet++ | 验证集 · 16 人训练 · 留出 4 人 |
| [CRUW · 联合 AP](https://heute2004.github.io/loop-jepa-site/?lang=zh#roadTest) ↑ | 55.02 | **63.73** · T-RODNet | 内部测试 · 留出 4 段序列 |

粗体标出每行较优值。换手代价指更换底座后增加的误差。此表的 Harvard 与 CRUW 结果来自 Llama-3.2-1B。

[**完整 20 项指标和对照方法 →**](https://heute2004.github.io/loop-jepa-site/?lang=zh#metrics) · [逐底座查看](https://heute2004.github.io/loop-jepa-site/?lang=zh#paired)

[![Loop-JEPA · 飞行、骨架、墙后追踪与语言问答](media/preview.gif)](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh)

**[进入完整互动演示](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh)** · [播放 2 分 38 秒中文短片](https://heute2004.github.io/loop-jepa-site/?lang=zh#demo) · [查看 18 底座正式测试](https://heute2004.github.io/loop-jepa-site/?lang=zh#results)

## 13 个同步回放和 31 道问答

模型只接收雷达回波，脱敏实拍供观众核对。空格暂停，方向键逐帧查看，拖动三维图可旋转视角。回放展示精选验证案例，下方主表使用完整测试均值。

| 打开案例 | 观察重点 |
|:--|:--|
| [无人机三维飞行](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh&case=climb#screen) | 横飞 5.37 米，Loop-JEPA 的 3 秒终点误差为 **0.52 米**，三种对照为 4.25–5.23 米。[两组飞行图](media/flight.png) |
| [人体 14 关节骨架](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh&case=side#screen) | 逐帧比较 Loop-JEPA、GaLore、DoRA + rsLoRA 的骨架与关节误差。[三种姿态同步动图](media/joints.gif) |
| [墙后行人追踪](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh&case=gap#screen) | 切换完整输入和缺帧条件，沿时间轴查看追踪结果。[轨迹曲线](media/motion.png) |
| [31 道示例题 × 21 组模型配置](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh#answerCases) | 对照同题原答，查看[三秒后的倾角预测](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh&qa=tilt#guide)，也可以[问雷达看不到的细节](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh&qa=shoes#guide)。[原答摘录](media/answers.png) |

<details>
<summary>展开查看三组骨架的同步对照</summary>

[![脱敏实拍、雷达与 14 关节骨架](media/joints.gif)](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh&case=side#screen)

</details>

## 18 个底座的正式测试

**固定权重，从直接预测改为闭环递推，18 个底座的三项平均误差全部降低。** 每个底座再与三种外部训法分别比较，三项误差同时更低的次数从 **14/54** 增至 **44/54**。递推需要额外调用语言模型主干。

| 预测方法 | 行人 6 秒 ↓ | 躯干倾角 3 秒 ↓ | 无人机 6 秒 ↓ |
|:--|--:|--:|--:|
| **Loop-JEPA · 递推** | **1.4078 m** | **2.7563°** | **2.8006 m** |
| Loop-JEPA · 直出 | 1.5313 m | 4.9071° | 3.0339 m |
| LLM-JEPA | 1.5943 m | 5.8690° | 3.0083 m |
| LoFT | 1.6101 m | 5.8745° | 3.1604 m |
| MoLF | 1.6855 m | 6.4095° | 2.9269 m |

行人和无人机比较终点位置误差，躯干比较倾角平均绝对误差。各检查点先对有效窗口求均值，再对底座等权平均。外部方法均直接预测。54 组比较共用观测。

| 同一权重从直出改为递推 | 平均误差降幅 | 配对 95% 区间 | 轨迹数 / 窗口数 |
|:--|--:|--:|--:|
| 行人 6 秒 | **12.35 厘米** | 8.66–16.27 厘米 | 40 / 507 |
| 躯干倾角 3 秒 | **2.15°** | 1.66–2.60° | 30 / 570 |
| 无人机 6 秒 | **23.33 厘米** | 14.15–33.15 厘米 | 12 / 156 |

[**逐底座查看误差与配对区间**](https://heute2004.github.io/loop-jepa-site/?lang=zh#results) · [训练与消融](https://heute2004.github.io/loop-jepa-site/?lang=zh#method) · [3–18 秒预测曲线](https://heute2004.github.io/loop-jepa-site/?lang=zh#horizons)

<details>
<summary>哪些结果是新增的？和 v1 重叠的记录如何处理？</summary>

18 底座与三种外部训法的对照是 v2 之后新增的实验。区间固定底座，对整条轨迹做 20,000 次配对重采样。83 条记录共 1,463 个测试窗口，其中 33 条记录的 621 个窗口曾用于 v1。剔除这 33 条记录后，6 秒行人和无人机分别剩 468、156 个有效窗口。递推相较同权重直出的误差分别下降 12.34、23.33 厘米。全部姿态记录都出现在 v1 中。

分别与 LLM-JEPA、LoFT、MoLF 比较，每种方法各 18 个底座。直出时三项同时领先的底座分别有 1、7、6 个，递推时增至 16、15、13 个。另看当前动作识别，LoFT 的粗类和细类宏 F1 最高。

</details>

## 雷达问答 · D5 正式测试

四种训法在相同的 18 个底座上回答同一批问题。760 个窗口共 1,099 道题，其中 982 道的参考答案含有数字。按六类等权计算数值匹配率，Loop-JEPA 在 **15/18** 个底座上高于 LLM-JEPA，在 **14/18** 个底座上高于 LoFT，在 **15/18** 个底座上高于 MoLF。

| 18 底座均值 | **Loop-JEPA** | LLM-JEPA | LoFT | MoLF |
|:--|--:|--:|--:|--:|
| 数值匹配率 · 六类等权 ↑ | **18.63%** | 16.33% | 16.36% | 14.89% |
| 数值匹配率 · 982 题等权 ↑ | **11.97%** | 9.41% | 9.70% | 8.68% |
| 词元宏 F1 · 1,099 题 ↑ | 0.4431 | 0.4422 | 0.4401 | **0.4482** |
| 可答题误拒率 ↓ | **5.56%** | 6.08% | 9.53% | 9.12% |
| 不可观测题正确拒答率 ↑ | 82.16% | 85.53% | **86.70%** | 81.43% |

数值匹配要求回答中的数字逐项落在容差内。18 个底座共匹配 2,115 次，其中 2,052 次来自信道和安全决策题。词元 F1 衡量回答与参考文本的重合度。拒答率单独使用 323 道人工编写的问题，其中 285 道可答，38 道涉及雷达无法观测的信息。

[论文表 VII](https://arxiv.org/html/2611.32113v3#S5.T7) 保留历史七对结果。本页的 18 底座 D5 为后续补充评测。回放页中的 31 道原答选自验证集，用于演示。

[**逐一查看 18 个底座 →**](https://heute2004.github.io/loop-jepa-site/?lang=zh#qaFull) · [按题类比较](https://heute2004.github.io/loop-jepa-site/?lang=zh#qaTopics) · [看 31 道精选原答](https://heute2004.github.io/loop-jepa-site/replay.html?lang=zh#answerCases)

## 交互实验

| 实验 | 主要发现 |
|:--|:--|
| [保持轨迹，改变传播环境](https://heute2004.github.io/loop-jepa-site/?lang=zh#channel) | 14 种输入条件下，Loop-JEPA 的行人 6 秒验证误差均值都最低。强走廊回放条件下为 **1.357 米**，三种外部方法为 1.671–1.707 米。 |
| [第 3 秒换底座接力](https://heute2004.github.io/loop-jepa-site/?lang=zh#handoff) | 验证 306 种有向组合。以起点为参照，递推模型改用预测态对齐后，6 秒换手额外误差从 **24.48 厘米降至 1.86 厘米**。 |
| [用语言回答雷达问题](https://heute2004.github.io/loop-jepa-site/?lang=zh#qa) | D5 测试中，Loop-JEPA 的六类等权数值匹配率最高（**18.63%**），可答题误拒率最低（**5.56%**）。MoLF 的词元宏 F1 最高（**0.4482**）。 |
| [跨雷达硬件迁移](https://heute2004.github.io/loop-jepa-site/?lang=zh#transfer) | 在 Harvard 用两人训练，雷达预训练让验证准确率提高 **4.73 个百分点**。在 CRUW 用 16 段序列训练，联合 AP 提高 **1.13 点**。两边使用最大训练子集时，未加载雷达预训练的均值更高。 |

### CRUW · 77 GHz

内部留出四段序列测试。Llama-3.2-1B 使用雷达预训练时联合 AP 为 **55.02**，不使用时为 54.35。24 组测试中，缺帧训练的 T-RODNet 以 **63.73** 领先。互动页分列完整输入、中间缺帧与末尾缺帧。

### Radar3DforRehab · 21 类康复动作识别

**Loop-JEPA 在 511 个完整验证窗口中识别正确 449 个，准确率为 87.87%。** 同一批窗口中，PointNet++ 识别正确 436 个。

| 方法 | 动作准确率 ↑ | 宏 F1 ↑ | 相对关节误差 ↓ |
|:---|---:|---:|---:|
| **Loop-JEPA** · Llama-3.2-1B | **87.87%** | **0.862** | 120.4 mm |
| PointNet++ | 85.32% | 0.835 | 122.1 mm |
| Point Transformer | 85.13% | 0.832 | **117.3 mm** |
| DGCNN | 82.19% | 0.812 | 121.9 mm |

16 人训练，另 4 人验证。表中只展示综合验证分最高的 Loop-JEPA 配置。我们从 Llama-3.2-1B-Instruct 起步，用 LoRA 在康复点云上训练，并更新归一化层。它不加载旧雷达权重。末尾缺失 15 帧时，同一检查点的动作准确率为 **79.06%**。互动页另列少样本条件下雷达预训练的收益。

## arXiv v2 · 原文七对结果

下表按底座等权平均。外部模型直接预测。中间和右侧两列取自同一份 Loop-JEPA 权重，误差越低越好。

| 测试指标 | 外部方法 | 直接预测 | 递推预测 |
|:--|--:|--:|--:|
| 行人 6 秒 | 1.595 m | 1.511 m | **1.383 m** |
| 躯干倾角 3 秒 | 4.64° | 4.66° | **2.90°** |
| 无人机 6 秒 | 3.188 m | 2.928 m | **2.712 m** |

1,463 个测试窗口中有 621 个也用于 v1，包括全部 570 个姿态窗口和 51 个行人窗口。剔除 v1 的整段录制后，递推相对同一检查点的直接预测仍将 6 秒平均误差降低 12.69 厘米（行人）和 21.64 厘米（无人机）。这项复核属于事后分析。

## 论文版本与资源获取

[Loop-JEPA v3](https://arxiv.org/abs/2611.32113v3) 已在 arXiv 公开，沿用原编号 [2611.32113](https://arxiv.org/abs/2611.32113)。正式版及训练、评测代码计划于 **2027 年 1 月上旬** 发布。

| 版本 | 研究进展 |
|:--|:--|
| [v1 · PhysRF-WorldJEPA](https://arxiv.org/abs/2611.32113v1) · 2026 年 11 月 24 日 | 从受损雷达回波中恢复当前状态，预测 3 秒后的状态，并在冻结表征上检索对应的语言描述。 |
| [v2 · Loop-JEPA](https://arxiv.org/abs/2611.32113v2) · 2026 年 12 月 22 日 | 让同一个语言模型反复读取自己预测的状态，在没有新观测时每次向前推演 3 秒。新稿用同一检查点比较直接预测与递推，延长训练监督时域，并检验另一个模型能否接续推演。 |
| **[v3 · Loop-JEPA](https://arxiv.org/abs/2611.32113v3)** · 2026 年 12 月 24 日 | [扩展测试](https://heute2004.github.io/loop-jepa-site/?lang=zh#results)在 18 个底座上分别对比三种外部训练方法。采用递推后，三项预测误差同时更低的对照组从 14 组增至 **44 组**，共 54 组。 |

**数据申请**　请发邮件至 [scutlab407@163.com](mailto:scutlab407@163.com?subject=Loop-JEPA%20data%20request)，注明单位、研究用途和所需数据范围。我们会回复可提供的内容及使用条件。

**模型检查点**　我们计划在完成期刊投稿后公开模型检查点（ckpt），届时将在此更新下载链接。

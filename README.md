# Loop-JEPA · 雷达世界模型

**Loop-JEPA: Training Large Language Models as Predictive Radar World Models**

Yicheng Huang, Feng Ke, Linhan Chen, Ziyi Jiang, Xiu Yin Zhang

[**Explore the live demo ↗**](https://heute2004.github.io/loop-jepa-site/) · [中文演示](https://heute2004.github.io/loop-jepa-site/?lang=zh) · [中文说明](README.zh-CN.md) · [Offline replays](replay.html?raw=1)

**[Read arXiv v3 ↗](https://arxiv.org/abs/2611.32113v3)** · [PDF](https://arxiv.org/pdf/2611.32113v3) · [BibTeX](https://arxiv.org/bibtex/2611.32113v3) · [Version history](https://arxiv.org/abs/2611.32113)

What can a language model predict after the last radar echo? Loop-JEPA estimates the current scene from three seconds of radar. Every three seconds, the same backbone takes its previous prediction as input. Physical measurements supervise each training step. A moving-average teacher supplies latent targets for the current state and first forecast.

## Results at a glance

Recurrence reduced all three mean forecast errors on every one of the 18 backbones. Against three external training methods, Loop-JEPA achieved lower errors on all three tasks in **44 of 54** matched comparisons. Recurrence requires additional backbone calls.

| Test · 18-backbone mean ↓ | Direct | **Loop-JEPA · recurrent** | Error reduction |
|:--|--:|--:|--:|
| [Pedestrian · 6 s FDE](https://heute2004.github.io/loop-jepa-site/#results) | 1.5313 m | **1.4078 m** | 8.1% |
| [Torso tilt · 3 s MAE](https://heute2004.github.io/loop-jepa-site/#results) | 4.9071° | **2.7563°** | 43.8% |
| [Drone · 6 s FDE](https://heute2004.github.io/loop-jepa-site/#results) | 3.0339 m | **2.8006 m** | 7.7% |

| Metric | Loop-JEPA | Reference | Evaluation |
|:--|--:|:--|:--|
| [Coarse action · macro F1](https://heute2004.github.io/loop-jepa-site/#recognition) ↑ | 0.6267 | **0.7044** · LoFT | Test · 18 backbones |
| [Virtual RIS · label agreement](https://heute2004.github.io/loop-jepa-site/#recognition) ↑ | **69.61%** | 19.71% · LoFT | Test · 7 tracks · 476 pairs |
| [Drone · 12 s FDE](https://heute2004.github.io/loop-jepa-site/#drone12) ↓ | **3.7866 m** | 3.8742 m · Independent queries | Test · 4-step training · 108 windows |
| [Radar QA · numeric match](https://heute2004.github.io/loop-jepa-site/#qa) ↑ | **18.63%** | 16.36% · LoFT | 18 backbones · 982 items · six topics weighted equally |
| [Radar QA · macro token F1](https://heute2004.github.io/loop-jepa-site/#qa) ↑ | 0.4431 | **0.4482** · MoLF | 18 backbones · 1,099 items |
| [Handoff at 3 s · extra error at 6 s](https://heute2004.github.io/loop-jepa-site/#handoff) ↓ | **1.86 cm** | 24.48 cm · Align current states | Validation · 306 ordered pairs |
| [ETH/UCY · 3 s FDE](https://heute2004.github.io/loop-jepa-site/#coordinates) ↓ | 0.790 m | **0.619 m** · Kalman filter | Clean coordinates · 5 scenes |
| [Harvard · action accuracy](https://heute2004.github.io/loop-jepa-site/#rehabShow) ↑ | **87.87%** | 85.32% · PointNet++ | Validation · 16 train, 4 held out |
| [CRUW · joint AP](https://heute2004.github.io/loop-jepa-site/#roadTest) ↑ | 55.02 | **63.73** · T-RODNet | Internal test · 4 held-out sequences |

Bold marks the better value per row. The handoff penalty measures the extra error after switching models. Harvard and CRUW use Llama-3.2-1B.

[**All 20 metrics and comparison methods →**](https://heute2004.github.io/loop-jepa-site/#metrics) · [Explore individual backbones](https://heute2004.github.io/loop-jepa-site/#paired)

[![Loop-JEPA · flight, pose, tracking and model replies](media/preview.gif)](https://heute2004.github.io/loop-jepa-site/replay.html)

**[Open the interactive demo](https://heute2004.github.io/loop-jepa-site/replay.html)** · [Watch the 2 min 38 s film](https://heute2004.github.io/loop-jepa-site/#demo) · [Compare 18 backbones](https://heute2004.github.io/loop-jepa-site/#results)

## 13 synchronized replays and 31 questions

The model sees radar alone. Anonymized video lets you compare predictions with the recorded motion. Press Space to pause, use the arrow keys to step through frames, or drag the 3D view to rotate it. The replays show selected validation cases. The tables below report full test means.

| Open a scene | What to look for |
|:--|:--|
| [Drone in 3D](https://heute2004.github.io/loop-jepa-site/replay.html?case=climb#screen) | A 5.37 m flight with a 3 s endpoint error of **0.52 m** for Loop-JEPA and 4.25–5.23 m for three alternatives. [Two examples](media/flight.png) |
| [14-joint pose](https://heute2004.github.io/loop-jepa-site/replay.html?case=side#screen) | Compare Loop-JEPA, GaLore and DoRA + rsLoRA on each frame. [Three synchronized poses](media/joints.gif) |
| [Through-wall tracking](https://heute2004.github.io/loop-jepa-site/replay.html?case=gap#screen) | Switch between full and missing observations and inspect the time series. [Motion plots](media/motion.png) |
| [31 examples × 21 model configurations](https://heute2004.github.io/loop-jepa-site/replay.html#answerCases) | Compare replies to the same prompt, then check [a tilt forecast](https://heute2004.github.io/loop-jepa-site/replay.html?qa=tilt#guide) or [an unobservable detail](https://heute2004.github.io/loop-jepa-site/replay.html?qa=shoes#guide). [Answer excerpts](media/answers.png) |

<details>
<summary>See three synchronized skeleton comparisons</summary>

[![Anonymized video, radar and 14-joint skeletons](media/joints.gif)](https://heute2004.github.io/loop-jepa-site/replay.html?case=side#screen)

</details>

## Test results across 18 backbones

**On all 18 backbones, recurrence reduced all three mean errors relative to the direct head of the same checkpoint.** Against three external training methods on the same backbones, the number of comparisons won on all three endpoints rose from **14/54** with direct prediction to **44/54** with recurrence. Recurrence uses additional backbone calls.

| Predictor | Pedestrian · 6 s ↓ | Torso tilt · 3 s ↓ | Drone · 6 s ↓ |
|:--|--:|--:|--:|
| **Loop-JEPA · recurrent** | **1.4078 m** | **2.7563°** | **2.8006 m** |
| Loop-JEPA · direct | 1.5313 m | 4.9071° | 3.0339 m |
| LLM-JEPA | 1.5943 m | 5.8690° | 3.0083 m |
| LoFT | 1.6101 m | 5.8745° | 3.1604 m |
| MoLF | 1.6855 m | 6.4095° | 2.9269 m |

The two displacement columns measure final position error. Tilt uses mean absolute error. Each checkpoint averages eligible windows, then each backbone receives equal weight. The external methods predict directly. The same recordings are reused across comparisons.

| Change from direct to recurrent | Mean reduction | Paired 95% interval | Tracks / windows |
|:--|--:|--:|--:|
| Pedestrian · 6 s | **12.35 cm** | 8.66–16.27 cm | 40 / 507 |
| Torso tilt · 3 s | **2.15°** | 1.66–2.60° | 30 / 570 |
| Drone · 6 s | **23.33 cm** | 14.15–33.15 cm | 12 / 156 |

[**Inspect each backbone and the paired intervals**](https://heute2004.github.io/loop-jepa-site/#results) · [Training controls](https://heute2004.github.io/loop-jepa-site/#method) · [3–18 s curves](https://heute2004.github.io/loop-jepa-site/#horizons)

<details>
<summary>Which results are new, and which recordings overlap v1?</summary>

The expanded test covers 18 backbones. The original v2 comparison covered seven. We resample entire tracks in 20,000 paired bootstrap draws, holding the backbones fixed. The v1 pilot used 621 of the 1,463 windows on 33 of 83 recordings. Removing those recordings leaves 468 eligible pedestrian windows and 156 drone windows at 6 s. The mean reductions against the same checkpoint’s direct head are 12.34 cm and 23.33 cm. Every posture recording appeared in the pilot.

The three-task counts against LLM-JEPA, LoFT and MoLF are 1, 7 and 6 for direct prediction and 16, 15 and 13 for recurrence, each out of 18. LoFT has the highest coarse and fine action F1. Forecasting and recognition use separate metrics.

</details>

## Radar question answering · D5

All four methods use the same 18 backbones and answer the same 1,099 questions across 760 windows. Of these, 982 have numerical targets. With six topics weighted equally, Loop-JEPA scores higher on numerical matching than LLM-JEPA on **15/18** backbones, LoFT on **14/18** and MoLF on **15/18**.

| 18-backbone mean | **Loop-JEPA** | LLM-JEPA | LoFT | MoLF |
|:--|--:|--:|--:|--:|
| Numeric match · six topics ↑ | **18.63%** | 16.33% | 16.36% | 14.89% |
| Numeric match · 982 items ↑ | **11.97%** | 9.41% | 9.70% | 8.68% |
| Macro token F1 · 1,099 items ↑ | 0.4431 | 0.4422 | 0.4401 | **0.4482** |
| False refusals ↓ | **5.56%** | 6.08% | 9.53% | 9.12% |
| Correct refusals ↑ | 82.16% | 85.53% | **86.70%** | 81.43% |

Each requested number must match within tolerance. Of the 2,115 numerical matches by Loop-JEPA across the 18 backbones, 2,052 come from channel and safety questions. Token F1 measures overlap with the reference text. Refusal rates use a separate 323-question set with 285 answerable questions and 38 that require information outside radar observation.

The [paper, Table VII](https://arxiv.org/html/2611.32113v3#S5.T7) reports seven historical pairs. The 18-backbone D5 evaluation on this page extends that comparison. The 31 examples in the replay are selected validation cases.

[**Compare 18 backbones →**](https://heute2004.github.io/loop-jepa-site/#qaFull) · [Scores by topic](https://heute2004.github.io/loop-jepa-site/#qaTopics) · [Read 31 examples](https://heute2004.github.io/loop-jepa-site/replay.html#answerCases)

## Explore the experiments

| Experiment | Main observation |
|:--|:--|
| [Change the propagation environment](https://heute2004.github.io/loop-jepa-site/#channel) | Across 14 validation inputs, Loop-JEPA had the lowest mean 6 s pedestrian error. Under strong corridor replay it scored **1.357 m** against 1.671–1.707 m for the external methods. |
| [Switch backbones at 3 s](https://heute2004.github.io/loop-jepa-site/#handoff) | On 306 ordered validation pairs, aligning predicted states reduced the extra 6 s error of a recurrent handoff from **24.48 cm to 1.86 cm**, using the original reference. |
| [Answer radar questions](https://heute2004.github.io/loop-jepa-site/#qa) | On the D5 test, Loop-JEPA leads in numeric match at **18.63%** and has the lowest false refusal rate at **5.56%**. MoLF has the highest token F1 at **0.4482**. |
| [Adapt to another sensor](https://heute2004.github.io/loop-jepa-site/#transfer) | On validation data, radar pretraining added **4.73 percentage points** with two Harvard participants and **1.13 joint AP points** with 16 CRUW sequences. The largest subsets favored training without that initialization. |

### CRUW · 77 GHz

In the internal four-sequence test, the Llama-3.2-1B model scored **55.02 joint AP** with radar pretraining and 54.35 without it. T-RODNet trained with missing frames led the 24 entries at **63.73**. The interactive page separates clean, middle-masked and tail-masked inputs.

### Radar3DforRehab · 21 rehabilitation actions

**Loop-JEPA recognized 449 of 511 complete validation windows (87.87%).** PointNet++ recognized 436 on the same windows.

| Method | Action accuracy ↑ | Macro F1 ↑ | Relative MPJPE ↓ |
|:---|---:|---:|---:|
| **Loop-JEPA** · Llama-3.2-1B | **87.87%** | **0.862** | 120.4 mm |
| PointNet++ | 85.32% | 0.835 | 122.1 mm |
| Point Transformer | 85.13% | 0.832 | **117.3 mm** |
| DGCNN | 82.19% | 0.812 | 121.9 mm |

We trained on 16 participants and validated on four others. We show the Loop-JEPA configuration with the highest validation score. It adapts Llama-3.2-1B-Instruct to point clouds with LoRA and trainable normalization, starting without a radar checkpoint. With the last 15 frames missing, the same checkpoint achieved **79.06%** accuracy. A separate study in the interactive page measures the benefit of radar initialization with fewer participants.

## arXiv v2 · The original seven pairs

Each backbone receives equal weight. External models predict directly. The last two columns use the same Loop-JEPA checkpoint. Lower error is better.

| Test error | External model | Direct | Recurrent |
|:--|--:|--:|--:|
| Pedestrian at 6 s | 1.595 m | 1.511 m | **1.383 m** |
| Trunk tilt at 3 s | 4.64° | 4.66° | **2.90°** |
| Drone at 6 s | 3.188 m | 2.928 m | **2.712 m** |

Of the 1,463 test windows, 621 also appeared in v1, including all 570 posture windows and 51 pedestrian windows. After excluding the original recordings, recurrent prediction still reduces mean 6 s error relative to the same checkpoint’s direct head by 12.69 cm for pedestrians and 21.64 cm for drones. This subset analysis was retrospective.

## Paper and availability

[Loop-JEPA v3](https://arxiv.org/abs/2611.32113v3) is available on arXiv under the original identifier [2611.32113](https://arxiv.org/abs/2611.32113). We plan to publish the official version and the training and evaluation code in **early January 2027**.

| Version | What changed |
|:--|:--|
| [v1 · PhysRF-WorldJEPA](https://arxiv.org/abs/2611.32113v1) · 24 Nov 2026 | The model recovered the present from degraded radar, predicted the next 3 seconds and retrieved descriptions from a frozen representation. |
| [v2 · Loop-JEPA](https://arxiv.org/abs/2611.32113v2) · 22 Dec 2026 | The same language backbone now advances its own predicted state every 3 seconds without new observations. We compare direct and recurrent forecasts from one checkpoint, extend supervision to longer horizons and test whether another backbone can continue the forecast. |
| **[v3 · Loop-JEPA](https://arxiv.org/abs/2611.32113v3)** · 24 Dec 2026 | The [expanded evaluation](https://heute2004.github.io/loop-jepa-site/#results) compares Loop-JEPA with three other training methods on 18 backbones. Loop-JEPA leads on all three tasks in **44 of 54** comparisons with recurrence and 14 with direct prediction. |

**Data requests.** Email [scutlab407@163.com](mailto:scutlab407@163.com?subject=Loop-JEPA%20data%20request) with your affiliation, research use and requested data. We will confirm which materials can be shared and under what terms.

**Model checkpoints.** We plan to release the model checkpoints after we submit the manuscript to the journal. We will post the download links here.

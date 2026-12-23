# Loop-JEPA · 雷达世界模型

**Training Language Models as Radar World Models with Loop-JEPA**  
Yicheng Huang, Feng Ke, Linhan Chen, Ziyi Jiang, Xiu Yin Zhang

[**Explore the live demo ↗**](https://heute2004.github.io/loop-jepa-site/) · [中文演示](https://heute2004.github.io/loop-jepa-site/?lang=zh) · [中文说明](README.zh-CN.md) · [Offline HTML](index.html?raw=1)

## Paper and availability

**[Loop-JEPA v2](https://arxiv.org/abs/2611.32113v2) is now available on arXiv.** The official release, including the training and evaluation code, will follow in **early January 2027**.

| Version | What changed |
|:--|:--|
| [v1 · PhysRF-WorldJEPA](https://arxiv.org/abs/2611.32113v1) · 24 Nov 2026 | The model recovered the present from degraded radar, predicted the next 3 seconds and retrieved descriptions from a frozen representation. |
| [v2 · Loop-JEPA](https://arxiv.org/abs/2611.32113v2) · 22 Dec 2026 | The same language backbone now advances its own predicted state every 3 seconds without new observations. We compare direct and recurrent forecasts from one checkpoint, extend supervision to longer horizons and test whether another backbone can continue the forecast. |

**Data requests.** Email [scutlab407@163.com](mailto:scutlab407@163.com?subject=Loop-JEPA%20data%20request) with your affiliation, research use and requested data. We will confirm which materials can be shared and under what terms.

**Model checkpoints.** We plan to release the model checkpoints after we submit the manuscript to the journal. We will post the download links here.

## Seven prespecified backbone pairs

Each backbone receives equal weight. External models predict directly. The last two columns use the same Loop-JEPA checkpoint. Lower error is better.

| Test error | External model | Direct | Recurrent |
|:--|--:|--:|--:|
| Pedestrian at 6 s | 1.595 m | 1.511 m | **1.383 m** |
| Trunk tilt at 3 s | 4.64° | 4.66° | **2.90°** |
| Drone at 6 s | 3.188 m | 2.928 m | **2.712 m** |

Of the 1,463 test windows, 621 also appeared in v1, including all 570 posture windows and 51 pedestrian windows. After excluding the original recordings, recurrent prediction still reduces mean 6 s error relative to the same checkpoint’s direct head by 12.69 cm for pedestrians and 21.64 cm for drones. This subset analysis was retrospective.

The interactive page also reports forecast curves, aggregate answer scores and supervised transfer to CRUW and Harvard.

### Radar3DforRehab · 21 rehabilitation actions

**Loop-JEPA recognized 449 of 511 complete validation windows (87.87%).** PointNet++ recognized 436 on the same windows.

| Method | Action accuracy ↑ | Macro F1 ↑ | Relative MPJPE ↓ |
|:---|---:|---:|---:|
| 🟢 **Loop-JEPA** · Llama-3.2-1B | **⭐ 87.87%** | **⭐ 0.862** | 120.4 mm |
| PointNet++ | 85.32% | 0.835 | 122.1 mm |
| Point Transformer | 85.13% | 0.832 | **⭐ 117.3 mm** |
| DGCNN | 82.19% | 0.812 | 121.9 mm |

We trained on 16 participants and validated on four others. We show the Loop-JEPA configuration with the highest validation score. It adapts Llama-3.2-1B-Instruct to point clouds with LoRA and trainable normalization, starting without a radar checkpoint. With the last 15 frames missing, the same checkpoint achieved **79.06%** accuracy. A separate study in the interactive page measures the benefit of radar initialization with fewer participants.

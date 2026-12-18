# 长视频动作迁移/替换：viggle 版 与 MT 版工作流构造

> 适用：H3 官方 `MiniMaxH3ContextWindows` 跑**超过单窗**、把源视频动作迁到参考图角色上的长视频（本机 ≤124 帧/窗）
> 证据分级：**实测**（真跑过并抽帧）｜**代码**（读源码）｜**构造**（本次搭好、仅简测，未全片验证）｜**未验证**
> 核心：**先选版本，再定 split；guide 对位靠 `frame_idx`，不靠 split。**
> ⚠️ 本文是**一次构造方案**，不是铁律。换素材 / 换分镜时按本文判据重算，不要照抄节点编号。

---

## 一、先选版本（两版互斥，别混接）

| | **viggle 版**（上传/发布的默认版） | **MT 版**（addguide） |
|---|---|---|
| 任务 LoRA | `viggle_remake_swap_comfyui` @0.4 | `minimax_h3_motion_transfer_v1.0_ref2va` @1.0 |
| motion 通道 | 源片 → `Ref2VA.ref_videos.ref_video_0` | 源片帧 → `AddGuide.image`，**`ref_videos` 断开** |
| conditioning 组织 | **N 份** Ref2VA → `ConditioningMultiCombine` | **1 条** cond，N 个 AddGuide 串成链 |
| `split_conds_to_windows` | **true**（多 cond 才有意义） | **false**（只有一条 cond，开了也不触发） |
| 提示词首行 | 无触发词 | **`motion_transfer:`** 独占首行 |
| 提示词写法 | 见 `motion-transfer.md` 路线 A（零动作白描 + 七维归属） | 见 `motion-transfer.md` 路线 B（按顺序写动作链） |
| 音效/配乐 | 按题材写 | 两段都写 `N/A` |
| 适用 | 角色替换、源片外观回流可控 | 纯动作迁移、要彻底换掉源片外观 |

**判错后果**：MT 版接上 `ref_videos` = 双通道劣化（实测 r 从 0.89–0.97 掉到 0.46–0.71，提示词救不回来）；viggle 版断开 `ref_videos` 则没有动作来源。两版不能混。

> 用户上传/发布的工作流默认是 **viggle 版**。交付时若用户要 MT 版（纯动作、换外观更彻底、或源片外观回流明显），按第三节改造后另存，不要覆盖原文件。

---

## 二、两版共用的窗口与帧数（改任何时长前先算）

1. **合法帧数一律 `17n+5`**。`T = round(duration × 24)` 后 `T += (5 − T % 17) % 17`。【代码】
2. **反向给帧数**：目标是 N 帧时，填 `node227` 的秒数要让 `node224` 算出 N，提交前**打印秒数→帧数并断言相等**；别手写浮点秒（写 5.2 会算成 141 帧）。
3. **本机上限 124 帧/窗** → `context_length=124`；段长 = `context_length`，步长 `D = L − O`。
4. **latent 换算** `video_latent_t(n) = ((n−5)//17)×5 + 2`（n≤5 时为 2）：124 帧→37 latent、overlap 5 帧→2 latent、窗口步长→35 latent。段起点 latent 与窗口起点 latent 对齐（35k）。【代码】
5. **guide clip 长度必须 `17k+5`**：124 = 17×7+5，合法；AddGuide 会把 image batch 向下裁到最近的合法值。
6. **末段不越界**：`frame_idx + guide_len ≤ 总帧数`；同时源片裁切 `start + length ≤ 源片总帧`，少了会被静默截帧、时间轴错位。
7. **参考视频分段**：`VideoTemporalCrop(start=k·D, length=L)` → `GetVideoComponents` → 接 target；或 `VHS_LoadVideo(skip_first_frames=k·D, frame_load_cap=L)`。别在裁切前插 `VideoFrameSample`（会把整片压成固定帧数，裁切只出 1 帧、撞 `#340`）。【实测】

---

## 三、MT 版构造（AddGuide 串链）

### 3.1 节点链

```
LoadVideo(源片)
  └─ VideoTemporalCrop(start=k·D, length=L) × N
       └─ GetVideoComponents × N ──image──┐
                                          │
LoadImage(角色四视图卡) ─ref_image_0─→ Ref2VA(单条) ─LATENT[1]─┐
   (不接 ref_image_1 背景、不接 ref_videos)                    │
                                                              │
AddGuide_1: positive ← Ref2VA[0], latent ← Ref2VA[1], image ← 段1, frame_idx ← 0·D
AddGuide_2: positive ← AddGuide_1[0], latent ← Ref2VA[1], image ← 段2, frame_idx ← 1·D
  …
AddGuide_N: positive ← AddGuide_{N-1}[0], latent ← Ref2VA[1], image ← 段N, frame_idx ← (N−1)·D
  └─ 链尾 → BasicGuider.conditioning
```

### 3.2 三个关键点

1. **AddGuide 是可串的**：`execute` 从 `positive[0][1]` 读已有 `minimax_keyframes`，append 新 keyframe 后写回。所以 N 个 AddGuide 串链后，**一条 conditioning 里带全部 N 个 keyframe**，各自带自己的绝对 `frame_idx`。【代码】
2. **`frame_idx` 必须是全片绝对帧起点**，不能每段都填 0。窗口裁剪时 `_window_payload` 用 `f + guide_starts` 与窗口 `starts[first]` 求交，填 0 的段会被裁空 = 该段无动作参考。
3. **`split_conds_to_windows=false`**：只有一条 cond，`len(cond_in)>1` 不成立，split 本来就不触发；显式关掉避免误解。

### 3.3 做替换（撤掉背景图）

- 删掉背景 `LoadImage` 节点和所有 `ref_images.ref_image_1` 引用；场景/光/观众席沿用源片，靠提示词约束（「没有表演者的镜头沿用 `<Video 1>` 原样」）
- 只留 `ref_image_0` = 角色四视图卡；提示词里 `<Subject 1>` 取代源片表演者
- 背景图撤掉后不需要额外的场景 `<Picture N>`，别再引入环境图

---

## 四、viggle 版构造（多 cond + split）

```
LoadVideo → VideoTemporalCrop × N → GetVideoComponents × N
Ref2VA_k: ref_videos.ref_video_0 ← 段k, ref_images.ref_image_0 ← 角色卡 [+ ref_image_1 ← 背景图]
  → ConditioningMultiCombine(inputcount=N, operation=combine, conditioning_1..N 按时间序)
  → BasicGuider
context_length=124, split_conds_to_windows=true
```

- **段数 = 窗口数**，段长 = `context_length`，region 才会 `0..N−1` 一一对应【代码】
- `operation` 用 `combine`（`concat` 是文本 token 拼接，别选）
- 分段提示词要**每段自含**、禁「承接上一段」，见 `long-video-windowing.md §二` 与 `motion-transfer.md 续接`

---

## 五、split 开关的定论（读源码，别再猜）

| 机制 | 管什么 | 按什么对位 |
|---|---|---|
| `split_conds_to_windows` | **文本 conditioning**：`region = int(center_ratio × N)`，`center_ratio = 窗口中心帧 / 总帧数` | 位置**等分**，读不到 guide 帧号 |
| `_window_payload`（`comfy/model_base.py`） | guide keyframes：按绝对 `resolved_frame_index` 与窗口 `starts[first]` 求交，裁剪 + 重锚 | **绝对帧号** |

推论（本次核心结论）：

1. **guide 的帧对位与 split 无关**，由 `frame_idx` + `_window_payload` 完成。
2. **统一提示词时**：MT 版串链 + 关 split 即可，切点落在哪都不影响；按分镜切 guide 段只是打包方式，不改变模型看到的逐帧引导，**没有收益**。
3. **只有要按镜头给不同文本提示词时**才需要多 cond + `split=true`；此时分镜切点不均分会与 split 的等分取段错位（切点 3s/8s vs 等分 5s/10s → 出现无引导空档），需让段数=窗口数并按窗口边界切文本。
4. 关掉 split 后 N 份 cond 会全进每个窗口并 concat，文本引导重复 N 份；统一文本时只是多花算力，无新信息。

---

## 六、工程坑（改动前核对）

- `ref_images.ref_image_0` 键名写全（写 `ref_image_0` 在 node136 报错）
- `frame_idx` 全片绝对；末段 `frame_idx + guide_len ≤ 总帧`
- 参考视频裁切别超源片总帧（VHS 静默少吐帧）
- 换素材/换提示词前**先读当前工作流**，只在用户版本上定点改、**另存新文件**；改完回报提示词字数与参考图清单是否未变
- 模型/LoRA/sigma/采样器是已验证值，改造时逐一核对未误改
- 跑批前清显存：`curl -X POST 127.0.0.1:8188/free -d '{"unload_models":true,"free_memory":true}'`

---

## 七、交付时给两版

| 用户诉求 | 给哪版 |
|---|---|
| 角色替换、源片外观要保留一部分 | viggle 版 |
| 纯动作迁移、要彻底换外观 / 源片特征回流明显 | MT 版 |
| 不确定 | 两版都给，说明 motion 通道与 split 不同、不可混用 |

**当前状态**：MT 版骨架（5 段 guide 串链、566 帧、MJ 替换）已搭好并做简单测试，用户反馈可用；**未全片验证**。viggle 版（12 段、124 帧窗、split 开）用户反馈**全程无劣化**（实测）。

相关：提示词写法 `motion-transfer.md`；窗口数学与接缝 `long-video-windowing.md`；替换类 `editing-and-replacement.md`。

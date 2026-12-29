# MT2 动作迁移 · 分段提示词与长视频解窗

> 2026-12-28 实测沉淀。适用 LoRA：`minimax_h3_motion_transfer_v2.0_ref2va_fro99.safetensors`（395MB，推荐；原版 r64 1.24GB），强度 1.0。
> 与既有文件的关系：动作链写法沿用 `motion-transfer.md` 路线 B 的六段结构；窗口数学与每段自含沿用 `long-video-windowing.md`；**节点接线以本文第三节为准**（不要照搬 `long-video-workflow-build.md` 里 v1.0 AddGuide 串链）。项目落地手册见 `MT2长视频工作流/agent.md`。

## 一、MT2 和 v1.0 的接线分野（先判再动笔）

| | v1.0 Guide Latents | v1.0 TARA 路线 | **v2.0（本文）** |
|---|---|---|---|
| 引导视频进入方式 | `MiniMaxH3AddGuide.image`（guide latents），**`ref_videos` 断开** | 原生 `ref_videos.ref_video_0` | 原生 `ref_videos.ref_video_0` |
| 训练时带 TARA | 否 | 是 | **否**（推理期可挂 TARA 补时序） |
| 条件组织 | 1 条 cond + N 个 AddGuide 串链，`frame_idx` 绝对帧起点，`split=false` | N 条 cond | **N 条 cond + KJ `ConditioningMultiCombine`，`split=true`** |
| 触发词 | 首行 `motion_transfer:` | 首行 `motion_transfer:` | 首行 `motion_transfer:` |
| 提示词写法 | 路线 B（按先/接着/然后写动作链） | 路线 A（零白描 + 七维归属） | **路线 B 的动作链 + 严格控长 + 「想保留什么给参考图」** |

官方原话：v2.0 训练时**没有 guide latents**，单独跑时间对齐弱；与 AddGuide 硬互斥（`temporal_layout` 检测到 keyframes 直接抛错）。v1.0 的 AddGuide 串链法**不可套到 v2.0**。

## 二、MT2 分段提示词（动作迁移专用，不写长）

### 2.1 长度与分配

- **每窗 1200–1400 字**（实测 5 窗 1223–1359 字）；**硬上限 1600 字**。
- 一段只描述这一窗 `[k·D, k·D+L)` 里**真实可见**的动作；一份全片提示词喂所有窗 = 每窗把全片演一遍（`long-video-windowing.md` §11 实测）。
- 固定段（`subject_definitions` / `summary` / `retention_analysis` / 收尾句）全窗**逐字一致**；只换 `detailed_description` 的动作链。
- 禁跨窗引用（「承接上一段」「如上」「下一镜」）；禁 markdown 装饰符；禁裸否定；`<Picture N>` 只进 `subject_definitions`；已定义对象一律回指 `<Subject N>`。

### 2.2 六段结构（首行触发词 + 声音两段 N/A）

```
motion_transfer:
subject_definitions:
<Subject 1> 是 <Picture 1> 正侧背多视角展示的同一位{角色}：{外观逐项，只写图里有的}。
<Subject 2> 是 <Picture 2> 展示的{道具}：{关键结构/比例/材质}。
<Subject 3> 是 <Picture 3> 的{环境}：{描述式一句}。
<Video 1> 是本段动作、时序、道具轨迹及机位的来源。

summary:
[reference generation] <Subject 1> 在 <Subject 3> 持 <Subject 2> {本段剧情一句}，动作次序、节奏、朝向和取景取自 <Video 1>。

retention_analysis:
<Subject 1>: fully_preserved - {脸部/发型/服装关键件}取自 <Picture 1>。
<Subject 2>: fully_preserved - {关键结构}取自 <Picture 2>。
<Subject 3>: fully_preserved - {环境关键件}取自 <Picture 3>。
<Video 1>: attribute_transfer - 迁移全身动作、双手握点、道具走向、视线、时间节奏、景别、透视和机位。表演者由 <Subject 1> 取代。

detailed_description:
[Shot 1] {风格}，竖屏。<Subject 3> {一句环境}。<Subject 1> 先{动作1}；接着{动作2}；然后{动作3}；随后{动作4}；最后{动作5}。
[Shot 2] At MM:SS.mmm, 硬切……{仅本窗确有硬切时写本窗内真实相对时刻}
{收口句：每帧景别、朝向和机位依照 <Video 1>，动作覆盖整段时长。}

overall_soundscape:
N/A

non_diegetic_music:
N/A
```

- 官方 v2 模板示例写 `<Subject 1>: attribute_transfer` / `<Video 1>: partially_preserved`；本链路 464 帧实测用 `<Subject>: fully_preserved` + `<Video 1>: attribute_transfer` 稳定，沿用后者。
- 两段声音写 `N/A`：工作流沿用源片音轨或静音，不生成对白/配乐。

### 2.3 动作链四条硬要求

1. **写明替换对象**：「`<Video 1>` 里那位红衣人」而非「主角」；`retention_analysis` 里 `<Video 1>: attribute_transfer`、主角 `fully_preserved`。
2. **只写看见的，按先后串 4–6 拍**：先/接着/然后/随后/最后；写明**谁持物、何时松手、什么离画**（漏写「手离画不回来」会让手一直留在画面里）。
3. **源片外观件完全不提**（提名字会回流）；**想保留什么就给它一张参考图并单独建 `<Subject>`**（logo、配饰、车辆、场景都可能无参考即变或消失），每镜再点名。
4. **文字权重比 v1.0 高**：提示词过长会压过视频参考；只留身份、动作链与保留分析，删纯氛围形容词。

## 三、长视频解窗与节点接线（单上传 + 帧裁 + 多条件）

1. 帧数一律 `17n+5`：`T = round(秒×24)` 后 `T += (5 − T%17)%17`；提交前打印「秒数 → 帧数」并断言。
2. `L = context_length`（本机 124）、`O = context_overlap`（39）、`D = L − O`（85）、`N = (T−L)/D + 1`，断言 `(T−L)%D == 0`。窗口起点 `k·D`，各取 `[k·D, k·D+L)`。
3. **只上传一次、只解码一次、按帧裁**：`LoadVideo` → `GetVideoComponents`（一次出全片 IMAGE 批）→ N× `ImageFromBatch(batch_index=k·D, length=L)` → 各窗口 `Ref2VA.ref_videos.ref_video_0`。不按秒裁（`Video Slice` 受 PTS/time_base 影响，换源易差 1–2 帧）。
4. **N 条 cond + KJ 合并**：每个窗口一条 `MiniMaxH3ReferenceToVideo`（prompt = 本窗分段提示词，ref_images = 全部参考图，ref_videos = 本窗帧裁），按时间序接 `ConditioningMultiCombine(inputcount=N, operation=combine, conditioning_1..N)` → `BasicGuider`。
5. `MiniMaxH3ContextWindows`：`context_length=L`、`context_overlap=O`、**`split_conds_to_windows=true`**（N>1 时按 region 把第 k 条 cond 分给第 k 窗）；`ref_images.ref_image_0` / `ref_videos.ref_video_0` 键名写全。
6. 改任何工作流前先读当前文件、只定点改、**另存新文件**；不要改用户已定的模型/LoRA/VAE/CLIP 名称（RH 与本地不同）。

## 四、TARA 可选项（默认不挂）

- 绝大多数环境（含 RH）没有 `TARAH3TemporalAlignment` 节点，**默认工作流不带 TARA 即可运行**；官方措辞是「推荐，但可不挂」。
- 仅当用户显式装了 TARA-H3 且出现动作提前/滞后时补挂：`TARAH3TemporalAlignment(model ← 任务 LoRA 输出, 输出 → guider)`，参数 `motion_video_index=1`、`strength=2`、`window_seconds=0.2`、`falloff_seconds=0.25`、`max_penalty=10`、`attention_backend="auto (fastest)"`、`reference_mode="redistribute (any LoRA)"`、`reference_mass=0.8`（动作跟不上 → 1.0；源片体型回流 → 0.6）。
- 链路里的 `MiniMaxH3MemoryEfficientSageAttentionPatch` 必须 bypass，否则 TARA 时间惩罚静默失效；TARA 与 AddGuide 硬互斥。TARA 只补时间对齐，不解决替换错对象、缺参考图。

## 五、交付前自检

- [ ] 帧数断言与 `(T−L)%D==0`；每窗 `batch_index + length ≤ T`，源片帧足够。
- [ ] 每段 ≤1600 字（目标 1200–1400）；首行 `motion_transfer:`；六段齐全；声音两段 `N/A`。
- [ ] 固定段逐窗一致；无跨窗引用、裸否定、markdown 装饰符；`<Picture N>` 只在定义段。
- [ ] `ConditioningMultiCombine.inputcount == N`，`operation=combine`，顺序正确；`split_conds_to_windows=true`。
- [ ] 模型/LoRA/参考图清单未误改；画质判定必须按精确帧 `select=eq(n,K)` 亲眼看，指标只作旁证。

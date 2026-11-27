---
videomd: 1
part: remake
tokens: 13310
---

## 复刻方案

### 照着做

这条属于「AI 商品广告」。按下面的顺序做，每步要的细节在后面对应的小节里。

1. **写内容**：照原片的 20 段顺序写自己的版本（叙事线在「内容与结构」）
2. **备素材**：画面里的真实素材（Logo/品牌标识）要拿到原文件，清单见「要准备的素材」；商品、Logo 等参考图见「复刻要准备的参考素材」
3. **AI 生成**：10 次生成（共 57 秒），每次连着出几个镜头。每个镜头给一张原片画面定构图（已擦掉字幕，在 `remake/refs/`），换进去的人、动物、商品各给一张参考图，提示词按镜头顺序写动作
4. **按模型改提示词**：每段的草稿已按 MiniMax H3 / H3 Max 的分镜、素材标签和声音字段排好；生成前对照它的提示词指南细化（或运行 `rea-video plan <拆解目录> --rewrite-prompts` 自动重写进 `remake/prompts.json`）
5. **动效画面**：让 agent 出一版能改的工程，在它上面换文字和画面，不要从零写；第一版只是起点，和原片差在哪见「代码合成」
6. **配音**：原片是 TTS 配音；自己录或用 TTS 配；语气照「表演与情绪」
7. **剪辑**：按分镜表的顺序和时长剪，原片 41 个镜头、平均 1.4 秒一刀；7 处转场在「剪辑」
8. **字幕和花字**：字幕导入 `packaging/subtitles.srt` 换成自己的话，样式：黑字、白描边；花字 2 处、贴纸/动图 6 处；时间和样式在「剪辑包装层」
9. **音效**：25 处，按「声音」里的时间点从音效库找同类的放上
10. **拼回对照**：做好的镜头交给 agent 拼回原时间线（没做的先用原片占位），出一条和原片并排的对比片

**2D 动画 6 镜 + 3D 渲染 30 镜 + AI 视频 3 镜 → 10 个生成单元、10 次 MiniMax H3 / H3 Max 调用；代码渲染/录屏 2 镜 → 1 个代码工程（2 段）**

### 生成单元

- **生成方式**：关键帧参考，一次出多个镜头

| 段 | 镜头 | 时间 | 时长 | 要准备 |
|---|---|---|---|---|
| G1 | #1–#4 | 0.0–8.5s | 8.5s | 参考图 |
| G2 | #5–#8 | 8.5–14.9s | 生成 7s，剪到 6.4s | 参考图 |
| G3 | #9–#12 | 14.9–18.5s | 3.6s | 参考图 |
| G4 | #13–#15 | 18.5–24.1s | 5.6s | 参考图 |
| G5 | #16–#19 | 24.1–31.5s | 生成 8s，剪到 7.4s | 参考图 |
| G6 | #20–#23 | 31.5–38.3s | 6.8s | 参考图 |
| G7 | #24–#26、#28 | 38.3–41.4s、42.3–42.8s | 3.5s | 参考图 |
| G8 | #29–#32 | 42.8–46.7s | 3.9s | 参考图 |
| G9 | #33–#35、#37 | 46.7–48.9s、49.5–50.8s | 3.5s | 参考图 |
| G10 | #38–#41 | 50.8–58.9s | 生成 9s，剪到 8.1s | 参考图 |

**这样分段的原因**

- 分组：连着的镜头尽量放进同一次生成，单次 ≤10 秒、≤4 个镜头；段太长时优先在换场景处切开
- 输入：这个模型也能吃参考视频，这里用多张关键帧图：每个镜头给一张关键帧图定构图和外观，换进去的东西各给参考图
- 声音：模型可以同时生成动作音效和环境声；口播建议单独 TTS 再混进去，方便改文案和卡时间
- 包装层：生成镜头上的文字标注、字幕、花字、贴纸属于后期包装，不写进提示词；原片参考上带着的已擦掉，生成后按「剪辑包装层」的时间轴叠回

**先做的图（39 张）**

要换人、换物或改成逐镜图生视频时，按下表准备每个镜头的首帧图：

| 镜头 | 用途 | 怎么做 | 参考图 | 存成 |
|---|---|---|---|---|
| #1 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_001_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot001.png` |
| #2 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_002_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot002.png` |
| #3 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_003_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot003.png` |
| #4 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_004_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot004.png` |
| #5 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_005_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot005.png` |
| #6 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_006_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot006.png` |
| #7 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_007_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot007.png` |
| #8 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_008_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot008.png` |
| #9 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_009_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot009.png` |
| #10 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_010_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot010.png` |
| #11 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_011_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot011.png` |
| #12 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_012_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot012.png` |
| #13 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_013_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot013.png` |
| #14 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_014_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot014.png` |
| #15 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_015_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot015.png` |
| #16 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_016_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot016.png` |
| #17 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_017_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot017.png` |
| #18 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_018_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot018.png` |
| #19 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_019_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot019.png` |
| #20 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_020_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot020.png` |
| #21 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_021_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot021.png` |
| #22 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_022_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot022.png` |
| #23 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_023_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot023.png` |
| #24 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_024_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot024.png` |
| #25 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_025_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot025.png` |
| #26 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_026_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot026.png` |
| #28 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_028_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot028.png` |
| #29 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_029_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot029.png` |
| #30 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_030_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot030.png` |
| #31 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_031_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot031.png` |
| #32 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_032_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot032.png` |
| #33 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_033_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot033.png` |
| #34 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_034_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot034.png` |
| #35 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_035_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot035.png` |
| #37 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_037_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot037.png` |
| #38 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_038_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot038.png` |
| #39 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_039_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot039.png` |
| #40 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_040_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot040.png` |
| #41 | 首帧图 | 文生图（或垫原片首帧做构图参考图生图） | `shots/shot_041_first.jpg`（原片首帧：构图与画风对照） | `remake/redrawn/shot041.png` |

- **#1 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：开场：二维橘熊从画面下方向上探出，纸纹蓝底，手绘白框。
- **#2 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D毛绒角色底上弹出汪汪队海报，再切到「容易破坏专注力」。
- **#3 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：黄色3D角色背对镜头，中间贴小猪佩奇海报。
- **#4 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：虚化底上套了一个录像取景框，佩奇海报仍在中间，字幕给「容易学坏」。
- **#5 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D丛林场景，中间弹出超级宝贝JOJO海报。
- **#6 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：JOJO海报卡在3D角色之间的短过渡。
- **#7 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：室内3D角色从两侧入画，JOJO海报居中，字幕写坏习惯。
- **#8 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D粉猪侧脸，中间竖条戴安娜海报滑成方卡。
- **#9 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：戴安娜海报短切。
- **#10 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D角色虚化，戴安娜方卡居中，字幕「爱发脾气」。
- **#11 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：蓝鸟和黄角色夹着戴安娜海报。
- **#12 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：绿色场地底，奶龙海报入画，大字点名第五部。
- **#13 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：米色印花墙前，奶龙海报配「全是网络烂梗」。
- **#14 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：两只3D鸟夹着奶龙海报，字幕说孩子容易模仿。
- **#15 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：同一对3D鸟，海报换成工程车四兄弟。
- **#16 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D室内，工程车海报，字幕写画面闪、伤眼睛。
- **#17 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：工程车海报收束，准备转到白榜。
- **#18 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：二维黄鹿大脸充满黄底，布鲁伊卡片从下方升入。
- **#19 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：布鲁伊卡片居中，字幕写治愈、教情绪管理。
- **#20 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：横屏儿童科普片头：浅蓝底均匀铺满浅青白水滴图案，中央一张竖版圆角白边卡片，橙粉放射渐变背景上站着三名无描边光滑3D卡通角色——上方红发男孩举手比V、左下蓝皮肤小角色、右下粉紫双马尾女孩，卡片顶有螺丝钉Logo，柔和正面光，轻微边缘辉光，干净高饱和
- **#21 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：竖屏儿童科普片头，中央圆角竖卡，橙粉放射渐变底，上方红发3D卡通男孩举手比耶，下方蓝发男孩与粉紫双马尾女孩并排微笑，中间黄色螺丝钉Logo，无黑色描边的光滑3D卡通材质，浅蓝天空背景配白云，卡片下方大号黑边中文标题与英文副标题，柔和正面光，高饱和明快
- **#22 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：竖屏儿童科普片头，中央圆角竖卡，橙粉放射渐变底，上方红发3D卡通男孩举手比耶，下方蓝发男孩与粉紫双马尾女孩并排微笑，中间黄色螺丝钉Logo，无黑色描边的光滑3D卡通材质，浅蓝天空背景配白云，卡片下方大号黑边中文标题与英文副标题，柔和正面光，高饱和明快
- **#23 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：二维群像底，蓝色小考拉卡片滑到中央。
- **#24 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D楼梯场景，卡片从黑场切成《雨果带你看世界》海报。
- **#25 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：黄角色和蓝鸟看着雨果海报。
- **#26 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：雨果海报居中，3D角色在两侧。
- **#28 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D病房场景短切，米奇海报居中。
- **#29 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：两只3D角色夹着米奇海报，字幕写锻炼数学逻辑。
- **#30 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：米奇海报停留在3D场景上。
- **#31 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D黄鹿跑过，巴巴爸爸海报弹入。
- **#32 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D粉羊和蓝兔坐在桌边，巴巴爸爸海报居中。
- **#33 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：巴巴爸爸海报继续停在3D餐桌上。
- **#34 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D船舱，莎拉与乖乖鸭海报亮起。
- **#35 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：海报短闪。
- **#37 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：暗色星球背景前，莎拉海报配「适合英语启蒙」。
- **#38 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：扁平白绿底，小鼠波波绘本封面居中，小角色从左下走过。
- **#39 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：3D黄鹿在书房里侧身说话，一只手伸出，字幕总结红蓝榜。
- **#40 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：二维黄鹿站在讲台后，三支话筒，表情紧张。
- **#41 首帧图（文生图（或垫原片首帧做构图参考图生图））**
  - 图片提示词：二维黄鹿躲到讲台后面，字幕「公益分享给你」。

**G1 · 镜头 #1–#4 · 8.5s**

- 参考图：原片镜头 #1、#2、#3、#4 的画面（擦掉字幕）
- 表演 #1（看点）：得意 · 眯眼微笑（先配音再驱动，见「表演与情绪」）
- 表演 #2：平静（轻） · 左：双眼闭合、嘴角上扬；右：双眼睁开看镜头、嘴角微扬（首帧定表情，见「表演与情绪」）
- 表演 #3：平静（轻） · 圆眼向前，嘴部为固定微笑造型几乎无变化（首帧定表情，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 1>)
[Shot 2] At 00:01.533, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): left character eyes closed smiling; right character eyes open looking forward; both standing upright with minimal sway (composition: <Picture 2>)
[Shot 3] At 00:04.566, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): holds card at chest, slight head and shoulder sway as card levels from tilted to upright (composition: <Picture 3>)
[Shot 4] At 00:06.899, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G2 · 镜头 #5–#8 · 6.4s**

- 参考图：原片镜头 #5、#6、#7、#8 的画面（擦掉字幕）
- 表演 #5：开心（轻） · JOJO 大眼微笑看镜头，两侧孩子笑脸（首帧定表情，见「表演与情绪」）
- 表演 #6：开心（轻） · JOJO 大眼微笑看镜头，两侧孩子笑脸（首帧定表情，见「表演与情绪」）
- 表演 #7：无奈（轻） · 眉微垂、嘴角略下压、侧脸看向中心卡片（首帧定表情，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): JOJO center in running pose with open arms and smile; siblings and parents posed smiling behind (composition: <Picture 1>)
[Shot 2] At 00:03.333, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): JOJO center in running pose with open arms and smile; siblings and parents posed smiling behind (composition: <Picture 2>)
[Shot 3] At 00:03.633, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): slightly drooped brows, corners of mouth pressed down, head turned toward center card; body mostly still (composition: <Picture 3>)
[Shot 4] At 00:04.766, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G3 · 镜头 #9–#12 · 3.6s**

- 参考图：原片镜头 #9、#10、#11、#12 的画面（擦掉字幕）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 1>)
[Shot 2] At 00:00.200, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 2>)
[Shot 3] At 00:00.667, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 3>)
[Shot 4] At 00:01.700, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G4 · 镜头 #13–#15 · 5.6s**

- 参考图：原片镜头 #13、#14、#15 的画面（擦掉字幕）
- 表演 #13：开心（中） · 眼睛弯成笑眼，嘴巴大张露齿（首帧定表情，见「表演与情绪」）
- 表演 #15：好奇（轻） · 大眼睁圆看向中间卡片，嘴部微张/闭合变化（首帧定表情，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (moderate, not exaggerated): eyes squinted in a smile, mouth wide open showing teeth; both arms raised outward while standing on a yellow round platform (composition: <Picture 1>)
[Shot 2] At 00:01.033, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 2>)
[Shot 3] At 00:02.966, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): wide round eyes looking at center card; slight body sway and head turn toward the card (composition: <Picture 3>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G5 · 镜头 #16–#19 · 7.4s**

- 参考图：原片镜头 #16、#17、#18、#19 的画面（擦掉字幕）
- 表演 #18：平静（轻） · 大眼看镜头，嘴角略下弯或一侧牵动，偶有眨眼（首帧定表情，见「表演与情绪」）
- 表演 #19：开心（中） · 双眼圆睁看向镜头略偏右，嘴角上扬张嘴笑（首帧定表情，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 1>)
[Shot 2] At 00:02.300, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 2>)
[Shot 3] At 00:02.933, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): large eyes looking at camera, slight mouth corner pull; body gently sways (composition: <Picture 3>)
[Shot 4] At 00:05.300, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (moderate, not exaggerated): eyes wide looking slightly right of camera, mouth open in a smile; left paw raised in a wave, right leg stepped forward in a mid-run pose (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G6 · 镜头 #20–#23 · 6.8s**

- 参考图：原片镜头 #20、#21、#22、#23 的画面（擦掉字幕）
- 表演 #21：开心（轻） · 三人均微笑看向镜头，红发男孩张嘴笑，女孩嘴角上扬（首帧定表情，见「表演与情绪」）
- 表演 #22：开心（轻） · 三人均微笑看向镜头，红发男孩张嘴笑，女孩嘴角上扬（首帧定表情，见「表演与情绪」）
- 表演 #23（看点）：开心（中） · 双眼眯起弯月、嘴角大幅上扬露齿、眉上扬（首帧定表情，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera, light-blue teardrop pattern background stays still, a vertical character card pops up from bottom center with a slight scale-up then holds, characters remain posed, title text fades in at bottom, no camera move (composition: <Picture 1>)
[Shot 2] At 00:02.233, the camera cuts to: Static shot, three Screw Nut kids hold V-sign and side-by-side smiles with tiny idle motion, rain keeps falling, titles fixed, brief hold then cut. Acting (very subtle, barely visible): all three smile toward camera; red-haired boy keeps one hand raised in a V-sign, others hold upper-body pose (composition: <Picture 2>)
[Shot 3] At 00:03.000, the camera cuts to: Continue same locked title card, characters remain anchored, rain continues, bilingual titles stay, no new motion until end. Acting (very subtle, barely visible): all three smile toward camera; red-haired boy keeps one hand raised in a V-sign, others hold upper-body pose (composition: <Picture 3>)
[Shot 4] At 00:03.433, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (moderate, not exaggerated): two elderly cartoon men hold hands, eyes squinted in smiles, mouths open grinning; bodies sway side to side with alternating foot taps while the surrounding crowd waves and cheers (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G7 · 镜头 #24–#26、#28 · 3.5s**

- 参考图：原片镜头 #24、#25、#26、#28 的画面（擦掉字幕）

- 这几镜在成片里被插入画面隔开：连着生成，剪辑时把插入画面放回去
- 表演 #25：好奇（轻） · 大眼朝向中央卡片，几乎无表情变化（首帧定表情，见「表演与情绪」）
- 表演 #26：好奇（轻） · 大眼朝向中央卡片，几乎无表情变化（首帧定表情，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 1>)
[Shot 2] At 00:01.467, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): both characters face the center card with large eyes; only tiny anchored head/body micro-motion (composition: <Picture 2>)
[Shot 3] At 00:02.167, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): both characters face the center card with large eyes; only tiny anchored head/body micro-motion (composition: <Picture 3>)
[Shot 4] At 00:03.034, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G8 · 镜头 #29–#32 · 3.9s**

- 参考图：原片镜头 #29、#30、#31、#32 的画面（擦掉字幕）
- 表演 #31：开心（中） · 侧脸可见圆眼张大、嘴角上扬（首帧定表情，见「表演与情绪」）
- 表演 #32：好奇（轻） · 双眼圆睁看向中间封面卡，嘴部闭合微张（首帧定表情，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 1>)
[Shot 2] At 00:00.733, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 2>)
[Shot 3] At 00:01.433, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (moderate, not exaggerated): round eyes open, mouth corners up; runs forward along track holding a book (composition: <Picture 3>)
[Shot 4] At 00:03.400, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): both characters face the center card with round open eyes and slight head tilts; bodies remain seated and anchored (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G9 · 镜头 #33–#35、#37 · 3.5s**

- 参考图：原片镜头 #33、#34、#35、#37 的画面（擦掉字幕）

- 这几镜在成片里被插入画面隔开：连着生成，剪辑时把插入画面放回去
- 表演 #33：平静（轻） · 圆眼看向中央卡片，表情平稳（首帧定表情，见「表演与情绪」）
- 表演 #34：平静（轻） · 圆眼看向中央卡片，表情平稳（首帧定表情，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): green round character on the left faces center card, right hand raised pointing toward the card, slight head nod (composition: <Picture 1>)
[Shot 2] At 00:00.667, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom.Acting (very subtle, barely visible): green round character on the left faces center card, right hand raised pointing toward the card, slight head nod (composition: <Picture 2>)
[Shot 3] At 00:02.100, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 3>)
[Shot 4] At 00:02.233, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G10 · 镜头 #38–#41 · 8.1s**

- 参考图：原片镜头 #38、#39、#40、#41 的画面（擦掉字幕）
- 表演 #39（看点）：热情（中） · 张嘴（先配音再驱动，见「表演与情绪」）
- 表演 #40：紧张（中） · 眼神躲闪（先配音再驱动，见「表演与情绪」）
- 表演 #41（看点）：害羞 · 只露半边脸（先配音再驱动，见「表演与情绪」）

提示词草稿（已按 MiniMax H3 / H3 Max 的格式排好，生成前核对后写进 remake/prompts.json）：

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Horizontal 16:9; soft frontal light, neutral tones, background clearly blurred.
[Shot 1] Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 1>)
[Shot 2] At 00:02.933, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 2>)
[Shot 3] At 00:04.366, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 3>)
[Shot 4] At 00:05.599, the camera cuts to: Locked camera. A hand-drawn white frame stays put. A rounded poster card pops into the center and holds. A big caption appears at the bottom. (composition: <Picture 4>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**MiniMax H3 / H3 Max 的提示词写法**

- **结构**：分字段写：integrated_multimodal_description:（画面和动作）→ overall_soundscape:（环境声和音效，1–4 句）→ non_diegetic_music:（配乐的乐器和速度，1–3 句，没有写 N/A）。两个声音字段不要留空，留空容易出多余的人声
- **语言**：提示词用英文；台词和画面文字保留原语言
- **长度**：7000 字符以内
- **多镜头和时间**：「[Shot 1] …」不带时间；后面的镜头写「[Shot 2] At 00:03.500, the camera cuts to...」，用单个递增的时间点，不用时间段。叠化和淡入淡出只在需要时写
- **参考素材怎么指代**：标记 <Subject N>、<Picture N>、<Video N>、<Audio N>；参考生成的提示词分六段：subject_definitions、summary、retention_analysis、detailed_description、overall_soundscape、non_diegetic_music，并标明保留程度（fully_preserved / partially_preserved / attribute_transfer / weak_reference）。托管 API 也收白话写法（"following the motion in reference video 1"）
- **台词和声音**：说话人编号 (S1)、(S2)，台词放在 <d>[English] I get off at the next station.</d> 里，语气和动作写在标签外；旁白写 "says in an off-screen voiceover" 并说明嘴闭着。英文双引号在这里表示画面上的文字，不是台词。台词里不要用省略号
- **不想要的内容**：没有负面字段；列禁止项会把这些概念带进画面，用正面描述
- **运镜**：自然语言
- **首帧 / 首尾帧模式下写什么**：第一行写对齐句，再空一行：图生视频 "For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced."；首尾帧把 <Picture N> 对到具体秒数。帧模式和参考模式不能混用
- **帧图和参考图**：图片边长 256–5760 px，宽高比 0.4–2.5，30 MB 以内；参考最多 9 图、3 段视频（共 15 秒）、3 段音频
- **自动改写**：只有 H3 Max 有 prompt_expansion_mode（disabled / balanced / quality），要精确控制就设 disabled
- **注意**：
  - 带音频参考时容易说错人，把台词绑到看得见的动作上

### 代码合成

让编程能力强的模型（如 Claude Opus 5.5 及以上、Gemini 4 系列）写代码重做成一个工程，可以参考 HyperFrames、Remotion 这类 HTML 视频框架：切点、转场和每镜关键帧照「节奏与关键帧」，版式、配色和元素照下面的场景；文字、界面 100% 可控，改文案只改数据。

`rea-video code-remake <拆解目录>` 只出一版快速草稿：按每个场景的采样点 / 抠图、运动和背景光渲染出 `code/remake.mp4` 并打分。粒子、点云、数据可视化这类暗底图形能接近原片；插画角色的动作和形变转场出不来。

- 段1：镜头 #27（41.4–42.3s）
- 段2：镜头 #36（48.9–49.5s）

画面做法（按工具测得的画面类型）：
- 文字动效：逐词/逐字 spring() 进场（位移+缩放+透明度），强调词加色块；字体、字号、行距按画面量

| 镜头 | 时间 | 做法 | 画面 | 运镜 | 主色 | 画面文字 |
|---|---|---|---|---|---|---|
| #27 | 41.4–42.3s | 文字动效 | 水果剪贴底，米奇妙妙屋海报入画。 | 固定 | 黄、橙 | 5米奇妙妙屋 / 5 Mickey Wonderful House / 第二季 |
| #36 | 48.9–49.5s | 文字动效 | 莎拉海报缩放的短刀。 | 固定 | 白、橙 | 画面柔和 / Soft picture / SARAH |

**画面场景**（镜头内画上去的东西整体换了位置或形状就算新场景。`frames/` 里每个场景有首 / 中 / 尾原尺寸帧，`scene_XX_layer.png` 是中间帧画上去的那一层（背景和文字已去掉，透明度按突出程度），`frames/points/scene_XX.json` 是从这一层取的采样点，每行 `x y r g b a`，x、y 是 0–1 坐标；按这些摆粒子、描线或重画图形，不用照文字描述去猜形状。`frames/scenes.json` 的 `track` 是这一层的重心和散开程度随时间的变化）

| 场景 | 镜头 | 时间 | 底色 | 背景光 | 前景颜色 | 块数 | 范围 (x0 y0 x1 y1) | 运动 |
|---|---|---|---|---|---|---|---|---|
| scene_01 | #36 | 48.9–49.5s | #1e150e | #c1d8dc，中心 (0.51, 0.36)，半径 0.20 | #def4fb #a49e96 #635e59 | 19 | 0.07 0.04 0.93 0.94 | 逆时针转 0.6°/s |

做完用 `rea-video compare 原片 成片 --scenes frames/scenes.json -o 对比目录` 打分（两边各按自己的底色取前景，换了底色也能比），按 `compare_worst.jpg` 先改分数最低的场景。

逐镜动效时间轴（工具测量：位置是占画面宽高的百分比，颜色是元素稳定后的取色；配合关键帧条看）

**动效 #27 41.4–42.3s · 0 个**

- 没有测到元素运动（静止画面或只有细微变化）

**动效 #36 48.9–49.5s · 0 个**

- 没有测到元素运动（静止画面或只有细微变化）

### 画面里的真实素材（必须拿到原文件）

共 6 个镜头、12.33s（21%）的画面里有真实素材（录屏、截图、照片、嵌入视频），模型生成替代不了：

- **Logo/品牌标识**（画面局部），画面中部叠入的Bluey/布鲁伊官方风格标题Logo与角色宣传静帧卡：镜头 #18，共 2.4s
- **Logo/品牌标识**（画面局部），布鲁伊 Bluey 海报静帧：镜头 #18，共 2.4s
- **Logo/品牌标识**（画面局部），卡片右上角「布鲁伊 Bluey」官方中英 logo：镜头 #19，共 2.1s
- **Logo/品牌标识**（画面局部），布鲁伊海报：镜头 #19，共 2.1s
- **Logo/品牌标识**（画面局部），蓝色小考拉 Penelope 海报，考拉抱苹果的三维静帧：镜头 #23，共 3.4s
- **Logo/品牌标识**（画面局部），封面卡上的 Disney 与米奇妙妙屋第二季官方标题/角色插画：镜头 #27，共 0.9s
- **Logo/品牌标识**（画面局部），米奇妙妙屋海报：镜头 #27，共 0.9s
- **Logo/品牌标识**（画面局部），莎拉与鸭海报：镜头 #36，共 0.6s
- **Logo/品牌标识**（画面局部），Maisy's Bedtime 绘本封面：镜头 #38，共 2.9s

### 复刻要准备的参考素材

这些镜头的画面是生成或拍摄出来的，下面是画面里出现、复刻时应作为参考图 / 道具准备的东西（不是嵌入的真实像素）：

- **Logo/品牌参考**，中心《汪汪队立大功 PAW PATROL》第二季海报/封面卡片（含莱德与狗狗角色群像）：镜头 #2，共 3.0s
- **Logo/品牌参考**，汪汪队立大功海报静帧，圆角白边卡片：镜头 #2，共 3.0s
- **Logo/品牌参考**，卡片上的 Peppa Pig 品牌Logo与小猪佩奇中英标题、全家插画及 © LTD/Ent. One UK Ltd 2003 版权字：镜头 #3，共 2.3s
- **Logo/品牌参考**，小猪佩奇英文版海报静帧：镜头 #3，共 2.3s
- **Logo/品牌参考**，中心小猪佩奇官方封面插画与Peppa Pig标志、©ABD Ltd/Ent. One UK Ltd 2003 版权字样：镜头 #4，共 1.6s
- **Logo/品牌参考**，小猪佩奇海报仍贴在画面中央：镜头 #4，共 1.6s
- **Logo/品牌参考**，超级宝贝JOJO第二季海报：镜头 #5，共 3.3s
- **Logo/品牌参考**，超级宝贝JOJO海报：镜头 #7，共 1.1s
- **人物/场景参考图**，Love Diana封面中央真实女孩半身照片（金发双马尾、举手微笑）：镜头 #8，共 1.6s
- **人物/场景参考图**，背景虚化粉红毛绒玩偶实拍纹理（非主体）：镜头 #8，共 1.6s
- **人物/场景参考图**，小公主戴安娜海报，含真人女孩照片：镜头 #8，共 1.6s
- **商品参考图**，中央 Love Diana / 小公主戴安娜竖版封面图（含真实儿童写真+底部2D卡通角色条），作为静帧贴图嵌入：镜头 #9，共 0.2s
- **Logo/品牌参考**，封面上的 Love Diana 粉红心形品牌 Logo 与中文「小公主戴安娜」：镜头 #9，共 0.2s
- **Logo/品牌参考**，卡片上的 Love Diana 标志与中文「小公主戴安娜」：镜头 #10、#11，共 1.5s
- **人物/场景参考图**，戴安娜真人照片海报：镜头 #10，共 0.5s
- **人物/场景参考图**，戴安娜海报：镜头 #11，共 1.0s
- **商品参考图**，居中 Love Diana 海报卡上的真人金发女孩举手照片及品牌 Logo/卡通条，为贴入的平面素材：镜头 #12，共 1.9s
- **Logo/品牌参考**，卡片上的 Love Diana 粉红心形 Logo 与中文标题：镜头 #12，共 1.9s
- **Logo/品牌参考**，奶龙爆笑嘉年华海报：镜头 #12，共 1.9s
- **Logo/品牌参考**，奶龙海报：镜头 #13、#14，共 3.0s
- **Logo/品牌参考**，工程车四兄弟海报：镜头 #15，共 2.6s
- **Logo/品牌参考**，工程车海报：镜头 #16，共 2.3s
- **Logo/品牌参考**，螺丝钉海报：镜头 #20、#21，共 3.0s
- **Logo/品牌参考**，卡片中部黄色「螺丝钉」品牌 Logo 与吉祥物图标：镜头 #21、#22，共 1.2s
- **Logo/品牌参考**，What's the Big Idea 海报：镜头 #24，共 1.5s
- **Logo/品牌参考**，雨果带你看世界海报：镜头 #26，共 0.9s
- **Logo/品牌参考**，封面左上角 Disney 标志与「米奇妙妙屋」中文标题、第二季字样：镜头 #28，共 0.5s
- **Logo/品牌参考**，封面卡上的 Disney 标志与《米奇妙妙屋》中文标题/第二季字样：镜头 #29、#30，共 1.4s
- **Logo/品牌参考**，米奇妙妙屋海报：镜头 #29，共 0.7s
- **Logo/品牌参考**，新巴巴爸爸海报：镜头 #31，共 2.0s
- **Logo/品牌参考**，巴巴爸爸海报：镜头 #32，共 0.5s
- **Logo/品牌参考**，莎拉与乖乖鸭海报：镜头 #34，共 1.4s
- **人物/场景参考图**，虚化暗色室内书架/家具背景（可能为实拍或库存图经模糊处理）：镜头 #37，共 1.3s
- **Logo/品牌参考**，莎拉与鸭海报：镜头 #37，共 1.3s
- **商品参考图**，《Maisy's Bedtime》实体绘本封面插画（红底白鼠躺床），出现在前序/转场镜头中作为道具或贴图：镜头 #39，共 1.4s

### 表演与情绪

情绪写进提示词时用看得见的表情和动作，不写「开心」「难过」这类词，幅度宁小勿大（强情绪词容易出面具脸、假笑）；首帧图先把表情做到位；有台词的镜头先做有语气的配音，再让画面跟着声音演。AI 生成的镜头，下面的「表情」「动作」已经写进生成单元的提示词。

**全部 22 镜**

| 镜头 | 谁 | 情绪（强度） | 表情 | 动作 / 变化 | 语气 | 复刻怎么做 |
|---|---|---|---|---|---|---|
| #1 | 二维橘熊 | 得意 ★看点 | 眯眼微笑 | 双臂微抬 | 女声旁白：动画片黑榜，建议不看 | 先配音再驱动 |
| #2 | 左侧红帽粉色角色 + 右侧紫毛粉色角色 | 平静（轻） | 左：双眼闭合、嘴角上扬；右：双眼睁开看镜头、嘴角微扬 | 双角色直立站立，头部与身体仅有极轻微晃动 | — | 首帧定表情 |
| #3 | 黄色3D卡通熊 | 平静（轻） | 圆眼向前，嘴部为固定微笑造型几乎无变化 | 双手持卡片于胸前，头部与肩部轻微左右晃动，卡片从斜到正；0.0s 双手持斜置卡片，头略偏；0.5s 卡片逐渐摆正，肩部微动；1.0s 卡片居中稳定，身体小幅晃 | — | 首帧定表情 |
| #5 | JOJO 及家人（封面定格造型） | 开心（轻） | JOJO 大眼微笑看镜头，两侧孩子笑脸 | JOJO 双臂微张前倾跑姿定格，其余角色站立摆拍 | — | 首帧定表情 |
| #6 | JOJO 及家人（封面定格造型） | 开心（轻） | JOJO 大眼微笑看镜头，两侧孩子笑脸 | JOJO 双臂微张前倾跑姿定格，其余角色站立摆拍 | — | 首帧定表情 |
| #7 | 左侧粉紫羊驼角色 | 无奈（轻） | 眉微垂、嘴角略下压、侧脸看向中心卡片 | 身体基本静止，头部朝向中心 | — | 首帧定表情 |
| #13 | 奶龙 | 开心（中） | 眼睛弯成笑眼，嘴巴大张露齿 | 双臂上举张开，身体略前倾站在黄色圆台上 | — | 首帧定表情 |
| #15 | 左侧蓝粉大嘴鸟 + 右侧深蓝企鹅 | 好奇（轻） | 大眼睁圆看向中间卡片，嘴部微张/闭合变化 | 身体轻微左右晃、头部微转朝向卡片；0.0s 两鸟相对站立看向中间卡片；0.5s 轻微姿态调整，表情跟随卡片切换 | — | 首帧定表情 |
| #18 | 黄色卡通驼鹿 | 平静（轻） | 大眼看镜头，嘴角略下弯或一侧牵动，偶有眨眼 | 身体轻微左右晃，鳍状手臂微动 | — | 首帧定表情 |
| #19 | Bluey | 开心（中） | 双眼圆睁看向镜头略偏右，嘴角上扬张嘴笑 | 左前爪高举挥手，右腿前迈呈跑跳定格，身体略前倾 | — | 首帧定表情 |
| #21 | 螺丝钉红发男孩/蓝发男孩/粉紫发女孩 | 开心（轻） | 三人均微笑看向镜头，红发男孩张嘴笑，女孩嘴角上扬 | 红发男孩单手高举比耶，另两人上半身面向镜头，姿态锚定几乎不动 | — | 首帧定表情 |
| #22 | 螺丝钉红发男孩/蓝发男孩/粉紫发女孩 | 开心（轻） | 三人均微笑看向镜头，红发男孩张嘴笑，女孩嘴角上扬 | 红发男孩单手高举比耶，另两人上半身面向镜头，姿态锚定几乎不动 | — | 首帧定表情 |
| #23 | 中央蓝西装粉领结老头与紫西装黄领结白发老头 | 开心（中） ★看点 | 双眼眯起弯月、嘴角大幅上扬露齿、眉上扬 | 双手相握前后轻晃，身体小幅度左右摆，脚部交替点地；周围群演举手晃动；0.0s 两人已牵手对视微笑并开始小步对舞；1.0s 持续牵手晃动，群演同步欢呼姿态 | — | 首帧定表情 |
| #25 | 黄鸟与蓝鸟（两侧卡通角色） | 好奇（轻） | 大眼朝向中央卡片，几乎无表情变化 | 身体朝向中央，仅极轻微头部/躯干锚定微动 | — | 首帧定表情 |
| #26 | 黄鸟与蓝鸟（两侧卡通角色） | 好奇（轻） | 大眼朝向中央卡片，几乎无表情变化 | 身体朝向中央，仅极轻微头部/躯干锚定微动 | — | 首帧定表情 |
| #31 | 橙黄鹿角卡通角色 | 开心（中） | 侧脸可见圆眼张大、嘴角上扬 | 全身沿跑道向前跑，四肢摆动，手持书本 | — | 首帧定表情 |
| #32 | 左侧紫羊角色与右侧青兔角色 | 好奇（轻） | 双眼圆睁看向中间封面卡，嘴部闭合微张 | 身体朝向桌子与封面卡，头部轻微点动/对视，姿态锚定 | — | 首帧定表情 |
| #33 | 左侧青绿色卡通角色（沙拉/Sarah） | 平静（轻） | 圆眼看向中央卡片，表情平稳 | 身体朝向中央，右手抬起指向/轻触卡片方向，头部轻微点动 | — | 首帧定表情 |
| #34 | 左侧青绿色卡通角色（沙拉/Sarah） | 平静（轻） | 圆眼看向中央卡片，表情平稳 | 身体朝向中央，右手抬起指向/轻触卡片方向，头部轻微点动 | — | 首帧定表情 |
| #39 | 三维黄鹿 | 热情（中） ★看点 | 张嘴 | 单手向前摊开 | 女声旁白，不是角色原声 | 先配音再驱动 |
| #40 | 二维黄鹿 | 紧张（中） | 眼神躲闪 | 只露出上半身 | 女声旁白 | 先配音再驱动 |
| #41 | 二维黄鹿 | 害羞 ★看点 | 只露半边脸 | 躲在讲台后 | 女声旁白：需要的家长交清单 | 先配音再驱动 |

- **先配音再驱动**：有台词：先按语气做配音（TTS 只在情绪转折处加语气标签，或真人录），再用音频驱动的模型出口型和表情（Kling Avatar、OmniHuman）；用能直接出声的视频模型时，把台词和语气一起写进提示词
- **首帧定表情**：首帧图里先把表情做到位，提示词只写动作和变化

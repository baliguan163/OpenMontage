# OpenMontage 使用指南：怎么用好这个工具

> 配套文档：`OpenMontage_分析文档.md`（架构与能力分析）
> 本指南聚焦**实战**——如何驱动 Agent 产出高质量视频，以及每个阶段会产出什么文档（基于真实 schema 举例）。

---

## 一、核心心智模型：你不是"用软件"，而是"指挥一个制作团队"

OpenMontage 没有点击式界面。**你的 AI 编程助手（Claude Code / Cursor / Copilot / Windsurf / Codex）就是制作团队**，Python 只是工具箱。你用自然语言下指令，Agent 读指令文件、调工具、自审、在关键决策点停下来等你签字。

三条铁律（来自 `AGENT_GUIDE.md`）：

1. **一切生产走管道（Rule Zero）** —— 任何视频需求都必须匹配到 `pipeline_defs/` 里的某个管道，不能绕过管道直接调 API。
2. **先读技能再动手** —— Agent 每进入一个阶段，必须先读该阶段的"导演技能"再干活；调任何工具前先读它的 Layer 3 技术技能。
3. **重大决策先告知、先批准** —— 换 provider、换模型、换渲染器、放弃旁白等都要先问你，并记入 `decision_log`。

> **关键认知**：产出质量高度依赖 Agent 是否"读技能"。一个照着导演技能走的 Agent，远胜过直接写临时脚本调工具的 Agent。所以选一个能力强的 AI 助手很重要。

---

## 二、三种典型使用方式

### 方式 A：一句话从零开始（零密钥也能跑）
```
"做一个 60 秒的动画讲解视频，讲神经网络是怎么学习的"
```
Agent 会：选 `animated-explainer` 管道 → 联网调研 → 给你 3 个创意方案 → 你批准 → 写脚本 → 规划分镜 → 生成素材（Piper 免费配音 + 图像）→ 剪辑 → Remotion 合成。

### 方式 B：从参考视频出发（推荐，最快）
```
"这是一个我喜欢的 YouTube Short（贴链接）。做点类似的，但主题换成量子计算。"
```
Agent 会：先分析参考视频的节奏/结构/风格 → 给你 **2-3 个差异化方案**（不是照抄）→ 报价 → 等你批准。这比从空白提示词开始更快。

### 方式 C：真实素材纪录片（无需付费生成 API）
```
"做一个 90 秒的纪录片式蒙太奇，讲凌晨四点的城市。只用真实素材，不要旁白，挽歌气质，配乐要有。"
```
Agent 会：选 `documentary-montage` 管道 → 从 Archive.org / NASA / Wikimedia / Pexels 构建可检索语料库 → 语义检索真实运动片段 → 剪成时间线 → 渲染。**这是本项目最独特的免费路径。**

---

## 三、把能力"打开"：密钥决定上限

`make setup` 后零密钥即可产出真实视频（本地合成 + 免费素材）。但生成类高质量能力需要密钥。按需添加到 `.env`：

| 你想要 | 添加密钥 | 解锁 |
|--------|----------|------|
| 免费配音 | 无 | Piper TTS（本地，离线） |
| 免费真实素材 | 无 | Archive.org / NASA / Wikimedia |
| 高质量图像+视频 | `FAL_KEY` | FLUX 图像 + Veo/Kling/MiniMax 视频 |
| 高质量视频(直连) | `KLING_API_KEY` / `RUNWAY_API_KEY` | 可灵 / Runway Gen-4 |
| 高质量 TTS | `ELEVENLABS_API_KEY` | 顶级配音 |
| 音乐 | `SUNO_API_KEY` | 完整歌曲生成 |
| 本地 GPU 视频 | `make install-gpu` | WAN/Hunyuan 免费本地生成 |

> 建议路径：**先用零密钥跑通流程 → 再按最痛的需求加 1-2 个密钥**。每加一个密钥，`preflight` 的能力菜单就会变宽。

---

## 四、实战工作流：一个完整生产会经历什么

以"60 秒神经网络讲解"为例，Agent 会依次产出下面这些**结构化文档（产物）**，每个产物都有 JSON Schema 约束、可校验、可审计：

```
research_brief   → 调研简报（联网，含数据点+来源）
   ↓ [你批准]
proposal_packet  → 制作提案（3 个创意 + 成本 + 交付承诺）★第一道人工门
   ↓ [你批准]
script           → 脚本（含旁白、增强提示）
   ↓ [你批准]
scene_plan       → 分镜计划（每场景的视觉+素材需求）
   ↓ [你批准]
asset_manifest   → 素材清单（配音/图像/音乐文件落盘）★第二道人工门
   ↓
edit_decisions   → 剪辑决策（时间线、字幕、音乐闪避）
   ↓
render_report    → 渲染报告（ffprobe 校验 + 自审）
   ↓ [你批准]
publish_log      → 发布包（元数据、章节、缩略图）
```

**你要参与的只有 4-5 次"签字"**，每次都发生在花钱/花时间之前。下面用两个最关键的产物举例说明它们长什么样。

---

## 五、两个关键产物长什么样（真实示例）

以下来自一个真实项目 `baliguan-explainer`（主题：陕西八里关村靠朱鹮生态实现乡村振兴，60 秒数据讲解片，全程零密钥免费产出）。

### 产物 1：`proposal_packet`（制作提案）★第一道人工门

这是你**第一次签字**的地方。Agent 调研后会给你 **3-4 个差异化创意**，每个都带成本、风险和推荐理由，等你选定一个才往下走。简化后的真实结构：

```jsonc
{
  "concept_options": [
    {
      "id": "c2_plus_c1",
      "title": "一只朱鹮的公式：八里关的振兴方程",
      "hook": "1981年，全球只剩7只朱鹮；44年后，它们养活了一个秦岭小村。",
      "narrative_structure": "data_narrative",       // 叙事结构：故事/数据/时间线
      "suggested_playbook": "flat-motion-graphics",  // 推荐的视觉打法
      "target_duration_seconds": 60,
      "core_message": "八里关村用一个公式——民宿为龙头、观鸟和有机农业为两翼——把朱鹮奇迹变成了可持续的乡村产业。",
      "grounded_in": [                                // 每个数据点都能溯源到调研简报
        "research_brief.data_points: 朱鹮7→1.2万",
        "research_brief.data_points: 一期4100万/集体经济50万+"
      ],
      "why_this_works": "C1的情感钩子解决'前3秒留存'，C2的公式解决'结构记忆'，60秒既有张力又有可信度。"
    }
    // ... 另外还有 c1 / c2 / c3 三个备选，各自侧重情感、结构、未来感
  ],
  "selected_concept": {                              // 你选定后 Agent 记录理由
    "concept_id": "c2_plus_c1",
    "rationale": "用户选定：C2主体结构 + C1情感钩子开篇，兼顾留存与记忆。"
  },
  "production_plan": {
    "pipeline": "animated-explainer",
    "render_runtime": "remotion",
    "delivery_promise": { "promise_type": "data_explainer", "quality_floor": "presentable" },
    "alternative_paths": [                           // 三档成本/质量路线供你选
      { "description": "纯动效图形(当前选定)", "total_cost_usd": 0.0, "quality_level": "free" },
      { "description": "升级AI图像：8场景各配一张插画", "total_cost_usd": 0.3, "quality_level": "standard" },
      { "description": "升级AI视频镜头：加入朱鹮飞行实景", "total_cost_usd": 6.0, "quality_level": "premium" }
    ]
  },
  "cost_estimate": { "total_estimated_usd": 0.0, "budget_verdict": "within_budget" },
  "approval": { "status": "approved", "user_notes": "用户确认：C2主体+C1钩子、Remotion、纯动效图形(免费)" }
}
```

**你要看的三样东西**：① 几个创意里选哪个；② `alternative_paths` 里选免费还是付费档；③ 成本是否在预算内。签字前**一分钱都不会花**。

### 产物 2：`asset_manifest`（素材清单）★第二道人工门

这是你**第二次签字**的地方——所有配音/图像/音乐已经落盘，Agent 列清单让你验收，确认没问题才进剪辑。真实结构（节选）：

```jsonc
{
  "assets": [
    {
      "id": "narr-s1",
      "type": "narration",                 // 旁白
      "path": "assets/narration/s1.wav",   // 落盘文件
      "source_tool": "piper_tts",
      "provider": "piper",
      "model": "zh_CN-huayan-medium",      // 本地中文语音模型
      "duration_seconds": 5.96,
      "cost_usd": 0.0,
      "voice_performance": {
        "provider_settings": { "length_scale": 1.18, "sentence_silence": 0.25 },
        "sample_approved": true,
        "review_notes": "Piper中文TTS可懂、节奏自然；音色偏机械但可接受（免费路径）"
      }
    }
    // ... narr-s2 ~ narr-s7，共 7 段旁白，总旁白约 45.6 秒
  ],
  "total_cost_usd": 0.0,
  "metadata": {
    "degraded_paths": [                    // 关键：诚实地记录"哪些能力没用到、为什么"
      "music: Pixabay音乐检索被屏蔽，背景音乐不可用，可合成后另行加轨",
      "image_generation: 0/12 providers configured，全片用Remotion原生组件绘制",
      "video_generation: 0/21 providers configured，无AI视频镜头"
    ]
  }
}
```

**你要看的东西**：① 每个素材文件是否生成成功；② 旁白音色/节奏是否可接受（`sample_approved`）；③ `degraded_paths` 里有没有"某能力不可用"需要你知情的降级。`degraded_paths` 是这套系统**诚实文化**的体现——没做成的它会明确告诉你，不会假装做了。

---

## 六、开始之前：几个实用建议

1. **先用方式 B（参考视频）或方式 C（真实素材）试水**，比从空白提示词更容易出好结果。
2. **明确说约束**：时长、平台（竖屏/横屏）、要不要旁白、气质关键词、预算上限。约束越清楚，Agent 的提案越准。
3. **善用零密钥路径**：`make setup` 后 Piper 配音 + Remotion 合成 + 免费素材已经能产出完整视频，先跑通再加密钥。
4. **决策日志可审计**：每次你批准的换 provider / 换模型都会记入 `decision_log`，事后可回溯"当时为什么这么选"。
5. **Windows 用户**：若 Python 子进程报 GBK 解码错误，在终端设 `PYTHONIOENCODING=utf-8` 即可（分析文档"风险与局限"一节有记录）。

---

## 七、一句话总结

**你负责创意判断和签字，Agent 负责执行和自审，管道负责流程和质量门。** 选一个能力强的 AI 助手，把需求说清楚，在 4-5 个关键产物上把关——就能稳定产出高质量视频。

> 配套阅读：`OpenMontage_分析文档.md`（架构、能力边界、治理机制的深度分析）。


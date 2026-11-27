# OpenMontage 项目分析文档

> 分析日期：2026-11-27 ｜ 代码版本：`2e003e6`（与 upstream/main 同步）
> 分析范围：架构、能力边界、工具注册表实测数据、治理机制、优势与风险

---

## 1. 项目定位

OpenMontage 是一个**开源的、由 AI Agent 编排的视频生产系统**（AGPLv3）。它的核心主张是：把 AI 编程助手（Claude Code / Cursor / Copilot / Windsurf / Codex）变成一个完整的视频制作工作室——用自然语言描述需求，Agent 负责调研、脚本、素材生成、剪辑与最终合成。

**关键差异化**：大多数"免费 AI 视频"方案本质是"让静态图片动起来"。OpenMontage 也能做图片视频，但还能构建**真实素材视频**——从 Archive.org、NASA、Wikimedia Commons、Pexels 等免费/开放源构建可检索语料库，检索真实运动片段，剪进时间线，渲染成片。这不是"给几张静图加 Ken Burns 效果"的把戏。

---

## 2. 架构：指令驱动（Agent-First）

OpenMontage 采用**无代码编排器**架构——**AI Agent 本身就是编排器**。Python 只提供工具与持久化，所有编排逻辑、创意决策、审查标准都存放在可读的指令文件中（YAML 清单 + Markdown 技能）。

```
用户需求
  ↓
Agent 读管道清单 (YAML) —— 阶段、工具、审查标准、成功门
  ↓
Agent 读阶段导演技能 (Markdown) —— 如何执行每个阶段
  ↓
Agent 调用 Python 工具 —— 评分选择器对每个工具按 7 维打分
  ↓
Agent 自审 (reviewer 技能) —— schema 校验、playbook 合规、质量检查
  ↓
Agent 写检查点 (JSON) —— 可恢复，含决策日志与成本快照
  ↓
Agent 提请人工批准 —— 每个创意决策点人都在掌控
  ↓
合成前验证门 —— 交付承诺、幻灯片风险、渲染器治理
  ↓
渲染 (Remotion / HyperFrames / FFmpeg)
  ↓
渲染后自审 —— ffprobe、抽帧、音频分析、承诺校验
  ↓
最终视频（仅当自审通过）
```

**设计哲学**：没有 Python 编排器、没有 Python 审查器、没有 Python 处理器。Agent 驱动整个管道。这让人工智能的可定制部分（创意决策）与确定性的机械部分（工具执行、状态持久化）彻底分离。


## 3. 代码规模实测

| 维度 | 数量 |
|------|------|
| 管道清单 (`pipeline_defs/*.yaml`) | 13 个 |
| 技能文件 (`skills/**/*.md`) | 158 个 |
| 工具源文件 (`tools/**/*.py`) | 222 个 |
| JSON Schema (`schemas/**/*.json`) | 30 个 |
| **注册表实测工具数** | **164 个** |
| **唯一 provider** | **80 个** |

> 注：README 宣称"100+ 工具""60+ provider""700+ 技能文件"，注册表实测为 164 工具 / 80 provider。技能文件 158 指项目自带的 `skills/` 目录，700+ 应包含 `.agents/` 下大量 Layer 3 外部知识包。README 数字为营销口径，实测数据更具参考价值。

---

## 4. 能力边界（注册表实测）

对 164 个工具按能力类别与运行时分布统计：

### 4.1 按能力类别（Top 类别）

| 能力类别 | 工具数 | 说明 |
|----------|--------|------|
| video_generation | 36 | 视频生成（最大类别） |
| image_generation | 32 | 图像生成 |
| tts | 20 | 文字转语音 |
| analysis | 14 | 转录、场景检测、抽帧、视频理解 |
| video_post | 10 | 视频后处理（拼接、裁剪、混音、调色） |
| music_generation | 8 | 音乐生成 |
| enhancement | 7 | 超分、去背景、面部增强 |
| character_animation | 6 | 本地角色动画（SVG rig + GSAP） |
| avatar | 5 | 数字人、唇形同步 |
| screen_capture | 3 | 屏幕录制 |
| graphics | 3 | 图表、代码片段、数学动画 |
| subtitle | 2 | SRT/VTT 生成 |
| 其余（3D、检索、语料、发布等） | ~17 | 3D 资产生成/获取、世界构建、剪辑检索等 |

### 4.2 按运行时分布

| 运行时 | 工具数 | 占比 | 说明 |
|--------|--------|------|------|
| api | 95 | 58% | 云端 API（需密钥） |
| local | 45 | 27% | 本地 CPU（FFmpeg、Piper 等，免费） |
| local_gpu | 15 | 9% | 本地 GPU（WAN、Hunyuan、Diffusion 等） |
| hybrid | 9 | 6% | 混合 |

**解读**：约 42% 的工具（local + local_gpu + 部分 hybrid）可在无云端密钥下运行，验证了"零密钥也能产出真实视频"的承诺。但绝大多数**生成类**能力（视频/图像生成的最优质路径）集中在 api 运行时，免费路径主要依赖 Remotion/HyperFrames 合成 + 本地素材检索，而非本地大模型生成。

### 4.3 可用性状态

| 状态 | 工具数 | 说明 |
|------|--------|------|
| available | 44 | 当前环境可直接用 |
| unavailable | 118 | 缺密钥/缺二进制依赖（如 ffmpeg、GPU） |
| degraded | 2 | 降级可用 |

> 当前测试机未配 API 密钥，故 118 个工具标记为 unavailable。这是**预期行为**——配齐密钥后 available 数会显著上升。零密钥下 44 个可用工具已足以跑通演示与免费纪录片路径。

---

## 5. 管道体系

13 个管道清单覆盖完整生产场景，每个管道遵循统一状态机：

```
research → proposal → script → scene_plan → assets → edit → compose → publish
```

| 管道 | 类型 | 适用 |
|------|------|------|

## 6. 治理机制（核心亮点）

OpenMontage 把视频生产当作真正的工程来治理：

### 6.1 质量门
- **人工批准门强制执行**：proposal / script / scene_plan / assets / publish 全部暂停等待签字；检查点写入器会拒绝未经记录批准的"已完成"门。
- **合成前验证**：违反交付承诺（如"运动主导"视频里 80% 是静图）、幻灯片风险分过高、渲染器家族缺失则阻止渲染。
- **渲染后自审**：ffprobe 校验 + 4 位置抽帧查黑帧/破损 + 音频电平分析查静音/削波 + 交付承诺校验 + 字幕检查。自审不过不上线。
- **幻灯片风险评分**：6 维分析防止"动态 PPT"输出。

### 6.2 评分选择器
每个工具选择跑 7 维打分：任务契合度(30%) + 输出质量(20%) + 控制特性(15%) + 可靠性(15%) + 成本效率(10%) + 延迟(5%) + 连续性(5%)。胜出者及全部备选记入决策日志。

### 6.3 决策审计与预算控制
- **决策审计**：provider 选择、风格、音乐、配音、渲染器、任何降级都记录备选、置信度与理由。
- **预算治理**：estimate → reserve → reconcile；observe/warn/cap 三模式；单动作批准阈值（默认 $0.50）；总预算上限（默认 $10）。

---

## 7. 合成引擎双轨

| 引擎 | 技术栈 | 适用 |
|------|--------|------|
| **Remotion** | React / Node.js | 数据驱动讲解、复用现有 React 场景栈；静图弹簧动画、数据卡、TikTok 词级字幕 |
| **HyperFrames** | HTML/CSS/GSAP / Node.js ≥22 | 动态图形密集型；动力学排版、产品片、rigged SVG 角色动画 |

运行时在 proposal 阶段选定并锁定为 `render_runtime`，静默切换属治理违规。两者都免费本地运行，配合 FFmpeg 完成编码、字幕烧录、混音、调色。

---

## 8. 实测验证

在本机（零 API 密钥）实际跑通：
- `make setup` 成功（依赖、Remotion、Piper、HyperFrames 全部就绪）
- `make demo-list` 列出 5 个零密钥演示
- 成功渲染两个演示：
  - `world-in-numbers.mp4`（690 帧，4.1 MB）
  - `code-to-screen.mp4`（750 帧，3.6 MB）

这验证了"开箱即用、零密钥即可产出真实视频"的核心承诺。

---

## 9. 优势与风险

### 优势
1. **架构先进**：指令驱动 + 三层知识，关注点分离彻底，可定制性极强。
2. **真实素材路径**：检索优先的纪录片管道是同类项目稀缺能力。
3. **治理完善**：质量门、审计、预算控制、评分选择器一应俱全，生产级严谨度。
4. **零密钥可用**：42% 工具本地运行，免费路径真实可跑。
5. **生态开放**：与 5+ AI 编程助手兼容，provider 无锁定，可自由替换。

### 风险与局限
1. **高质量生成依赖付费 API**：最优质的视频/图像生成集中在云端，免费路径的视觉上限受限于 Remotion/HyperFrames 合成 + 本地素材，非本地大模型生成。
2. **Agent 依赖强**：无代码编排器意味着产出质量高度依赖所用 AI 助手的能力；弱模型可能无法正确走完管道。
3. **学习曲线陡**：13 管道 + 158 技能 + 三层知识架构，新贡献者上手成本高。
4. **Windows 体验有毛刺**：实测 `make` 结尾出现无害的 `write error: stdout` 告警；PowerShell 下 Python 子进程偶发 GBK 编码解码错误，需设 `PYTHONIOENCODING=utf-8` 规避。
5. **AGPLv3 许可**：对商业闭源集成有传染性约束，商用前需评估。

---

## 10. 结论

OpenMontage 是目前开源领域完成度最高的 agentic 视频生产系统之一。它没有走"提示词→单片段"的浅层路线，而是复刻了真实制作团队的端到端流程，并用工程化的治理机制（质量门、审计、预算）为 AI 的创意自由划定边界。

其最独特的价值在于：**既能做图片视频，也能做真实素材视频**，且后者完全不需要付费生成 API。对于想要用 AI 助手批量生产视频内容、又不愿被单一 vendor 锁定的创作者，这是一个值得深入的工具。主要的现实约束是高质量生成仍需付费 API，以及产出质量对底层 AI 助手能力的强依赖。

---

*本分析基于代码实测与官方文档，工具/provider 统计来自运行时注册表 `tools/tool_registry.py` 的 `support_envelope()` 输出。*

---

## 附录 A：13 个管道速览

| 管道 | 路线 | 典型用途 |
|------|------|----------|
| animated-explainer | AI 生成 | 教学、科普 |
| documentary-montage | 检索优先 | 真实素材、无付费生成 |
| cinematic | 剪辑 | 预告片、品牌片 |
| talking-head | 素材驱动 | 演讲、访谈 |
| character-animation | 本地 rig | 卡通角色表演 |
| screen-demo | 录屏 | 产品演示 |
| clip-factory | 批量 | 长转短 |
| podcast-repurpose | 播客 | 播客切片 |
| localization-dub | 本地化 | 多语言配音 |
| avatar-spokesperson | 数字人 | 企业播报 |
| animation | 动画优先 | 动态图形 |
| hybrid | 混合 | 素材+生成 |
| framework-smoke | 测试 | 测试脚手架 |

每个阶段有独立**导演技能**（Markdown），Agent 读技能 → 用工具 → 自审 → 写检查点 → 在创意决策点请求人工批准。

---

## 附录 B：三层知识架构

| 层级 | 位置 | 职责 |
|------|------|------|
| Layer 1 | `tools/` + `pipeline_defs/` | "有什么"—— 可执行能力 + 编排 |
| Layer 2 | `skills/` | "怎么用"—— OpenMontage 的规范与质量标准 |
| Layer 3 | `.agents/skills/` | "原理是什么"—— 外部技术知识包 |

每个工具通过 `agent_skills[]` 字段桥接 Layer 1 → Layer 3，Agent 在写提示词前可即时读取对应的技术技能。


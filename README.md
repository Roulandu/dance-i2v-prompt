# Dance I2V Prompt — Grok Imagine 1.5 卡点跳舞提示词

> 为 Grok Imagine 1.5 图生视频（Image-to-Video）生成高密度、卡点驱动的 6 / 10 / 15 秒跳舞视频提示词。提供可直接使用的英文提示词，并附完整中文翻译。

本项目是一个同时兼容 **Codex** 与 [OpenCode](https://opencode.ai) 的 Agent Skill。两者都会从 `.agents/skills` 自动发现它。

当你提供一张**首帧图片**并请求生成跳舞视频提示词时，它会：

- 分析首帧的可用性（肢体是否完整可见、遮挡、留白、服装、场景等）并给出适配建议；
- 推荐合适风格与安全替代方案；
- 让你选择 **风格 + 音频模式 + 时长**；
- 输出按时间轴编排的高密度编舞：节拍重音、冻结/恢复或微卡点、重心转移、动量、服装物理、稳定全身运镜；
- 生成 **英文提示词（可直接复制使用）** 与 **中文提示词（用于审阅和修改）**。

## 支持内容

- **时长**：6 秒、10 秒、15 秒（不支持其他任意时长）
- **音频模式**：
  - `音乐同步` —— 生成匹配的 4/4 节拍并把动作重音对齐到鼓点/军鼓
  - `仅动作` —— 隐含 4/4 律动，不请求生成音乐
- **风格**：动感节奏、曲线展现、可爱偶像、自信时尚、街头酷感、俏皮活泼、力量感、元气满满、韩系女团、日系轻快、冷艳气场、复古摇摆、电音律动、甜美少女、慵懒随性、柔和节奏、短视频热舞（128–132 BPM 舞蹈挑战律动）

> ⚠️ **硬性要求**：必须提供或明确引用一张首帧图片，否则不会生成最终跳舞提示词。
> ⚠️ `曲线展现` 有更高的内容审核风险，会建议用 `自信时尚` 或 `冷艳气场` 作为更安全的替代。

## 目录结构

```
dance-i2v-prompt
├── .agents
│   └── skills
│       └── dance-i2v-prompt
│           ├── SKILL.md                    # 技能主文件与工作流
│           ├── agents
│           │   └── openai.yaml             # Codex UI 元数据
│           └── references
│               ├── choreography-engine.md  # 编舞引擎：时长配置、动作库、风格原型、校验清单
│               └── prompt-examples.md      # 各风格/音频模式的示例提示词
├── LICENSE
└── README.md
```

## 安装与使用

### 仓库级使用

本仓库已将 Skill 放在 `.agents/skills/dance-i2v-prompt`。从仓库根目录或其子目录启动 Codex / OpenCode 时，它会被自动发现，无需安装额外依赖。

### 全局安装

如果希望在其他项目中使用，将 Skill 文件夹复制到两者共用的用户级目录：

- 源目录：`.agents/skills/dance-i2v-prompt`
- 全局目录：`~/.agents/skills/dance-i2v-prompt`

```bash
# macOS / Linux
mkdir -p ~/.agents/skills
cp -r .agents/skills/dance-i2v-prompt ~/.agents/skills/
```

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$HOME/.agents/skills" | Out-Null
Copy-Item -Recurse ".agents/skills/dance-i2v-prompt" "$HOME/.agents/skills/"
```

### 使用流程

1. 在 Codex 或 OpenCode 中提供或明确引用一张**首帧图片**。
2. 请求生成跳舞视频提示词；Skill 会先分析图片并推荐风格。
3. 选择**风格、音频模式（音乐同步/仅动作）和时长（6/10/15 秒）**。
4. 获取可直接复制的英文提示词、完整中文翻译和后续调整建议。

Codex 中可使用 `$dance-i2v-prompt` 显式调用：

> 使用 $dance-i2v-prompt 根据这张首帧图生成一个 10 秒的卡点跳舞视频提示词。

OpenCode 中也可直接提出匹配请求，让它自动加载 Skill：

> “根据这张首帧图，生成一个 6 秒的卡点跳舞视频提示词。”

## 特性

- **高动作密度编舞**：不是简单增加动作数量，而是通过节拍结构、接地重心转移、预备/跟随/恢复、上下身协调来提升真实感。
- **短视频热舞专项**：锁定正面全身镜头、前 1–1.5 秒强开场钩子、2–3 个半拍内微卡点、可无缝循环的结尾。
- **安全与写实**：描述服装摆动、裙摆/袖口滞后与配饰惯性而非解剖重点；杜绝危险词、滑动脚步、瞬移、多余肢体。
- **双语输出**：英文用于直接生成，中文用于审阅编辑。

## 许可证

[MIT](./LICENSE) © Roulandu

# 歌詞演出（`lyric-direction`）

**简体中文** · [English](README.en.md) · [日本語](README.ja.md)

**决定观众先看哪里，怎样读完这一句，最后记住什么。** 一个面向歌词 MV、PV、动态艺术字幕与片头标题（lyric video / kinetic typography / リリックビデオ）的纯审美指导 Agent Skill。

[下载 v1.0.0 发布包](https://github.com/NiniTakukon/lyric-direction/releases/download/v1.0.0/lyric-direction-1.0.0.zip) · [查看校验清单](https://github.com/NiniTakukon/lyric-direction/releases/download/v1.0.0/release-manifest.json) · [搭配制作技能 `wabun-motion`](https://github.com/NiniTakukon/wabun-motion)

支持日文、中文及中英日混合文字，零外部运行依赖，由精炼指令文档与四张原创视觉对照图例构成。

---

## 它做什么 / 不做什么

- **它做什么**
  - **构图与留白**：顺着人物视线、手势、光斑和前后镜头的运动路线安排字组，处理大小字层级、假名嵌套、纵横排与英文副歌混排。
  - **动效主次与节奏**：明确重音落在出现、到达、骤停还是消失的瞬间，安排快慢对比、镜头分担动作、重复副歌的递增与撤回。
  - **审美评审与改稿**：从第一眼出发，直接指出最影响观感的一处、说明已有处理为何值得保留、点出改法会牺牲什么，避免模板感与空话。
- **它不做什么**
  - 只提供视觉判断与演出构想，**不承担**拆字、写脚本/代码、输出工程参数、渲染或技术检测。
  - 完全独立运行；与 [和文モーション（`wabun-motion`）](https://github.com/NiniTakukon/wabun-motion) 等制作类 Skill 同用时，只需向制作方说明想看到的效果、要保留的形状和应当空着的位置，不要求安装任何其他技能。

---

## 四张原创视觉图例

包内附带 4 张 1600×1120 原创对照与连续分镜图例，支持视觉模型的 Agent 可按问题查阅，纯文本环境也能直接通过参考文档完成判断。

### A · 字与眼神（构图与留白）
![图例 A · 把目光留在两个字组之间](skills/lyric-direction/references/plates/a-gaze.png)

### B · 大字与完整读句（层级与唯一读序）
![图例 B · 把一句话留给眼睛读完](skills/lyric-direction/references/plates/b-reading.png)

### C · 重复与撤回（占位累积与空间收窄）
![图例 C · 第二声还能往哪里去](skills/lyric-direction/references/plates/c-echo.png)

### D · 长横与假名（骨架稳住与余音延展）
![图例 D · 字先成形，余音交给一横](skills/lyric-direction/references/plates/d-aftertone.png)

---

## 安装方法

### 方式一：命令行一键安装（支持主流 Agent Skills 客户端）

```bash
npx skills add NiniTakukon/lyric-direction
```

### 方式二：下载 Release 压缩包手动放入

从 [Releases](https://github.com/NiniTakukon/lyric-direction/releases/latest) 下载 `lyric-direction-1.0.0.zip`，解压后把其中的 `lyric-direction/` 文件夹放入对应客户端的 Skills 目录即可自动识别（无需任何依赖或构建步骤）：

| 客户端 | 推荐用户级路径 | 项目级路径 |
|---|---|---|
| **Antigravity** | `~/.gemini/config/skills/lyric-direction` | `<项目>/.agents/skills/lyric-direction` |
| **Codex / Copilot / Windsurf / OpenCode** | `~/.agents/skills/lyric-direction` | `<项目>/.agents/skills/lyric-direction` |
| **Claude Code** | `~/.claude/skills/lyric-direction` | `<项目>/.claude/skills/lyric-direction` |
| **Cursor** | `~/.cursor/skills/lyric-direction` | `<项目>/.cursor/skills/lyric-direction` |
| **Gemini CLI** | `~/.gemini/skills/lyric-direction` | `<项目>/.gemini/skills/lyric-direction` |

> GitHub 自动生成的「Source code」压缩包包含仓库顶层结构；若手动解压安装，请直接取 Releases 中的 `lyric-direction-1.0.0.zip`，或复制仓库内的 `skills/lyric-direction/` 目录。

---

## 目录结构

```text
skills/lyric-direction/
├── SKILL.md                   # 主指令与问题路由
├── README.md                  # 技能内嵌说明
├── LICENSE                    # MIT 许可协议
├── agents/
│   └── openai.yaml            # Codex 等客户端界面元数据
└── references/
    ├── composition.md         # 构图、留白、字形与多语混排
    ├── motion.md              # 动作组合、节奏停顿与整曲承接
    ├── studies.md             # 四段 MV 观察与原创图例索引
    ├── critique.md            # 审美评审、改稿案例与反向检验
    └── plates/                # 四张原创示意图（1600×1120 RGB PNG）
```

## 许可协议

本项目全部文档与原创视觉图例采用 [MIT License](LICENSE) 发布。

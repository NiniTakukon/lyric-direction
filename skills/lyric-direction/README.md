# 歌詞演出（`lyric-direction`）

面向 AI Agent 的**歌词视觉与动态排版纯审美指导 Skill**。为歌词 MV、PV、动态艺术字幕与标题（lyric video / kinetic typography / リリックビデオ）提供像美术指导一样的视觉判断、改稿意见与演出构想。

支持日文、中文及中英日混合文字，零外部运行依赖，纯文本与原创示意图构成。

## 它做什么 / 不做什么

- **适用场景**：
  - 给单句或整曲歌词做版式构想（人物留白、大小字层级、假名与拉丁字母混排、纵横排与字体气质）
  - 规划动效主次与时间节奏（重音落点、快慢对比、景别切换、重复副歌的变化与留力）
  - 评审现稿或参考 MV（指出最影响观感的一处、说明取舍代价、避免模板感）
- **明确边界**：
  - 只输出审美判断与演出构想，**不承担**拆字、写脚本/代码、工程参数生成、渲染或技术检测。
  - 可独立使用，也可与「和文モーション（`wabun-motion`）」等制作类 Skill 配合——本技能只向制作方说明想看到的效果、要保留的形状和应当空着的位置，不要求安装任何其他技能。

## 原创视觉图例

包内附带 4 张原创静态对照与分镜图例（支持视觉模型的 Agent 可按需查阅；纯文本环境也可直接通过文档完成判断）：

| 图例 | 主题 | 说明 |
|---|---|---|
| [a-gaze.png](references/plates/a-gaze.png) | 字与眼神 | 横排遮挡瞳孔 vs 对角留出对视空间 |
| [b-reading.png](references/plates/b-reading.png) | 大字与完整读句 | 双层重复抢读 vs 外围裁切大字 + 单一连续读句 |
| [c-echo.png](references/plates/c-echo.png) | 重复与撤回 | 第一声占位、第二声接力留轮廓、否定句收窄撤回 |
| [d-aftertone.png](references/plates/d-aftertone.png) | 长横与假名 | 骨架稳住、单横延展接住余音与小假名嵌套 |

## 目录结构

```text
lyric-direction/
├── SKILL.md                   # 主指令与问题路由
├── README.md                  # 本说明文档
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

## 安装方法

本技能无需构建或安装任何依赖，将整个 `lyric-direction/` 文件夹放入对应客户端的 Skills 目录即可自动发现：

| 客户端 | 推荐用户级路径 | 项目级路径 |
|---|---|---|
| **Antigravity** | `~/.gemini/config/skills/lyric-direction` | `<项目>/.agents/skills/lyric-direction` |
| **Codex / Copilot / Windsurf / OpenCode** | `~/.agents/skills/lyric-direction` | `<项目>/.agents/skills/lyric-direction` |
| **Claude Code** | `~/.claude/skills/lyric-direction` | `<项目>/.claude/skills/lyric-direction` |
| **Cursor** | `~/.cursor/skills/lyric-direction` | `<项目>/.cursor/skills/lyric-direction` |
| **Gemini CLI** | `~/.gemini/skills/lyric-direction` | `<项目>/.gemini/skills/lyric-direction` |

解压发布包 `lyric-direction-1.0.0.zip` 后，根目录即为 `lyric-direction/`，可直接解压至上述 `skills/` 目录中。

## 使用示例

- **给现稿提意见**：「看看这张 MV 截图，这句歌词总觉得像普通字幕，最该动哪一处？」
- **做段落构想**：「副歌连唱三遍『等一等』后接『算了』，画面是夜间空房间，帮我规划三次呼喊的空间变化。」
- **搭配制作技能**：「先用 `lyric-direction` 定好这一镜的版式与重音节奏，再交给制作工具落地。」

## 许可协议

文档与原创示意图均采用 [MIT License](LICENSE) 发布。

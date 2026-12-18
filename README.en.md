# Lyric Direction (`lyric-direction` / 歌詞演出)

[简体中文](README.md) · **English** · [日本語](README.ja.md)

**Decide where the viewer looks first, how they read the line, and what stays with them afterward.** A pure aesthetic art-direction Agent Skill for lyric videos, PVs, kinetic typography, and animated title cards.

[Download v1.0.0 Release](https://github.com/NiniTakukon/lyric-direction/releases/download/v1.0.0/lyric-direction-1.0.0.zip) · [Verify SHA-256 Manifest](https://github.com/NiniTakukon/lyric-direction/releases/download/v1.0.0/release-manifest.json) · [Companion Production Skill `wabun-motion`](https://github.com/NiniTakukon/wabun-motion)

Supports Japanese, Chinese, and mixed-script lyrics. Zero external runtime dependencies — composed strictly of concise art-direction guides and four original typographic case-study plates.

---

## What It Does / Does Not Do

- **What it does**
  - **Composition & Negative Space**: Places lyric groups around eyes, gestures, light accents, and camera movement; balances display vs. reading scale, kana nesting, vertical/horizontal flow, and repeated English chorus lines alongside high-contrast Mincho.
  - **Motion Hierarchy & Pacing**: Chooses whether an accent lands on entrance, arrival, hard stop, or exit; separates fast/slow motion roles, lets camera motion carry weight, and varies repeated choruses instead of mechanically enlarging every repeat.
  - **Art-Direction Critique**: Starts from the first glance, pinpoints the single change that matters most, explains what already works and should stay, and states the trade-off of every proposed revision.
- **What it does not do**
  - Provides pure visual judgment and staging ideas only — it **never** dissects strokes, writes scripts/code, outputs software keyframe parameters, renders video, or runs technical checks.
  - Works completely standalone. When paired with a production skill such as [`wabun-motion`](https://github.com/NiniTakukon/wabun-motion), it simply tells the production side what visual result to aim for, which shapes to keep intact, and where to leave negative space — without requiring any other skill to be installed.

---

## Four Original Visual Case-Study Plates

Each plate illustrates one core typographic or pacing relationship (localized English showcase plates below; the skill package also works smoothly in text-only environments).

### A · Gaze & Negative Space
![Plate A — Keep the Gaze Between Two Groups](docs/plates/en/a-gaze.png)

### B · Display Glyph vs. Continuous Reading Path
![Plate B — Give the Eye One Clear Path to Read](docs/plates/en/b-reading.png)

### C · Repetition, Echo & Retreat
![Plate C — Where Can the Second Call Go?](docs/plates/en/c-echo.png)

### D · Form First, Aftertone in One Stroke
![Plate D — Form the Glyph First, Extend the Tail](docs/plates/en/d-aftertone.png)

---

## Installation

### Option 1: One-Line CLI Install (Agent Skills Ecosystem)

```bash
npx skills add NiniTakukon/lyric-direction
```

### Option 2: Download Release ZIP & Copy Manually

Download `lyric-direction-1.0.0.zip` from [Releases](https://github.com/NiniTakukon/lyric-direction/releases/latest), unzip it, and place the `lyric-direction/` folder into your client's skills directory (no build step or dependencies required):

| Client | Recommended User Path | Project Path |
|---|---|---|
| **Antigravity** | `~/.gemini/config/skills/lyric-direction` | `<project>/.agents/skills/lyric-direction` |
| **Codex / Copilot / Windsurf / OpenCode** | `~/.agents/skills/lyric-direction` | `<project>/.agents/skills/lyric-direction` |
| **Claude Code** | `~/.claude/skills/lyric-direction` | `<project>/.claude/skills/lyric-direction` |
| **Cursor** | `~/.cursor/skills/lyric-direction` | `<project>/.cursor/skills/lyric-direction` |
| **Gemini CLI** | `~/.gemini/skills/lyric-direction` | `<project>/.gemini/skills/lyric-direction` |

> GitHub's auto-generated "Source code" archive contains the repository wrapper. For manual installation, use `lyric-direction-1.0.0.zip` from Releases or copy `skills/lyric-direction/` directly.

---

## Package Structure

```text
skills/lyric-direction/
├── SKILL.md                   # Core art-direction instructions & routing
├── README.md                  # Embedded skill overview
├── LICENSE                    # MIT License
├── agents/
│   └── openai.yaml            # UI metadata for Codex & compatible clients
└── references/
    ├── composition.md         # Negative space, scale hierarchy & multi-script typography
    ├── motion.md              # Motion combinations, holds, pacing & chorus progression
    ├── studies.md             # Four MV observation studies & plate index
    ├── critique.md            # Critique method, concrete rewrites & reverse tests
    └── plates/                # Four original 1600×1120 RGB PNG reference plates
```

## License

All documentation and original visual plates are released under the [MIT License](LICENSE).

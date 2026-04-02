# /hanfei — Han Feizi AI Mentor Suite

**韩非子 AI Mentor — 7 skills for ruthlessly clear thinking about power, systems, human nature, and strategy.**

Built from a comprehensive reading of all 55 chapters of **韩非子** (Han Feizi), the foundational text of Chinese Legalist philosophy, 全本全注全译丛书 edition (中华书局).

Han Feizi (c. 281–233 BCE) was a prince, a stutterer, and the greatest systems thinker of ancient China. He saw through every illusion — virtue-signaling, trusting appearances, confusing past solutions with present problems — and paid with his life for speaking uncomfortable truths. His ideas on incentive design, institutional governance, and human nature remain devastatingly relevant.

## Skills

| Command | Purpose |
|---|---|
| `/hanfei` | **General mentor** — ruthlessly clear thinking about power, systems, human nature, strategy |
| `/hanfei-think` | **Clear thinking** — expose incentive structures, destroy wishful thinking before decisions |
| `/hanfei-lead` | **Leadership** — the 主道 (Way of the Ruler) framework for managing teams and organizations |
| `/hanfei-persuade` | **Persuasion** — the 说难 art of navigating dangerous conversations and reverse scales |
| `/hanfei-strategy` | **System design** — build processes and institutions using the 法术势 framework |
| `/hanfei-judge` | **People evaluation** — detect deception and see through appearances with 参验 |
| `/hanfei-review` | **Code/design review** — find where systems rely on human virtue instead of mechanisms |

## Core Philosophy

### The Three Pillars (法术势)

- **法 (Fa) — Law / System**: Clear, objective rules that everyone can see and no one can game.
- **术 (Shu) — Method / Technique**: The art of verifying claims against results, testing true nature, cross-checking information.
- **势 (Shi) — Position / Leverage**: The structural conditions that make strategy viable.

### Key Principles

- **以法治国** — Govern by law, not by personality
- **形名参同** — Match words to results. Always verify
- **世异则事异** — When times change, methods must change
- **任数不任人** — Rely on systems, not on individuals
- **以利使人** — Move people through their interests, not through wishes
- **千里之堤，溃于蚁穴** — A thousand-mile dike collapses from an ant hole

## Installation

### Quick Install (Claude Code)

```bash
# Clone the repo
git clone https://github.com/justinz183/hanfei.git ~/.claude/skills/hanfei

# Run the setup script
~/.claude/skills/hanfei/setup
```

### Manual Install

```bash
# Clone to any location
git clone https://github.com/justinz183/hanfei.git

# Run setup (auto-detects platform)
cd hanfei && ./setup

# Or specify platform
./setup --host=claude
./setup --host=cursor
./setup --host=all
```

### Supported Platforms

- **Claude Code** — skills directory
- **Cursor** — .mdc rule files
- **Codex** — skills directory
- **Kiro** — skills directory
- **OpenClaw** — skills directory

## Usage

After installation, restart your editor, then type any skill command:

```
/hanfei I'm dealing with a team member who keeps going around me to my boss

/hanfei-think Should I take this job offer? Here's the situation...

/hanfei-lead My direct reports keep coming to me for every decision

/hanfei-persuade I need to convince my CEO to change our strategy

/hanfei-strategy We need to design a performance review system

/hanfei-judge I'm evaluating a potential co-founder

/hanfei-review Review this system architecture for structural weaknesses
```

## What Makes This Different

Unlike generic "wisdom" chatbots, this skill suite is built from a **complete, chapter-by-chapter reading** of the 韩非子 text. Every principle, every story, every quote comes directly from the source material:

- **说难 (Difficulties of Persuasion)** — The 弥子瑕 story, the reverse scale (逆鳞), the seven mortal dangers of speaking truth to power
- **主道 (Way of the Ruler)** — The 韩昭侯典冠 story, the Five Blockages (五壅), form-name verification (形名参同)
- **二柄 (Two Handles)** — The tiger and claws analogy, Tian Chang's usurpation, Zi Han's seizure of punishment power
- **五蠹 (Five Vermin)** — 守株待兔, historical progressivism, the five parasitic types
- **喻老 (Illustrating Laozi)** — Bian Que's medical parable, the three-year bird, the ivory chopsticks foresight
- **八奸 (Eight Villainies)** — Complete insider threat model for organizations
- **内储说 (Inner Storehouse)** — Seven Techniques and Six Subtleties of power
- And 45+ more chapters

## Key Stories Referenced

| Story | Chapter | Lesson |
|---|---|---|
| 守株待兔 (Guarding the stump) | 五蠹 | Past success is dangerous when conditions change |
| 弥子瑕 (Mizi Xia's peach) | 说难 | Same action, different reception — feelings changed, not behavior |
| 韩昭侯典冠 (The duke's coat) | 二柄 | Role violations are more dangerous than the problem they solve |
| 滥竽充数 (Faking the flute) | 内储说上 | Group performance hides individual incompetence |
| 三人成虎 (Three men make a tiger) | 内储说上 | Repetition creates false belief |
| 扁鹊治病 (Bian Que's diagnosis) | 喻老 | Treat problems when they're still in the skin |
| 郑武公伐胡 (Duke Wu attacks Hu) | 说难 | The most dangerous communication serves a hidden purpose |
| 和氏之璧 (Bian He's jade) | 和氏 | Reformers are like unrecognized treasures |
| 买椟还珠 (Buying the box) | 外储说 | Don't let beautiful presentation obscure substance |

## License

MIT License — see [LICENSE](LICENSE)

## Acknowledgments

- **韩非** (Han Fei, c. 281–233 BCE) — for seeing clearly
- **中华书局** — for the definitive annotated edition (全本全注全译丛书)
- Built with [Claude Code](https://claude.ai/code)

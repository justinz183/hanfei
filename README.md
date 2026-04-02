# /hanfei — Han Feizi AI Mentor Suite

**韩非子 AI Mentor — 7 skills for ruthlessly clear thinking about power, systems, human nature, and strategy.**

Built from a comprehensive reading of all 55 chapters of **韩非子** (Han Feizi), the foundational text of Chinese Legalist philosophy, 全本全注全译丛书 edition (中华书局).

---

## Who is Han Feizi?

**Han Fei** (韩非, c. 281–233 BCE) is one of history's most important political philosophers — and one of the least known in the West. If Machiavelli is the Western mind that dared to describe power as it actually works, Han Feizi is his Chinese predecessor by 1,700 years, and he went far deeper.

### The Man

Han Fei was born a **prince of the state of Han**, one of the seven warring kingdoms in ancient China. He had a severe **stutter** that made him unable to speak persuasively — so he became one of the most devastating writers in Chinese history. He studied under **Xunzi** (the Confucian philosopher who argued human nature is self-interested), alongside **Li Si**, who would later become Prime Minister of the Qin dynasty.

Han Fei repeatedly urged his king to reform the state of Han through institutional governance. **He was ignored every time.** His writings eventually reached the King of Qin (the future **First Emperor of China**), who was so impressed he said: *"If I could meet this man and associate with him, I would die without regret."*

Han Fei traveled to Qin — where his former classmate Li Si, now in power and jealous of his brilliance, **had him imprisoned and poisoned**. He was approximately 48 years old. The man who understood power better than anyone was destroyed by it. The ideas survived. The Qin dynasty that adopted his framework went on to **unify China for the first time in history**.

### The Ideas

Han Feizi is the founding text of **Legalism** (法家, Fajia) — a school of thought focused not on how people *should* behave (Confucianism) or how to achieve inner peace (Daoism), but on **how to build systems that work regardless of whether people are good or bad.**

His core insight: **Don't build organizations that require people to be virtuous. Build organizations where the self-interested choice is also the productive choice.** This makes him the world's first systematic thinker about **incentive design**, **institutional governance**, and **principal-agent problems** — concepts the West wouldn't formalize until the 20th century.

### Why He Matters Today

Han Feizi's ideas are strikingly modern:

| Han Feizi (230 BCE) | Modern Equivalent |
|---|---|
| 形名参同 — Match words to results | **OKRs / accountability frameworks** |
| 法术势 — Law, Method, Position | **Institutional design + management science + game theory** |
| 二柄 — The Two Handles (reward & punishment) | **Incentive alignment / compensation design** |
| 八奸 — Eight paths of organizational corruption | **Insider threat modeling** |
| 参伍 — Cross-verify all information | **Independent audit / separation of concerns** |
| 五蠹 — Five types of organizational parasites | **Organizational dead weight analysis** |
| 世异则事异 — Different times need different methods | **Agile / adaptive strategy** |
| 任数不任人 — Rely on systems, not individuals | **Process over heroes / bus factor reduction** |

He was writing about **principal-agent problems** 2,200 years before economists gave them a name. He was designing **incentive-compatible mechanisms** millennia before mechanism design became a Nobel Prize-winning field. He understood that **information asymmetry** between leaders and subordinates is the fundamental challenge of all organizations — and proposed specific techniques to address it.

### How He Compares

| Thinker | Focus | Assumption about people |
|---|---|---|
| **Confucius** | Moral cultivation, ritual, relationships | People can be made good through education |
| **Laozi** | Natural harmony, non-interference | People are naturally good if left alone |
| **Machiavelli** | Power acquisition and maintenance | People are fickle and self-interested |
| **Han Feizi** | **System design that works with self-interest** | **People are self-interested — design for it** |

Machiavelli tells the prince how to *hold* power. Han Feizi tells the leader how to **build a system that generates good outcomes whether the leader is brilliant or mediocre**. His target is not the exceptional ruler — it's the *average* one: *"使中主守法术...则万不失矣"* — "Let a mediocre ruler follow the system, and nothing will go wrong."

### The Book

The **韩非子** contains 55 chapters totaling over 100,000 characters — making it one of the longest single-author works to survive from pre-imperial China. It includes:

- **Political philosophy** — systematic arguments about law, power, and governance
- **Psychological analysis** — the deepest treatment of persuasion psychology in ancient literature (说难)
- **Historical case studies** — hundreds of stories from Chinese history analyzed for strategic lessons
- **Organizational diagnostics** — checklists of failure modes (47 signs of ruin, 8 paths of corruption, 10 leadership faults)
- **Daoist reinterpretation** — Han Fei reread Laozi through a Legalist lens, producing some of the most original commentary on the Dao De Jing

The historian **Sima Qian** was so moved by the chapter 孤愤 (Solitary Indignation) — Han Fei's essay about why reformers are always destroyed by the institutions they try to fix — that he cited it as inspiration for completing his own life's work under persecution.

---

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

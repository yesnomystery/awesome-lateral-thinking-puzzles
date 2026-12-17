# Awesome Lateral Thinking Puzzles [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **lateral thinking puzzles** (also known as *situation puzzles*, *yes/no riddles*, *Black Stories*, *海龟汤 / 海龜湯*, *ウミガメのスープ*, *바다거북스프*, and *Данетки*) — including classic books, academic AI reasoning benchmarks, playable web platforms, party tools, and open-source MCP servers.

## Contents

- [Classic Books](#classic-books)
- [Web Platforms & Playable Archives](#web-platforms--playable-archives)
- [Japanese / Chinese / Korean / European Communities](#japanese--chinese--korean--european-communities)
- [AI & Academic Benchmarks](#ai--academic-benchmarks)
- [Developer Tools & MCP Servers](#developer-tools--mcp-servers)
- [How to Host & Play](#how-to-host--play)

---

## Classic Books

- **Paul Sloane** — *Lateral Thinking Puzzlers* (Sterling Publishing, 1991). The foundational modern collection that popularized classic yes/no situation puzzles in English.
- **Paul Sloane & Des MacHale** — *Challenging Lateral Thinking Puzzles*, *Great Lateral Thinking Puzzles*, *Test Your Lateral Thinking IQ*. Over a dozen puzzle volumes widely used in classrooms and team icebreakers.
- **Edward de Bono** — *Lateral Thinking: Creativity Step by Step* (1970). The original book introducing the term "lateral thinking" and non-linear problem-solving methods.
- **Holger Bösch** — *Black Stories* (Moses Verlag, 2004–present). The iconic German dark-mystery card game series with dozens of themed editions across Europe and Latin America.
- **Raymond Smullyan** — *What Is the Name of This Book?* (1978). Classic knights-and-knaves logical deduction puzzles adjacent to lateral thinking.

---

## Web Platforms & Playable Archives

| Platform | Languages | Mode | Highlights |
| --- | --- | --- | --- |
| [YesNoMystery (lateralthinkingpuzzles.org)](https://lateralthinkingpuzzles.org/) | 12 languages (EN, JA, ZH, KO, DE, ES, FR, PT, RU, IT, TH, VI) | Solo AI Game Master & Party Host Mode | 1,140+ curated mysteries + community UGC, strict spoiler-free Yes/No/Unknown AI judge, automatic clue progress tracking, no login required to play. |
| [Puzzlewocky — Situation Puzzles](https://puzzlewocky.com/brain-teasers/situation-puzzles/) | EN | Static archive & host guide | Well-researched classic situation puzzles with commentary and hosting tips. |
| [YesNoGame](https://yesnogame.net/) | EN, DE, ES, RU, PT | Static archive | Large community collection of short situation puzzles and Danetki. |
| [Riddles.com — Lateral Thinking](https://www.riddles.com/lateral-thinking-riddles) | EN | Static archive | Short-form lateral thinking riddles with expandable answers. |
| [EveryClue](https://everyclue.com/) | KO, EN | Interactive web | Korean & English mystery deduction puzzles. |

---

## Japanese / Chinese / Korean / European Communities

- **Japanese (`ウミガメのスープ` / 水平思考クイズ)**
  - [ウミ謎（YesNoMystery 日本語版）](https://lateralthinkingpuzzles.org/ja) — 1人用 AI 出題モード ([AI出題モード](https://lateralthinkingpuzzles.org/ja/puzzle/ai-host))・定番良問まとめ ([問題まとめ](https://lateralthinkingpuzzles.org/ja/blog/umigame-no-soup-mondai-matome))・難問集 ([難問集](https://lateralthinkingpuzzles.org/ja/blog/suihei-shiko-quiz-nanmon))
  - [ラテシン (Late-Syn)](https://late-syn.net/) — Long-running Japanese user-submitted lateral thinking puzzle community.
  - [Zenn: AI ウミガメのスープ防ネタバレ設計記事](https://zenn.dev/yesnomystery/articles/cf3ed5ac0b1762) & [note: 1人で遊ぶコツと定番3問](https://note.com/yesnomystery/n/n126193df4dac)
- **Traditional & Simplified Chinese (`海龜湯` / `海龟汤`)**
  - [湯問 YesNoMystery (繁體中文)](https://lateralthinkingpuzzles.org/zh-TW) / [汤问 (简体中文)](https://lateralthinkingpuzzles.org/zh)
- **Korean (`바다거북스프`)**
  - [거북톡 YesNoMystery (한국어)](https://lateralthinkingpuzzles.org/ko)
- **German / Spanish / Portuguese (`Black Stories` / `Dark Stories` / `Ja-Nein-Rätsel`)**
  - [YesNoMystery Deutsch](https://lateralthinkingpuzzles.org/de) · [Español](https://lateralthinkingpuzzles.org/es) · [Português](https://lateralthinkingpuzzles.org/pt)
  - [BoardGameGeek — Black Stories](https://boardgamegeek.com/boardgame/18803/black-stories)

---

## AI & Academic Benchmarks

Lateral thinking puzzles have become an active benchmark for evaluating **non-monotonic reasoning**, **multi-turn questioning**, and **hallucination resistance** in Large Language Models (LLMs):

- **Sloane / BrainTeaser (ACL / EMNLP)**: *BRAINTEASER: Lateral Thinking Puzzles for Large Language Models* (Jiang et al., 2023) — benchmarks LLMs on defying default commonsense priors.
- **AR-Bench / Situation Puzzles (arXiv:2410.05262)**: *Active Reasoning Benchmark* — evaluates multi-turn active questioning in LLM agents playing yes/no detective & situation puzzles.
- **GuessBench / TurtleBench**: Chinese and multilingual evaluation suites testing whether AI players can ask high-information-gain yes/no questions instead of guessing blindly.

---

## Developer Tools & MCP Servers

- **[yes-no-mystery-mcp](https://github.com/yesnomystery/yes-no-mystery-mcp)** — Official Model Context Protocol (MCP) server (Remote Streamable HTTP at `https://lateralthinkingpuzzles.org/api/mcp` and stdio) allowing Claude Desktop, Cursor, and MCP-compatible agents to browse and play 1,140+ spoiler-free lateral thinking puzzles.
- **[YesNoMystery Daily Puzzle Chrome Extension](https://lateralthinkingpuzzles.org/en/puzzle)** — MV3 browser extension delivering one daily lateral thinking mystery in 12 languages.

---

## How to Host & Play

1. **Read the Scenario Aloud**: Share only the short surface story — never reveal hidden characters or backstories.
2. **Restrict Answers Strictly**: The host answers only **Yes**, **No**, or **Irrelevant / Unknown**. Allowing free-form explanations accidentally leaks the twist.
3. **Narrow the World First (Best 3 Opening Questions)**:
   - *Are there any people involved besides those mentioned in the story?*
   - *Does this take place in the real world (no supernatural/sci-fi elements)?*
   - *Does anyone's profession, age, or physical condition matter?*

---

## Contributing

Pull requests adding classic puzzle books, academic benchmarks, regional communities, or open-source tools are welcome!

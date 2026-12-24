# 🪜 Trust ladder

🎬 Vídeo: https://www.youtube.com/watch?v=V-7fJ1SjlpQ

🎬 2nd video: https://www.youtube.com/watch?v=8GDrMRq15rc

[![Trust ladder — your agent only says done after it proves it](guia/assets/banner-en.jpg)](https://inematds.github.io/escada-confianca/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

You ask the AI for something, it says done, and you lose the afternoon checking. A SpaceX engineer woke up to 20 finished deliveries from her agents. With the **trust ladder**, your agent only says done after it proves it.

## What it is

When the AI says “done” without testing, you are the one who checks, and that eats the afternoon. The **trust ladder** is a three-step method so your coding agent (Claude Code or Codex) only delivers with proof: it uses what it built the way a user would and shows a receipt, it passes an evaluation with a score of 10 out of 10, and it turns each repeated mistake into a rule the computer enforces on its own. It is for people who already use AI agents on code and want to check less. The kit has ready-to-paste texts for your project and an example that runs with plain Python.

## 📖 User guide

Full guide (landing + step by step): **https://inematds.github.io/escada-confianca/guia/en/**

## The kit

- `kit/degrau1-prova/` — "prove before saying done" skill + screen map
- `kit/degrau2-nota/` — evaluation with a score and the judge prompt (another model)
- `kit/degrau3-regra/` — the mistake becomes a rule + mistake log
- `kit/AGENTS-escada.md` — block to paste into CLAUDE.md / AGENTS.md
- `exemplo/escada.py` — the 3 steps in an example that runs with plain Python

```bash
python3 exemplo/escada.py cadastro_quebrado    # 0/3 degraus
python3 exemplo/escada.py cadastro_corrigido   # 3/3: PRONTO com prova
python3 -m unittest discover -s tests -v
```

Requires Python 3.9 or newer, no extra libraries.

## How much it costs

The guide and the kit are free, and the Python example runs without spending any AI. To use the method in your project, you need access to Claude Code or Codex. The kit does not charge for use, but each test and fix uses up your plan's limit. Check the price on the official website.

- **🧠 AI:** The agent tests what it built, shows the receipt, fixes until it gets a score of 10, and proposes rules. A second model can be the judge. All of this uses up your plan's limit.
- **⚙️ Software, no AI:** The sign-up example runs on your computer with plain Python: it does the proof, gives the score, and enforces the rule. Your project's tests and rules also run without AI.

## What’s in the kit

This kit helps you make sure your coding agent only says “done” after showing proof, so you spend less time checking what it did. Here’s what you get:

**The pieces of the ladder**

- **[Instruction block for the agent (in Portuguese)](kit/AGENTS-escada.md)**: tells the agent to prove its work, pass the evaluation, and follow the rules before writing “done”.
- **[“Prove before saying done” skill (in Portuguese)](kit/degrau1-prova/SKILL.md)**: guides the agent to reproduce the mistake, fix it, check again, and deliver a receipt of what it saw.
- **[Screen map (in Portuguese)](kit/degrau1-prova/mapa-de-telas.md)**: shows where each feature of the app lives, how to get there, and how to know it worked. It is a template for you to fill in.
- **[Scored evaluation guide (in Portuguese)](kit/degrau2-nota/avaliacao.md)**: teaches you how to build 8 to 15 test cases and includes the request for the agent to keep fixing until it scores 10.
- **[Judge prompt (in Portuguese)](kit/degrau2-nota/juiz.md)**: asks another AI model for a score from 0 to 10, with ten criteria and the reason for each point lost.
- **[“The mistake becomes a rule” guide (in Portuguese)](kit/degrau3-regra/erros-viram-regra.md)**: explains how to turn a repeated mistake into an automatic rule and includes the ready-made request for the agent.
- **[Mistake log](kit/degrau3-regra/registro-de-erros.csv)**: keeps each mistake, where it showed up, how many times, and the rule created. It is a spreadsheet with one example row.

**What comes with it**

- **[Example of the three steps](exemplo/escada.py)**: tests a user sign-up in Python and shows the receipt, the score from 0 to 10, and whether the rule was followed.
- **[Two sign-ups to compare](exemplo)**: show the before and after: one accepts invalid and duplicate emails, the other rejects both.
- **[Automated tests](tests/test_escada.py)**: check that the broken sign-up fails, that the fixed one passes with a score of 10, and that the kit's files exist.

## Credits

The method is by **Lauren Tan** (@poteto), software engineer at SpaceXAI (Grok Bot team), previously at Cursor.

- **Original interview** — live workshop on Maven, "How Cursor Turned AI Agents Into Better Engineers" (Aug 12, 2026): https://maven.com/p/e23d9c/how-cursor-turned-ai-agents-into-better-engineers
- **Copy of the workshop on YouTube** (unofficial, posted by a third party): https://www.youtube.com/watch?v=Cmoh-yR-usA
- **pstack**, her skills package: https://github.com/cursor/plugins/tree/main/pstack
- Talk "All Code Is Slop (Except Mine)" (AI Engineer): https://www.youtube.com/watch?v=O_zcc6Xl12g
- Profile: https://x.com/poteto

Details in [CREDITOS.md](CREDITOS.md) (in Portuguese). MIT license. Made by [INEMA.CLUB](https://inema.club).

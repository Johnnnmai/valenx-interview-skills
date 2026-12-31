# Valenx Interview Skills

Free, open-source **interview coach Skills** for AI agents. Turn Claude Code, Codex, Grok, Cursor or any agent that supports Skills into an interviewer that drills you for **AI engineer, ML/LLM engineer, PM and TPM** interviews.

> 🗂️ **Free ($0):** [PM Interview Framework Cards, 11 frameworks on quick-reference cards](https://sirjohnnymai.gumroad.com/l/pm-interview-framework-cards-free?utm_source=github&utm_medium=readme&utm_campaign=direct_1231&utm_content=valenx-interview-skills). Leave the price at $0 and enter your email; the cards open in your browser right away. You may get a few follow-up emails and can unsubscribe any time.

## The problem

Asking a general chatbot to "mock interview me" gives you soft questions, no scoring and praise for weak answers. Behavioral stories stay rambling, and the night before you cram instead of rehearsing. These Skills give your agent a fixed method: one question at a time, a 1-5 rubric, honest gaps and a re-drill list.

## Skills

- **Mock interview** `/vx-mock-interview`
  Timed mock interview from a 60-question AI engineer bank (Entry / Mid / Senior) or 10 PM questions. One question at a time, a follow-up when you are vague, a 1-5 score, the missing ideas and a better first sentence. Ends with your top 3 gaps. [SKILL.md](skills/vx-mock-interview/SKILL.md)

- **RAG and AI system design** `/vx-rag-system-design`
  Rapid-fire from 50 RAG/LLM questions with model answers, or a 30-minute design round ("design an assistant over 2M internal docs with permissions") scored across 7 stages, with a curveball and a reference design. [SKILL.md](skills/vx-rag-system-design/SKILL.md)

- **STAR rewrite** `/vx-star-rewrite`
  Paste a messy work story. It asks for the missing facts, rewrites it to a 15/10/45/30 STAR ratio, gives 2-minute and 30-second versions, and stress-tests it with follow-ups. Never invents facts. [SKILL.md](skills/vx-star-rewrite/SKILL.md)

- **Night before** `/vx-night-before`
  A timed plan from now until the interview, a one-page cheat sheet of your own stories and must-say concepts, a logistics check and a 20-minute warm-up. [SKILL.md](skills/vx-night-before/SKILL.md)

Not sure which one? Call the router: `/vx-interview`

## When to use

- You have an AI engineer, ML engineer, LLM, PM or TPM interview in the next few weeks.
- You want honest scores, not encouragement.
- You have a system design or behavioral round and want reps with feedback.
- Your interview is tomorrow.

## Install

Works with Claude Code, Codex, Grok, Cursor and other agents that support Skills. In any terminal with `npx`, one line installs all five Skills:

```bash
npx -y skills add Johnnnmai/valenx-interview-skills -g --all
```

Run the same line again to update.

## Examples

```text
/vx-mock-interview Senior AI engineer, 5 questions, focus on RAG and evaluation.
/vx-rag-system-design Design round. Customer-support chat that must cite order data, under 2 seconds.
/vx-star-rewrite "Tell me about a time you disagreed with an engineer." Here's what happened: ...
/vx-night-before PM onsite tomorrow at 10am, product sense + metrics. I'm weakest at metrics.
```

<details>
<summary><strong>File structure</strong></summary>

```text
valenx-interview-skills/
├── README.md
├── LICENSE
└── skills/
    ├── vx-interview/SKILL.md            # router
    ├── vx-mock-interview/
    │   ├── SKILL.md
    │   └── references/question-bank.md, pm-questions.md
    ├── vx-rag-system-design/
    │   ├── SKILL.md
    │   └── references/rag-llm-question-bank.md, design-framework.md
    ├── vx-star-rewrite/
    │   ├── SKILL.md
    │   └── references/star-checklist.md
    └── vx-night-before/
        ├── SKILL.md
        └── references/night-before-checklist.md
```

</details>

## More free resources

- 60 AI engineer question deep dives: [AI Engineer Interview Questions](https://johnnnmai.github.io/ai-engineer-interview-questions/?utm_source=github&utm_medium=readme&utm_campaign=skillpack)
- 50 RAG and LLM questions with answers: [free page](https://johnnnmai.github.io/ai-engineer-interview-questions/free/50-rag-llm-interview-questions/?utm_source=github&utm_medium=readme&utm_campaign=skillpack)
- 📥 [Free PM interview framework cards](https://sirjohnnymai.gumroad.com/l/pm-interview-framework-cards-free?utm_source=github&utm_medium=readme&utm_campaign=direct_1231&utm_content=valenx-interview-skills)

## 中文说明

免费开源的 AI 面试教练 Skill 包，支持 Claude Code、Codex、Grok 等 Agent。一行安装：`npx -y skills add Johnnnmai/valenx-interview-skills -g --all`。包含模拟面试（1-5 分评分）、RAG/AI 系统设计、STAR 行为面试故事改写、面试前一晚清单四个 Skill。[免费领取 PM 面试框架卡片](https://sirjohnnymai.gumroad.com/l/pm-interview-framework-cards-free?utm_source=github&utm_medium=readme&utm_campaign=direct_1231&utm_content=valenx-interview-skills)

## License

MIT. Content by Valenx Press. Issues and pull requests welcome.

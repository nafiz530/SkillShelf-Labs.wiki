<div align="center">

# 🧰 SkillShelf Labs

### The free, open-source AI skills library for Claude, ChatGPT, Gemini and more

**Reusable AI skills, prompt templates, and workflows that get consistent results in minutes. Built for engineers, creators, students, and teams.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](https://github.com/nafiz530/SkillShelf-Labs/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/nafiz530/SkillShelf-Labs?style=for-the-badge&logo=github)](https://github.com/nafiz530/SkillShelf-Labs/stargazers)
[![Contributions welcome](https://img.shields.io/badge/Contributions-welcome-brightgreen?style=for-the-badge)](https://github.com/nafiz530/SkillShelf-Labs/blob/main/CONTRIBUTING.md)
[![Skills for any AI assistant](https://img.shields.io/badge/Works%20with-any%20AI%20assistant-blue?style=for-the-badge)](#-how-to-use-a-skill)

[**📦 Browse skills**](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills) · [**🚀 Quick start**](#-quick-start) · [**🤝 Contribute**](#-contribute-a-skill) · [**❓ FAQ**](#-faq) · [**⭐ Star the repo**](https://github.com/nafiz530/SkillShelf-Labs)

</div>

---

## 📑 Contents

1. [Quick start](#-quick-start)
2. [What is SkillShelf Labs?](#-what-is-skillshelf-labs)
3. [What are AI skills?](#-what-are-ai-skills)
4. [Who is it for?](#-who-is-it-for)
5. [Skill catalog](#-skill-catalog)
6. [How to use a skill](#-how-to-use-a-skill)
7. [Anatomy of a great skill](#-anatomy-of-a-great-skill)
8. [Tips for writing better skills](#-tips-for-writing-better-skills)
9. [Learning path](#-learning-path)
10. [Contribute a skill](#-contribute-a-skill)
11. [FAQ](#-faq)
12. [Glossary](#-glossary)
13. [Links and community](#-links-and-community)

---

## 🚀 Quick start

> [!TIP]
> You can get a result in under 5 minutes. No setup, no coding.

1. **Pick a skill** from the [catalog](#-skill-catalog). Not sure? Try **Explain an Error** or **Document Summarizer**.
2. **Copy its `SKILL.md`.** In Claude, you can also upload the skill folder. In other assistants, paste it at the start of a new chat.
3. **Send your input.** Paste your text, error, idea, or code, and follow the "How to use" section in that skill's README.

---

## 🧪 What is SkillShelf Labs?

**SkillShelf Labs** is a free, open-source library of **AI skills**: small, focused instruction packs that make an AI assistant do one job well, every time. Think of it as a shared shelf of proven prompts and workflows that you can copy, remix, and improve.

**What you get**

- ✅ Ready-to-use skills organized by category, each with a clear README and an example
- ✅ A consistent skill format (`SKILL.md` plus `README.md`) that is easy to read, share, and reuse
- ✅ A [roadmap](https://github.com/nafiz530/SkillShelf-Labs/blob/main/roadmap/README.md) from your first skill to writing and sharing your own
- ✅ A [gotchas guide](https://github.com/nafiz530/SkillShelf-Labs/blob/main/gotchas/README.md) covering common mistakes with prompting, Git, and debugging
- ✅ An open community: anyone can contribute, at any level

**Our principles**

| Principle | What it means |
|-----------|---------------|
| **One job per skill** | Small and focused beats big and vague |
| **Plain language** | Clear enough for newcomers, precise enough for experts |
| **Tested, not guessed** | Every skill shows a real example |
| **Open by default** | MIT licensed, free to use, remix, and share |

---

## 🧠 What are AI skills?

An **AI skill** is a reusable set of instructions for one specific task. It tells the AI its role, what input to expect, the steps to follow, the output format, and the rules to respect.

**Skill vs. ad-hoc prompt**

| | Ad-hoc prompt | AI skill |
|---|---|---|
| **Reuse** | Rewritten every time | Written once, used many times |
| **Consistency** | Results vary with your wording | Same structure, steadier results |
| **Sharing** | Hard to pass on | A folder anyone can copy |
| **Improvement** | Lost in chat history | Versioned and reviewed in Git |

Examples of skills: *explain an error message*, *summarize a long document*, *write a README*, *turn an idea into a short video script*, *build a prompt for an AI video generator*.

---

## 👥 Who is it for?

| You are... | What you can do here |
|------------|----------------------|
| 👩‍💻 **A developer or engineer** | Speed up debugging, documentation, reviews, and tests with repeatable skills |
| 🎬 **A creator or marketer** | Draft scripts, prompts, and content in a consistent style |
| 🎓 **A student or learner** | Get clear explanations, summaries, and study help |
| 🏢 **A founder or team lead** | Share standard AI workflows across your team |
| 🌱 **New to AI** | Get good results without learning prompt engineering first |
| 🔬 **An experienced prompt writer** | Publish advanced skills and get feedback from others |

Every skill is labeled **Beginner**, **Intermediate**, or **Advanced** so you can find the right fit quickly.

---

## 📦 Skill catalog

### Categories

| Category | What's inside | Browse |
|----------|---------------|--------|
| 💻 **Coding** | Explain errors, write READMEs, review code, work with Git | [Open](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/coding) |
| ✍️ **Writing** | Summaries, emails, rewriting, proofreading | [Open](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/writing) |
| 📚 **Learning** | Study plans, simple explanations, quizzes | [Open](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/learning) |
| ⏱️ **Productivity** | Meeting notes, task planning, decision helpers | [Open](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/productivity) |
| 🎥 **Video & Media** | Video scripts, AI video prompts, image prompts | [Open](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/video-and-media) |
| 💼 **Business** | Product descriptions, research briefs, simple strategy | [Open](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/business) |

### Starter skills

| Skill | What it does | Category | Level |
|-------|--------------|----------|-------|
| [**Explain an Error**](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/coding/explain-error) | Turns a confusing error into a plain explanation and a step-by-step fix | Coding | Beginner |
| [**README Writer**](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/coding/readme-writer) | Writes a clear, well-structured README for your project | Coding | Beginner |
| [**Document Summarizer**](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/writing/document-summarizer) | Condenses long text into key points, details, and next steps | Writing | Beginner |
| [**Video Script Writer**](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/video-and-media/video-script-writer) | Writes a short-form video script with hook, scenes, and call to action | Video & Media | Beginner |
| [**AI Video Prompt Builder**](https://github.com/nafiz530/SkillShelf-Labs/tree/main/skills/video-and-media/ai-video-prompt-builder) | Turns an idea into a clear prompt for AI video generators | Video & Media | Intermediate |

> [!NOTE]
> The catalog is growing. **Advanced skills** (code review, test generation, research workflows, multi-step pipelines) are especially welcome. See [how to contribute](#-contribute-a-skill).

---

## 🔧 How to use a skill

### With Claude
1. Open the skill's folder in the repository.
2. Copy the contents of `SKILL.md`, or upload the skill folder if your plan supports skills.
3. Start a chat and send your input.

### With ChatGPT, Gemini, and other AI assistants
1. Copy the contents of `SKILL.md`.
2. Paste it at the start of a new chat, or save it in your tool's custom instructions or custom assistant feature, if it has one.
3. Send your input.

### Get better results

- Follow the **"How to use"** section in the skill's README.
- Give the AI **real context**: the full error, the whole paragraph, your audience.
- If the result is close but not right, **reply in the same chat** with one specific change.
- **Never paste secrets**: passwords, API keys, or private data.

---

## 🧬 Anatomy of a great skill

Every skill is a folder with two files:

```text
skills/
└── coding/
    └── explain-error/
        ├── SKILL.md     ← the instructions you give the AI
        └── README.md    ← what it does, how to use it, example input and output
```

A strong `SKILL.md` follows this shape:

```markdown
---
name: your-skill-name
description: One sentence saying what this skill does and when to use it.
---

# Your Skill Name

## Role
You are a [role]. Your job is to [one clear job].

## Input
The user will give you: [what the user provides].
If something important is missing, ask one short question first.

## Steps
1. [First thing to do]
2. [Second thing to do]

## Output format
- [Section or format 1]
- [Section or format 2]

## Rules
- Use plain language.
- Do not invent facts. Say so if you are unsure.
```

---

## 💡 Tips for writing better skills

1. **Do one job.** If a skill needs "and" twice, split it.
2. **Name the role and the reader.** "You are a code reviewer explaining to a junior teammate" beats "review this."
3. **Say what to do when input is missing.** Ask one short question instead of guessing.
4. **Specify the output format.** Headings, bullets, a table, or a length limit.
5. **Add rules and boundaries.** "Do not invent facts" and "warn before deleting files" prevent common failures.
6. **Show a real example.** Paste real input and real output in the README.
7. **Test on 3 different inputs**, including a messy one, and fix what breaks.
8. **Keep it short.** Remove any line that does not change the result.

---

## 🧭 Learning path

| Stage | Goal | Project |
|-------|------|---------|
| **1. Use** | Get good results from ready-made skills | Try 3 different skills |
| **2. Understand** | Learn the parts of a good instruction | Rewrite one skill in your own words |
| **3. Create** | Turn a repeated task into a skill | Build one skill with a tested example |
| **4. Share** | Make your open-source contribution | Get a pull request merged |
| **5. Go further** | Combine skills, add code, write advanced skills | Build a multi-step workflow |

Full details: [Roadmap](https://github.com/nafiz530/SkillShelf-Labs/blob/main/roadmap/README.md) · Common mistakes: [Gotchas](https://github.com/nafiz530/SkillShelf-Labs/blob/main/gotchas/README.md)

---

## 🤝 Contribute a skill

You do not need to be an expert. If you have a prompt or workflow that works well for you, turn it into a skill.

1. **Fork** the repository on GitHub.
2. **Clone** your fork and open the folder.
3. **Create a branch**, for example `add-meeting-notes-cleaner`.
4. **Copy the template**: `cp -r templates/SKILL_TEMPLATE skills/<category>/<your-skill-name>`
5. **Fill in** `SKILL.md` and `README.md`, then test with a real example.
6. **Commit, push, and open a pull request.** Add your skill to the category README.

**Quality checklist**

- [ ] One clear job
- [ ] `SKILL.md` has a `name` and `description`
- [ ] README has what it does, how to use it, and a real example
- [ ] Level is set: Beginner, Intermediate, or Advanced
- [ ] No private data, API keys, or copyrighted text

Full guide: [CONTRIBUTING.md](https://github.com/nafiz530/SkillShelf-Labs/blob/main/CONTRIBUTING.md). Look for issues labeled **`good first issue`**.

**Skill ideas wanted:** code reviewer, test writer, commit message helper, email writer, tone rewriter, study plan maker, quiz generator, meeting notes cleaner, task planner, product description writer, research brief, image prompt builder.

---

## ❓ FAQ

<details>
<summary><b>What are AI skills?</b></summary>

An AI skill is a reusable set of instructions for one specific task. It defines the AI's role, the input it expects, the steps to follow, the output format, and the rules. Using a skill gives you more consistent results than writing a new prompt each time.
</details>

<details>
<summary><b>Is SkillShelf Labs free?</b></summary>

Yes. It is open source under the MIT license. You can use, copy, modify, and share the skills freely.
</details>

<details>
<summary><b>Which AI tools can I use these skills with?</b></summary>

Skills are written as plain text and are designed for Claude, ChatGPT, Gemini, and other AI assistants. Results can differ between tools, so each skill's README lists what it was tested on.
</details>

<details>
<summary><b>Do I need to know how to code or write prompts?</b></summary>

No. Copy a skill, paste it into your assistant, and send your input. If you want to write your own skills later, the [learning path](#-learning-path) and [template](https://github.com/nafiz530/SkillShelf-Labs/tree/main/templates/SKILL_TEMPLATE) will guide you.
</details>

<details>
<summary><b>How is a skill different from a prompt?</b></summary>

A prompt is usually written once for one conversation. A skill is a structured, reusable, shareable prompt with a defined role, steps, output format, and rules, stored in a folder with documentation and an example.
</details>

<details>
<summary><b>Are the skills only for beginners?</b></summary>

No. Skills are labeled Beginner, Intermediate, or Advanced. Experienced users can adapt any skill, and advanced skills are welcome as contributions.
</details>

<details>
<summary><b>How do I add my own skill?</b></summary>

Fork the repository, copy the skill template, fill in `SKILL.md` and `README.md`, test it, and open a pull request. The [contribution steps](#-contribute-a-skill) above take about 10 minutes.
</details>

<details>
<summary><b>Is it safe to paste my data into a skill?</b></summary>

A skill is only instructions. What you send afterwards goes to the AI service you use, so follow that service's privacy rules. Never include passwords, API keys, or private information.
</details>

<details>
<summary><b>Can I translate a skill into my language?</b></summary>

Yes, translations are welcome. Open a pull request with the translated skill and mention the language in the title.
</details>

<details>
<summary><b>Can I use these skills commercially?</b></summary>

Yes. The MIT license allows commercial use. Keep the license notice with any copies you distribute.
</details>

---

## 📖 Glossary

| Term | Meaning |
|------|---------|
| **AI skill** | A reusable instruction pack that makes an AI do one job well |
| **Prompt** | The text you send to an AI assistant |
| **`SKILL.md`** | The file containing a skill's instructions |
| **Prompt engineering** | The craft of writing instructions that produce reliable AI output |
| **Workflow** | Several skills or steps combined to complete a larger task |
| **Fork** | Your own copy of a repository on GitHub |
| **Pull request (PR)** | A proposal to add your changes to a repository |
| **Open source** | Software or content that anyone can use, modify, and share |
| **MIT license** | A permissive license that allows free use, including commercial use |

---

## 🔗 Links and community

| | |
|---|---|
| 📦 **Repository** | [github.com/nafiz530/SkillShelf-Labs](https://github.com/nafiz530/SkillShelf-Labs) |
| 🐞 **Report a problem or idea** | [Open an issue](https://github.com/nafiz530/SkillShelf-Labs/issues) |
| 🤝 **Contribute** | [CONTRIBUTING.md](https://github.com/nafiz530/SkillShelf-Labs/blob/main/CONTRIBUTING.md) |
| 📜 **Code of Conduct** | [CODE_OF_CONDUCT.md](https://github.com/nafiz530/SkillShelf-Labs/blob/main/CODE_OF_CONDUCT.md) |
| ⚖️ **License** | [MIT](https://github.com/nafiz530/SkillShelf-Labs/blob/main/LICENSE) |

<div align="center">

**If SkillShelf Labs saves you time, give it a ⭐ so others can find it.**

*Free AI skills library · AI prompt templates · Reusable AI workflows · Open source*

</div>

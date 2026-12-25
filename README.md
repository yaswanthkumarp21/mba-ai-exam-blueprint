<div align="center">

<img src="assets/banner.png" alt="mba-ai-exam-blueprint: Practice papers and an answer key in your course's own exam pattern." width="100%">

# 📝 mba-ai-exam-blueprint

**Practice papers and an answer key in your course's own exam pattern.**

[![License: MIT](https://img.shields.io/badge/license-MIT-ffd54a)](LICENSE)
![Claude skill](https://img.shields.io/badge/Claude-skill-0f1a2e)
[![Stars](https://img.shields.io/github/stars/yaswanthkumarp21/mba-ai-exam-blueprint?style=flat)](https://github.com/yaswanthkumarp21/mba-ai-exam-blueprint/stargazers)

[**Install**](#install) · [Testing](#testing-and-limits) · [More MBA skills](https://github.com/yaswanthkumarp21/mba-skills)

</div>

> Make practice papers from this folder

<img src="assets/exam-blueprint.png" alt="A practice question paper next to its answer key with a marks breakdown and model answer" width="100%">

## What you get

- Five question paper sets by default, or one if the exam is tomorrow
- For every answer: how to spot the framework, a marks breakdown, a sample answer and scoring tips
- Guides for marketing, finance, operations, strategy, HR, analytics, law and more

[**See an invented example**](examples).

## How to use it

Open Claude in your course folder. It reads the outline, past papers and slides, asks only for what is missing, and writes two Word files.

## Install

This is a standalone skill. You do not need any other skill with it.

**Claude Code**, in a terminal:

```bash
git clone https://github.com/yaswanthkumarp21/mba-ai-exam-blueprint.git ~/.claude/skills/mba-ai-exam-blueprint
```

On Windows PowerShell:

```powershell
git clone https://github.com/yaswanthkumarp21/mba-ai-exam-blueprint.git "$HOME\.claude\skills\mba-ai-exam-blueprint"
```

<details>
<summary><b>Or install it as a plugin</b></summary>

```bash
claude plugin marketplace add yaswanthkumarp21/mba-ai-exam-blueprint
claude plugin install mba-ai-exam-blueprint@mba-ai-exam-blueprint
```

</details>

<details>
<summary><b>claude.ai or the Claude desktop app</b></summary>

Click **Code → Download ZIP** at the top of this page, then upload the ZIP under **Skills** in Claude's settings. Code execution must be turned on. The skill was built and tested in Claude Code; it has not been tested on claude.ai.

</details>

**Needs:** Python 3.9 or newer. Word or LibreOffice only for PDF copies.

## Testing and limits

- **Tested:** 7 unit tests and 63 break tests pass, plus runs with made-up students.
- **Not yet tested:** The last fixes have not been rerun with a live student.
- It does not predict your exam. Do not publish course files you have no right to share. Claude can be wrong, so check the output.

## More MBA skills

Each one is separate: [case-annotate](https://github.com/yaswanthkumarp21/case-annotate) · [company-brief](https://github.com/yaswanthkumarp21/company-brief) · [resume-tailor](https://github.com/yaswanthkumarp21/resume-tailor)

## Feedback and license

Found a bug? [Open an issue](https://github.com/yaswanthkumarp21/mba-ai-exam-blueprint/issues). If it saved you an evening, a star helps other students find it.

[MIT](LICENSE) license.

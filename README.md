# USTenses Tutor: learn American English tenses with your AI assistant

Turn Claude (or any agent that supports skills) into a patient tutor for American English verb tenses. It tests your level, teaches one short lesson at a time, quizzes you, remembers your mistakes, and links every lesson to the free guides on [USTenses.com](https://ustenses.com/).

## Install

```bash
npx skills add skillnest-dev/ustenses-tutor
```

Using claude.ai instead? Download the skill folders from `skills/` as zip files and add them in Claude's Skills settings (if your plan supports skills).

## Start

| Command | What it does |
| --- | --- |
| `/find-my-level` | 10-question placement quiz, writes your study plan to `LEARNING.md` |
| `/learn-tenses` | Warm-up, short lesson, 5-question quiz, review of past mistakes |
| `/irregular-verb-drill` | Fast drill of irregular verbs grouped by sound pattern |
| `/check-my-tenses` | Paste your email or essay, get each tense error fixed and explained |

Your progress and the mistakes to review are saved in `LEARNING.md` in your folder, so the tutor picks up where you left off.

## How a lesson works

1. Warm-up: 2 questions on mistakes you made before.
2. Lesson: the rule in a few sentences, everyday examples, one common mistake.
3. Practice: 5 questions, one at a time, with a reason after each answer.
4. Explain it back: you say the rule in your own words.
5. Wrap-up: score, progress saved, next step.

## Lessons

Each lesson links to a full guide on USTenses.com: simple past vs present perfect, irregular verb sound patterns, past participle mistakes, "have went" and other spoken forms, lay/lie and rise/raise, American vs British forms (gotten, learned), tense comparisons, and common mistakes.

## More skills

Find more safe, scanned Claude Code skills at [SkillNest](https://skillnest.dev/).

## License

MIT

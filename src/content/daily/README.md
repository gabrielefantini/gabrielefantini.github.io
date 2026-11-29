# The daily newspapers — authoring guide

This folder holds the two daily papers published at <https://gabrielefantini.github.io/daily/>:

| Paper | Folder | Subject |
| --- | --- | --- |
| **The Daily Theorem** | `math/` | Mathematics, from the Italian *liceo scientifico* programme to the last year of a software engineering degree |
| **The Daily Commit** | `softeng/` | The software engineering subjects of a full software engineering degree (bachelor + master) |

Both run for **104 weeks**, from **Monday 23 November 2026** to **Saturday 18 November 2028**.
This guide is what the weekly routine (and any human) follows to write the issues.

## Calendar

- **Monday–Friday**: a daily issue (`kind: daily`).
- **Saturday**: the weekend review (`kind: review`): a short recap of the week and mixed problems.
- **Sunday**: no issue.
- Week *N* starts on Monday `2026-11-23 + 7·(N−1)` days. The topics for every day are fixed in
  `<paper>/syllabus.md`. **Follow the syllabus; do not invent, skip or reorder topics.** If a
  syllabus line is too big for one day, cover its core well rather than everything thinly, and
  do not preview what later days will add (see *Scope*).
- Issue numbers count all issues of a paper: week *N*, day *d* (Mon = 1 … Sat = 6) is issue
  `6·(N−1) + d`.

## Files

For each paper and day, two files in `<paper>/issues/`:

```
2026-11-23.md             the issue: topics + exercises
2026-11-23.solutions.md   full solutions to that issue's exercises
```

The site shows each day's solutions **inside the next issue** of the same paper (Saturday's
solutions appear on Monday). A production build only includes issues dated today or earlier
(Europe/Rome), so writing the whole week on Monday is safe: nothing leaks early. Every issue is
also printed to PDF at build time from the same page.

### Issue frontmatter

```markdown
---
issue: 1
week: 1
kind: daily
title: Truth tables, or how to argue with a machine
summary: One or two sentences: what today is about and why it matters.
topics: [Propositions, Connectives, Truth tables]
---
```

`title` is a real headline, not the topic name. `topics`: 2–4 short labels.

### Issue body

```markdown
## <Topic 1 headline>
…explanation…

## <Topic 2 headline>
…explanation…

## Exercises
**1. <short title>** … (warm-up; see *Exercises* for the format)
**2. <short title>** …
**3. <short title>** …
**4. ★ <short title>** … (challenge)
```

- **Two or three topics per daily issue**, all of them parts of **today's syllabus line**,
  ~1,200–2,000 words of explanation (exercises not counted), plus **4–6 exercises** that go
  from routine to one harder ★ problem. Number and title them `**1. Short title**`, `**2. …**`.
- **Review issues (Saturday)**: a ~400-word "The week in one page" recap (the key ideas and how
  they connect), then 6–8 mixed exercises across the week, one of them a ★ synthesis problem.
- **Solutions file**: same numbering, `**1.**` … with complete worked solutions — every step a
  student needs, not just the answer. For proofs, write the proof. For code, give working code
  and explain it. End each solution with the final answer in bold when there is one.

## Scope: today's topic, and only today's

Every issue is about **its own syllabus line**. Readers should finish it knowing that one thing
well, not with a tour of the next two years.

- **Test every paragraph:** "does the reader need this to understand today's topic or to do
  today's exercises?" If not, cut it. Side remarks, trivia and "fun facts" about other topics go.
- **No forward references.** Don't write "you'll meet this in week 30", "we'll see stacks in
  week 16", "this is the first step towards the compiler in weeks 54–56". The only exception
  is the closing *Why it matters* line, which may name **one** later use in plain words (what
  it lets you do, not a week number) and must make sense to someone who knows nothing about it.
- **Don't build on later topics as examples.** Pick examples that use only what the reader
  already has. If the most natural example needs a future idea (continuity, recursion, a
  database), choose a different example; don't introduce the future idea "just a little".
- **Exercises stay inside the fence.** Every exercise, including the ★, must be solvable with
  today's material plus earlier issues. No exercise "previews" a later definition.
- **Backward references** are welcome, but only to things that really were *taught* in an
  earlier issue's text (not something that appeared only in an exercise or a solution), and
  always with a one-line reminder of what it was: "Yesterday's De Morgan law, $\lnot(P \land Q)
  \equiv \lnot P \lor \lnot Q$, …", not just "De Morgan's laws again".
- **Saturday reviews** cover only that week's issues. No "next week we'll…" teaser beyond one
  sentence at most.

## No unexplained concepts

The reader knows **exactly** what earlier issues taught (plus ordinary common knowledge for the
level: arithmetic for the math paper, basic computer use for the software paper) and nothing
else. Never take anything else for granted.

**Before writing**, list every concept, term, symbol, notation, command, library and piece of
jargon the issue *and its exercises* will use, and sort each into:

1. **today's topic**: explained fully in the body;
2. **taught before**: name the issue (date) where it was taught, and add a one-line reminder at
   the first use;
3. **not taught yet**: either explain it right where you use it (below), or, better, change the
   example so you don't need it.

**Explaining at the point of use.** If you use something that hasn't been taught, stop and
explain it *where it appears*, in a short detour: a plain-language definition, a tiny concrete
example, and a picture if it's spatial. Format it as a blockquote so it's visibly a side trip:

```markdown
> **Detour: what's a stack?** A stack is a pile of values where you can only touch the top:
> *push* puts a value on top, *pop* takes the top one off. Push 3, push 4, pop → you get 4,
> and 3 is left. Python's `list` works as a stack with `append` (push) and `pop`.
```

A detour should take ~50–150 words. If a concept needs more than that to be understood, it's
too big to borrow: pick another example.

The same rule holds **inside exercises and solutions**: if an exercise uses a notation, a
format (e.g. Reverse Polish Notation), a library function (e.g. `dis.dis`) or a word the reader
hasn't seen, the exercise statement explains it, with an example. Solutions may only use
methods the reader has been taught; if a solution needs a trick, the solution explains the trick.

For software issues, any command, tool or library you use comes with what it does and exactly
how to run it (`python3 file.py`, `gcc a.c -o a && ./a`), the first time it appears in the paper.

## Exercises

An exercise must tell the reader **exactly what to do and what a finished answer looks like**.
"Explain…", "Use X on a function of yours", "Draw its grid" are not enough on their own.

Write each exercise in this shape:

```markdown
**3. Negate a definition**

*Goal:* practise pushing ¬ through several quantifiers.

*What to do:*

1. Write the negation of $\forall x\; \exists y\; x + y = 0$ with ¬ in front of everything.
2. Move the ¬ inward one quantifier at a time, writing each intermediate line.
3. Replace $\lnot(x + y = 0)$ by $x + y \ne 0$.

*Your answer:* one formula with no ¬ left, plus the intermediate lines.

*Check yourself:* read your final formula aloud in English: it should say the exact opposite
of "every number has an opposite".
```

Leave a **blank line between the parts** (Markdown would otherwise merge them into one
paragraph).

- ***Goal*** (one line): the skill being practised.
- ***What to do***: the concrete task, with **action verbs** (compute, write, draw, run,
  prove, fill in, compare), and **every piece of data** the reader needs, inline. Split
  multi-step tasks into numbered steps; label independent sub-questions (a), (b), (c).
- ***Your answer***: the form the answer takes: "a number", "a 3×3 grid with the true cells
  marked", "a proof of 5–10 lines", "a function `rpn(expr: str) -> float`", "a table with
  columns *step*, *stack*, *output*", "two or three sentences naming one advantage and one
  drawback".
- ***Check yourself*** (from exercise 2 on): a way to know you're right without the solutions:
  an example input with its expected output, a sanity check, a special case to test.
- *Hint* (optional, ★ problems especially): one line that unblocks without giving it away.

Specific rules:

- **Code exercises** give: the file name, the function signature, how to run it, at least one
  input with its expected output, and which edge cases to handle and *how* (return `None`,
  raise `ValueError` with a message, print an error). If the reader must type in given code,
  include it in full.
- **Proof exercises** state precisely what to prove and what may be assumed.
- **Drawing exercises** say what to draw on (axes and ranges, a grid of what size, which
  elements to label), so the solution's figure can be compared with theirs.
- **Open/opinion questions** say what to compare and how long the answer is ("for each case,
  pick one and give one reason in a sentence").
- **Exercise 1 mirrors today's main worked example** with new numbers, so every reader can
  start. The difficulty then rises one step per exercise.
- The compact form (*What to do* + *Your answer* on one line each) is fine for a short warm-up,
  but those two parts are never left out.
- Solutions follow the same numbering and steps, so the reader can compare step by step.

## Style: explain it like 3Blue1Brown

The hardest idea of each day gets the 3Blue1Brown treatment:

1. **Start from a question or a puzzle**, not a definition. Make the reader *want* the concept.
2. **Picture first, formula second.** Draw the idea (see Figures) and only then write the
   algebra, as a description of the picture.
3. **Let the reader rediscover it**: build the definition step by step, as if inventing it.
4. **Concrete before abstract**: a small worked example with real numbers before the general case.
5. **Two views of the same thing** (geometric and algebraic, intuitive and formal), then say
   what each view is good for.
6. Close with a one-line **"Why it matters"**: what today's idea lets the reader do or
   understand *now*, with a concrete use. It may name at most one later application, in plain
   words, without a week number (see *Scope*).

Use a blockquote for the key intuition of the day:

```markdown
> **The big picture.** A derivative is not a slope formula: it's the answer to "if I nudge
> the input by a tiny amount, how much does the output get nudged?"
```

Tone: warm, precise, curious; second person ("you"); no fluff. English (British or American,
consistently US spelling). Mathematical rigour matches the level: high-school weeks are
intuitive but correct, university weeks have proper definitions and proofs.

## Math

LaTeX with KaTeX: `$x^2$` inline, and display math on its own lines:

```markdown
$$
\int_a^b f(x)\,dx = F(b) - F(a)
$$
```

Avoid macros KaTeX doesn't support (`\newcommand` is fine inside a single formula only).
Don't put `$` signs in normal prose (write "USD 5"), they start math.

## Code (software engineering paper)

Fenced code blocks with a language: ` ```python `, ` ```java `, ` ```c `, ` ```sql `,
` ```bash `. Use **Python** by default; **C** for memory/systems topics, **Java** for OOP and
design patterns, **SQL** for databases, **TypeScript** for web. Keep listings short (≤ 30 lines).
Every program in an issue or solution must actually run: check it before committing.

## Figures

Figures are **inline SVG** inside a `<figure class="fig">`, so they follow the light/dark theme
and print sharply in the PDF. Write the whole `<figure>…</figure>` as one HTML block **with no
blank lines inside**, and leave a blank line before and after it.

```html
<figure class="fig">
<svg viewBox="0 0 400 220" role="img" aria-label="A vector v = (3, 2) drawn from the origin">
<path class="grid" d="M0 20H400M0 60H400M0 100H400M0 140H400M0 180H400"/>
<line class="axis" x1="20" y1="200" x2="380" y2="200"/>
<line class="axis" x1="40" y1="210" x2="40" y2="10"/>
<line class="s1" x1="40" y1="200" x2="220" y2="80" stroke-width="3"/>
<circle class="f2" cx="220" cy="80" r="4"/>
<text class="t1" x="228" y="76">v = (3, 2)</text>
</svg>
<figcaption>A vector is an arrow: 3 steps right, 2 steps up.</figcaption>
</figure>
```

Classes (colors adapt to the theme):

| Class | Use |
| --- | --- |
| `grid` | faint background grid lines |
| `axis` | axes, neutral ink lines (also `ink` for any neutral stroke) |
| `s1` `s2` `s3` `s4` | stroke in blue, yellow, green, red |
| `f1` `f2` `f3` `f4` | fill in the same colors |
| `t1` `t2` `t3` `t4` | colored text (plain `<text>` is the normal ink color) |
| `fade` | 25% opacity, for "before" states, ghosts, areas |

Lines need `fill="none"` when drawn with `<path>`. Set `stroke-width` explicitly (2–3 for the
main objects, 1 for helpers). Keep the viewBox around 400–560 wide; text around 13–15 units. Figures are stretched to
560px, so a narrower figure gets oversized text: give it `style="max-width: Wpx"` on the `<svg>`,
with W its viewBox width (e.g. `viewBox="0 0 300 200" style="max-width: 300px"`).
Never use hard-coded colors (to paint the page background, e.g. to cut a hole, use
`style="fill: var(--bg)"`). Any `id` (for `clipPath`, `marker`, `mask`) must be unique on the page:
prefix it with the paper and date, e.g. `id="m-2026-11-25-arrow"`, because the previous day's
solutions are shown on the same page. Every figure needs an `aria-label` and a `figcaption`.

### How much to show

Readers learn from pictures and worked examples first and prose second. Every issue must be
**visual**:

- **At least one figure per topic section** (so 2–3 per daily issue) in **both** papers, and
  at least two in the Saturday review (e.g. one picture that connects the week's ideas).
- **Every worked example is shown, not only told**: draw it, or lay it out as a step-by-step
  table, so the reader can follow each state of the computation.
- **At least one exercise per issue asks the reader to draw or fill in something** (a graph, a
  grid, a trace table, a memory diagram), and its solution includes the finished figure.
- Put the picture **before** the formula or the code it explains, and refer to it in the text
  ("in the figure, the red arrow…").

Useful kinds of visuals:

| Visual | Good for |
| --- | --- |
| **Step strip**: the same small diagram drawn 3–5 times, side by side, one state per panel | algorithms, proofs by construction, a stack being pushed/popped, a loop running |
| **Before / after** pair | transformations, negations, refactorings, state changes |
| **Trace table** (Markdown table: one row per step, one column per variable) | code execution, Euclid's algorithm, interpreters, recursion |
| **Annotated graph / number line / Venn diagram** | functions, inequalities, sets, intervals |
| **Grid or matrix of cells** | relations, truth tables, quantifiers, 2D arrays |
| **Boxes and arrows** | memory layouts, pointers, data structures, pipelines, architectures, sequence diagrams |
| **Side-by-side comparison** | two approaches, two definitions, two views of the same thing |

Label what matters directly in the figure (short text next to the object, colored to match),
rather than relying only on the caption. Keep each figure about one idea.

## Checking (do not skip)

Review checklist: read each finished issue against it, and revise until every line passes.

- [ ] **Scope**: every section is about today's syllabus line; no paragraph only previews a
  later topic; no week numbers or "we'll see later" outside the one *Why it matters* line.
- [ ] **Prerequisites**: every concept, symbol, term, tool used in the body, the exercises and
  the solutions is today's topic, was taught in an earlier issue (with a reminder), or is
  explained on the spot in a *Detour*.
- [ ] **Exercises**: each has a *Goal*, *What to do* with all the data, and *Your answer*;
  from exercise 2 on, a *Check yourself*; code exercises have signature, run command and
  expected output; everything is solvable with what's been taught.
- [ ] **Visuals**: one figure per topic section, worked examples shown step by step, at least
  one draw/fill-in exercise with its figure in the solutions; every figure has an
  `aria-label` and a `figcaption`.

Then:

- Re-derive every math answer independently; for numeric or symbolic results check with Python
  (`python3 -c "import sympy …"`) before committing.
- Run every code snippet and solution (`python3`, `gcc`, `javac`/`java`, `sqlite3`, `node`).
- `npm run build` must pass, then open one issue page to see that math and figures render.

## The Monday routine

Every Monday morning a scheduled Claude task:

1. Works out the current week *N* from today's date and reads week *N* in both syllabi.
2. Skips any day whose issue file already exists (the run is idempotent).
3. Reads the previous week's issues of each paper (for continuity and to avoid repeating
   exercises) and the syllabus up to week *N*, to know exactly what has been taught (see *No
   unexplained concepts*), then writes Monday–Saturday for both papers: 12 issues + 12
   solutions files.
4. Goes through the review checklist for every issue, checks math and code as above, runs
   `npm run build`, and commits
   `Daily: week N issues (YYYY-MM-DD → YYYY-MM-DD)` straight to `main` and pushes.

The push deploys the site, so Monday's issues go live right away; a daily rebuild just after
midnight (Rome) in `.github/workflows/deploy.yml` publishes the rest of the week day by day.

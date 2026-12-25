# NIOS Mathematics 211 · Fluency Lab

A standalone, browser-only arithmetic and algebra practice app. There are no
dependencies, servers, accounts, trackers or external resources.

## Run locally

Open `index.html` with any modern browser. Internet access is not required.
For reliable browser-local progress storage, use GitHub Pages or a local web server
(e.g. `python3 -m http.server 8000` from this folder and open
`http://localhost:8000`).

## Deploy using GitHub Pages

1. Create a new GitHub repository (for example, `NIOS-Fluency-Lab`).
2. Upload `index.html` and this README to the root of that repository.
3. In the repository, go to Settings → Pages, under Build and deployment select
   Deploy from a branch, select main and / (root), then save.
4. Open the Pages URL reported by GitHub once deployment is complete.
   The usual URL is `https://YOUR-USERNAME.github.io/NIOS-Fluency-Lab/`.

## Practice

- Concept: untimed, 100% target; clues on by default.
- Beginner: 5 minutes, 90% accuracy target; clues on by default.
- Intermediate: 4 minutes, 95% target; clues off by default.
- Proficient: 3 minutes, 95% target.
- Advanced: 2 minutes, 95% target.

The time budgets are half the corresponding earlier 20-question targets.
Every set contains 10 questions, drawn from 20 question templates with changing
numbers. Mixed sets contain five arithmetic questions and five signs/algebra
questions. You may select focused sets, or prioritize skills missed in recent sets.
A question may recur in future sets for spaced practice; the app avoids identical
questions from the immediately preceding set when possible.

A timed set automatically submits when the clock expires. The pace display shows
the remaining time per unanswered question, average time per answer, checkpoints
and skip suggestions. The optional clue explains the method, and a second clue
shows a similar worked example. Answers are graded only after submission.
Whole numbers, fractions, mixed fractions, exact decimals, equivalent fractions,
and optional 'x =' are supported. Avoid rounding repeating decimals.

For concept mastery, obtain 10/10 in any mixed set. For timed mastery, the latest
three unassisted mixed sets must each score at least 9/10 within the time limit;
the aggregate must meet the target (at least 27/30 for Beginner, 29/30 for the
higher levels). These are practice targets, not official NIOS standards.
Any set where clues were visible is marked assisted. Focused or assisted sets
are useful for learning but do not qualify for timed level mastery.

Progress is stored on the current browser/device, up to the latest 250 sets.
The Progress screen exports history to CSV or clears it. Refreshing or closing
an unfinished set discards it; completed results are retained. Clear browser
data or change origins/devices and the history is not automatically transferred.

## Pen-and-paper practice / PDF

1. Choose the practice focus (mixed, calculation, algebra or mistake review).
2. Under Pen-and-paper practice, choose a time target (10 minutes by default) and select **Generate paper test**.
3. Choose **Print / save test PDF**. Print in A4 portrait or choose Save as PDF from your browser's printer/destination options. Use 100% scale and disable browser-generated headers/footers if shown.
4. Choose **Print / save answer key** separately for checking and the immediate concept/technique/strategy debrief. The set codes must match.
5. Select **Generate another paper test** for a fresh set. A generated paper does not start the online timer or update online mastery history. The paper test and its matching key remain available until another paper is generated or the page is reloaded.

The print layout includes ten questions, working space and an answer line for each question. The test has no answers, clues or technique labels. The separate key includes answers, worked guidance and a short debrief form. All printing uses the browser's built-in print / PDF dialog; no extra files or internet access are required.

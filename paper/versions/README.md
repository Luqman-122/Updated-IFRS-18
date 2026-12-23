# Version log: IFRS 18 CFO paper

| Stage | Commit | Average grade out of 10 | What changed |
|---|---|---:|---|
| Before grading (v1) | `e6563d0` | 7.8 | First draft |
| After round 1 | `5eda580` | 9.2 | "Other" lines split; transition reconciliation, quarterly reports, expenses by nature, covenant options, owners and dates added |
| After round 2 (v2) | `74dfcf3` | 9.5, lowered to 9.4 on re-grading | "Audited" error corrected, table description corrected, terms explained before use, reading method disclosed |
| Final (v3) | `b127757` | 9.5 in every area | Impairments added to the EBITDA wording; summary statements cited |
| Word version | Commit after `b127757` | – | Converted from v3, same text |

- Before: `ifrs18-paper-v1-before-grading.md`
- After first grading: `ifrs18-paper-v2-after-grading.md`
- Final: `ifrs18-paper-v3-final.md`, identical to `../ifrs18-cfo-paper-v3.md`
- Evidence for each grade: `../grading-record.md`

The paper was called `ifrs18-paper.md` until v3, when it was renamed `ifrs18-cfo-paper-v3.md`. To see its full history: `git log --follow paper/ifrs18-cfo-paper-v3.md`

To see what grading changed: `git diff e6563d0 b127757 -- paper/ifrs18-paper.md`

The grades are Claude's own. The independent ChatGPT review is still to be done.

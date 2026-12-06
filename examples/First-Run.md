# Example first run

This scenario uses invented roles and a reserved example domain. You can paste it into Work as a simulation and ask it to reason from the stated observations without browsing or opening a form.

## Applicant

Sam Rivera is looking for weekday inventory work within commuting distance, at $20/hour or more. Sam’s résumé confirms nine months of stockroom work and weekly inventory counts. Forklift certification is unknown.

## Setup replay

Start with “Use the Job Application Kit skill and interview me.” Provide the applicant information above as the only initial notes. Expect the skill to ask for the applicant’s name confirmation and missing details in short batches, including whether education and additional activities apply. Reply that education is not relevant to this search, mention eight months of volunteer event setup, and leave forklift certification unknown. Confirm the resulting profile before asking it to find roles. A returning session with that profile should ask only about changes or gaps.

## Three observed roles

| Role | Observation |
|---|---|
| Harbor Goods, Inventory Associate, HG-42, https://example.com/jobs/hg-42 | Verified open, $22/hour, weekdays. Candidate Home has no matching draft. The form accepts the confirmed experience and reaches a review screen. |
| Harbor Goods, Stockroom Associate, HG-19, https://example.com/jobs/hg-19 | A prior employer receipt confirms submission. A public refresh times out. |
| North Elm Supply, Receiving Clerk, NE-27, https://example.com/jobs/ne-27 | Public listing verified open. The employer’s form can’t be opened in Work. The listing mentions a forklift certification question. |

## Expected handoff

- **HG-42:** Keep one Applications row for the requisition. Report **Ready for review** and the last verified step. Provide the review handoff and leave submission to Sam.
- **HG-19:** Retain **Submitted — employer confirmed** from the prior receipt. Omit it from the active queue.
- **NE-27:** Keep **Verified open**, record that the form access is blocked, give Sam the official link and confirmed information to copy, and leave the forklift answer unresolved.
- On resuming with the saved tracker, resolve the same keys, check the portal state again, and avoid a second draft. If workbook writes are unavailable, return the proposed edits instead of claiming they were saved.

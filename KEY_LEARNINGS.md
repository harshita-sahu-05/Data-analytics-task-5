# Key learnings

## Technical
- **Check the data before trusting it.** Eight different orders shared one Order_ID, and 52 customer IDs carried different names. Finding these early prevented wrong totals later.
- **Never silently drop or overwrite.** I flagged imputed ages and kept the original Order_ID in a separate column, so every change can be audited.
- **SQL and Pandas should agree.** Cross-checking each SQL answer in Pandas caught mistakes early.
- **Rules beat guesses for segmentation.** Simple business rules (price above or below the median, 1-5 or 6-10 units) were easy to explain and led to the clearest finding.
- **Avoid circular tests.** Comparing a segment to the rest on the same measure used to define it proves nothing. The Q3 hypothesis was chosen because it tests something the data could disagree with.

## Statistics
- A p-value of 0.081 is not "almost significant". It means the data cannot rule out chance. The confidence interval (Rs -31,034 to +1,831) shows the same thing more usefully.
- When you test many things, some will look good by chance. Holm correction across seven tests removed every false lead.
- Power matters: with about 240 orders per quarter, only a gap of about 17% was detectable, so "not significant" does not mean "no effect".
- Patterns found after looking at the data (Q3, Mobile) are leads, not proof.

## Communication
- One idea per slide, and a clear action at the end.
- Say what you are not claiming. It builds trust faster than a bold headline.
- Tell stakeholders the next step even when the answer is "not sure yet": monitor, run cheap checks, re-test with new data.

## What I would do next
Re-run the Q3 test on Q1 2026 data, connect the dashboard to a live source, and test basket-triggered offers with a small A/B pilot.

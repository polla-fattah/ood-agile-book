# Chapter 5 Review: Responsibilities, Extension, and Substitutability

Fork of [polla-fattah/ood-agile-book](https://github.com/polla-fattah/ood-agile-book). Edited files: the chapter [`content/book/chapter-05.md`](content/book/chapter-05.md) and its lecture slides [`content/slides/chapter-05.md`](content/slides/chapter-05.md). Every change in the chapter has a **Reviewer note** next to it explaining why; the slides carry no notes, so their changes are listed below. A formatted report of the whole review is in [`review-report/Chapter-05-Review-Report.pdf`](review-report/Chapter-05-Review-Report.pdf).

## What the chapter covers

Chapter 5 (Week 4) is the first SOLID chapter. It does not present the principles as a checklist. The chapter's question is *"which parts of this program change for different reasons, what may callers keep relying on, and how do we tell an internal improvement from a new feature?"*

| Principle or idea | Example in the chapter | Used in the running project? |
|---|---|---|
| Single Responsibility (SRP) | Confirmation wording moves from the coordinator into `ConfirmationFormatter` (Stage A) | **Yes** |
| Open–Closed (OCP) | `BorrowingPolicy` with `ReservationRules` (student) and `StaffReservationRules` (staff), chosen by a small selector (Stage B) | **Yes** |
| Behavioural contracts | The `BorrowingPolicy` contract table; pre- and postconditions, invariants | **Yes** |
| Liskov Substitution (LSP) | `IntHistory` and the invalid `PositiveOnlyHistory`, repaired with `PositiveHistory` | No, isolated example |
| Refactoring discipline | Stage A (structure) and Stage B (behaviour) kept in separate steps | **Yes** |
| Static analysis | `javac -Xlint:all`, a manual smell review and PMD 7.28.0, compared | **Yes**, the Week 4 lab |

Its strongest points are the two-stage plan, the honesty about what the design does *not* yet achieve (the remaining selector, the trusted category argument), and the insistence on evidence over principle names.

## Changes made and why

| # | Where | Change | Why |
|---|---|---|---|
| 1 | Intro | One ~90-word sentence of learning outcomes became a bullet list | Easier to scan; each principle's name stands next to the skill it supports |
| 2 | Intro | The "what to read / what to do" paragraph became a table; US-02 is named in plain words | The paragraph mixed section numbers, step numbers, two projects and a tool download. US-02 was never defined in this chapter |
| 3 | 5.1 New rule | Worked boundary-case table for the student and staff policies | "0, 1 or 2 existing reservations" is easy to misread as "at most two in total". Values are taken from `Chapter05Checks` |
| 4 | 5.1 Success | "Half-open" explained in one clause with an example | The term was used here, but "exclusive end" first appears in 5.4 |
| 5 | 5.2 Stage A | `ConfirmationFormatter` listing added | The section described the class but showed only the two-line call. The full class makes the "one input, one output, no authority" claims checkable |
| 6 | 5.2 Stage A | "Seam" defined, using the Appendix D glossary wording | The term is first defined in Chapter 11 |
| 7 | 5.3 OCP | Both policy classes shown side by side | They were named but not shown. Seeing that they differ only in two constants sets up "Would something simpler do?" |
| 8 | 5.3 OCP | The four-argument → five-argument delegation in code; "overload" defined | The compatibility idea of Stage B was described only in words |
| 9 | 5.3 OCP | The `policyFor` selector and its fields in code | Points at the exact lines that are still open to change |
| 10 | 5.5 LSP | `IntHistory` and `PositiveOnlyHistory` listing plus a call-by-call trace table | The chapter's only runnable LSP example showed just two client lines |
| 11 | 5.5 LSP | The three faulty variants as a table, plus the rule "require no more, promise no less" | Links each variant to precondition, postcondition or invariant, which the paragraph left implicit |
| 12 | 5.5 LSP | `PositiveHistory` composition listing | Makes "composition, not inheritance" visible in one line |
| 13 | 5.6 Checks | "Snapshot checks" and "AQ-01–AQ-05" explained | Both terms were used without explanation in this chapter |
| 14 | 5.9 Habits | Clarified the "passed LSP demo" row | The original wording was hard to parse on first reading |
| 15 | 5.11 Questions | Pointer to model answers in the companion | Nothing told students the answers exist |

## Slide changes

The slides already had much of what the chapter lacked (the formatter, policy, overload, selector and `PositiveHistory` code, and an LSP figure). The slide changes fill the remaining gaps and follow the deck's own conventions: one idea per slide, bold key phrases, tables where the chapter uses tables.

| # | Slide | Change | Why |
|---|---|---|---|
| S1 | How to Use This Chapter | Bullets became a four-row table (Core reading, Required practice, Lab tool, Optional) | Same reason as change 2 |
| S2 | 5.1, new: Boundary Cases for the Two Policies | Six boundary rows and one line on off-by-one errors | Matches change 3 |
| S3 | 5.1: Boundaries That Stay Fixed | Sub-bullet defining half-open with an example | Matches change 4 |
| S4 | 5.2: The Cost of the New Boundary | "Seam" defined | Matches change 6 |
| S5 | 5.5: Other Faulty Variants | Bullets became a three-row table plus the rule of thumb | Matches change 11 |
| S6 | 5.6: Read the Tests in Relation to the Change | Snapshot checks explained | Matches change 13 |
| S7 | 5.6: What Stage B Adds | AQ-01 to AQ-05 explained | Matches change 13 |
| S8 | 5.9: Mistakes 4 to 6 | Clarified the "passed LSP demo" row | Matches change 14 |
| S9 | 5.11: Concept Questions | "Write your own answer first", pointer to companion Section 9 | Matches change 15 |

All added code is copied from the book's own companion file (`content/companion/chapter-05.md`), so it matches the tested project. The only new lines are two `// ...` comments marking where the overload excerpt in change 8 is shortened.

## Verification

- Assembled the companion's Stage B (`after`) version and ran it with Java 17: **34** regression checks, **5** acceptance examples and **44** Chapter 5 checks passed; the separate LSP example printed its three expected lines.
- Called both policies directly with every row of the new boundary table (change 3); every result matched the table.
- Checked that every added Java line in the chapter appears in the companion file.
- No Java code, test, test count or figure was changed.

## Feedback not applied (left for the author)

- **Section order.** Section 5.3 relies on the idea that two policies can disagree yet share one contract, but the vocabulary for contracts arrives in 5.4. Swapping 5.3 and 5.4 would help, but it would renumber sections across the book, slides and companion.
- **Length of the PMD material in 5.1.** The download, digest check and rule-set details interrupt the change-pressure argument. They might sit better in the companion or the lab sheet, with a short pointer in the chapter.
- **Admin text in the opening.** Lines about the week, learning outcomes and readings belong in an instructor box, not the chapter body.

# Chapter 8 Review: Creating and Connecting Objects

Fork of [polla-fattah/ood-agile-book](https://github.com/polla-fattah/ood-agile-book). Edited files: the chapter [`content/book/chapter-08.md`](content/book/chapter-08.md) and its lecture slides [`content/slides/chapter-08.md`](content/slides/chapter-08.md). Every change in the chapter has a **Reviewer note** next to it explaining why; the slides carry no notes, so their changes are listed below. A formatted report of the whole review is in [`review-report/Chapter-08-Review-Report.pdf`](review-report/Chapter-08-Review-Report.pdf).

## What the chapter covers

Chapter 8 (Week 7) teaches five Gang-of-Four patterns. It does not present them as a catalogue. The chapter's question is *"which responsibility needs a boundary, and what is the smallest design that makes it clear?"*

| Pattern | Example in the chapter | Used in the running project? |
|---|---|---|
| Factory Method | `ExportJob` with a `createExporter()` hook, compared with a simple factory | No, isolated example |
| Abstract Factory | `ReceiptFamily` giving matching heading and body renderers | No, isolated example |
| Builder | Immutable `ReportRequest` built step by step and validated | No, isolated example |
| **Adapter** | `LegacyDirectoryAdapter` translates the university directory's codes (`S`/`T`, `Y`/`N`, null, failures) into the app's `Borrower` | **Yes**, the one pattern the project adopts |
| Decorator | `AuditedSender` and `RetryOnceSender`, where wrapping order changes the result | No, isolated example |

Its strongest point is that it teaches **when not to use a pattern** (Section 8.7) and treats failure semantics (absence vs. outage) as part of the design.

## Changes made and why

| # | Where | Change | Why |
|---|---|---|---|
| 1 | Intro | One 90-word sentence of learning outcomes became a bullet list | Easier to scan, and the five pattern names are visible |
| 2 | Intro | A ~200-word "what to read / what to do" paragraph became a table, and "63-invocation baseline" is now explained | The paragraph mixed section numbers, step numbers and two projects. The jargon was never defined |
| 3 | 8.2 Factory Method | Added `PlainJob`/`HtmlJob` code beside `simpleExporter` | The text says the two differ in *where the next change lands* but showed only one of them |
| 4 | 8.3 Abstract Factory | Added code and a class diagram (new Figure 8.2) | It was the only creational pattern with no code and no diagram, and its main idea (one factory, matching roles) is structural |
| 5 | 8.5 Adapter | Added the core `find()` method | This is a core section with no code. The method can now be checked row by row against the translation table |
| 6 | 8.5 Adapter | One sentence on object vs. class Adapter | GoF describes both, and the chapter used "object Adapter" without saying what the alternative is |
| 7 | 8.5 Adapter | The book-wide chapter roadmap became a short aside | It interrupted the Adapter explanation |
| 8 | 8.6 Decorator | Added `RetryOnceSender` code and the two nesting orders in code | "Audit outside retry" was hard to picture. Two constructor lines make it concrete |
| 9 | 8.11 Questions | Pointer to model answers in the companion | Nothing told students the answers exist |
| 10 | Appendix A, slides | Figure 8.2 renumbered to 8.3 | Keeps cross-references correct after inserting the new figure |

## Slide changes

The slides already had some of what the chapter lacked (the `PlainJob`/`HtmlJob` code, the Adapter `find()` code and an unnumbered Abstract Factory figure). The slide changes fill the remaining gaps and follow the deck's own conventions: one idea per slide, `(1 of 2)` splits for long code, bold key phrases.

| # | Slide | Change | Why |
|---|---|---|---|
| S1 | How to Use This Chapter | Four bullets became a table (Core, Working knowledge, Minimum lab, If you want more) plus one line explaining the 63 JUnit runs | Same reason as change 2: separates *what to read* from *what to do* |
| S2 | 8.2, new: Where Does the Next Format Land? | A third format (Markdown) is a new subclass in one design and an edited conditional in the other | Turns "different extension mechanisms" into a concrete change students can picture |
| S3 | 8.3, new: The Family in Code (1 of 2, 2 of 2) | `ReceiptFamily`, `HtmlFamily` and the `receipt` client | Matches change 4; Abstract Factory had no code on any slide |
| S4 | 8.3: The Family → Figure 8.2: Abstract Factory | Figure given its number | The deck's figures now match the chapter's numbering (8.1, 8.2, 8.3) |
| S5 | 8.3, new: Figure 8.1 Against Figure 8.2 | Four-row table: what varies, how, where the client meets it, products | Students most often confuse these two patterns |
| S6 | 8.5: An Object Adapter | One bullet on the class Adapter | Matches change 6 |
| S7 | 8.5, new: Read `find` Against the Table | Each line enforces one row; no `RuntimeException` catch and no default category | Matches the reviewer note on change 5: review code against the contract |
| S8 | 8.6, new: Nesting Is Written in the Constructors | The two composition lines and the three marks of a Decorator | Matches change 8, placed just before the order figure so students predict first |
| S9 | 8.11: Diagnosis Questions | "Write your own answer first", pointer to companion Section 10 | Matches change 9 |

All added code is copied from the book's own companion file (`content/companion/chapter-08.md`), so it matches the tested project.

## Feedback not applied (left for the author)

- **Prose density.** Many paragraphs stack hedges ("does not… does not… is not"). They are accurate but tiring. Fewer, stronger sentences would read better.
- **Admin text in the chapter body.** Lines about LOs, the module descriptor and the midterm scope belong in an instructor box, not the opening.

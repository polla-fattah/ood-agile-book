# Chapter 4 review: From Requirements to an Iteration

Chapter 4 is a strong chapter. It turns a backlog into a plan the team can afford and check, and it stays honest about what exists, what is proposed and what is only planned. This review keeps that voice and that argument. What changes is how easy the chapter is to follow:

- an extra example where the existing ones are too simple;
- numbers where the text only gives advice;
- tables where one paragraph mixed several kinds of information;
- one diagram where the idea is a whole flow.

One additional change (#11) corrects a mismatch between the chapter excerpt and the companion listing.

Page numbers (p. N) are the printed page numbers of the chapter (pp. 57-74). Section marks (§N) refer to the Chapter 4 companion file. New examples are labelled as proposed, in the chapter's own style. Changes #6 and #7 reuse the author's own script and recorded output from the companion; this review did not run the Java code.

No Java code, check count or assessment rule changes.

## Chapter text: 11 proposed changes

| # | Section | Change | Why |
|---|---|---|---|
| 1 | Intro (p. 57) | The "what to read / what to do" paragraph becomes a table | It mixed section numbers, step numbers and two projects |
| 2 | 4.2 (pp. 60-61) | One low-fidelity sketch of View C beside the table | Only tables are shown; a sketch makes the screen easier to picture |
| 3 | 4.3 (p. 63) | New example AQ-06: several reservations for one item | AQ-01 to AQ-05 involve at most one existing reservation |
| 4 | 4.4 (pp. 64-65) | Worked replanning table: forecast, overrun, decision | The chapter says what to do when four hours become nine, but never shows the recalculated plan; the companion gives only a one-sentence total |
| 5 | 4.5 (p. 67) | Checklist for US-02: story criteria against Definition of Done | The two ideas are explained apart, never together |
| 6 | 4.6 (p. 68) | Short excerpt from `scripts/check.sh` | The text says the script "must stop" but never shows how |
| 7 | 4.6 (p. 69) | Annotated output of the deliberate assertion failure | Students see that a failure occurs, not how to read it |
| 8 | 4.6 (p. 68) | Table: what the checks establish and what they do not | These limits are scattered across 4.1, 4.6 and 4.11 |
| 9 | 4.7 (p. 70) | One flow figure (new Figure 4.2) from vision to evidence | The chain is spread over Sections 4.3 to 4.7 |
| 10 | 4.11 (p. 73) | Pointer to the model answers, and "write your own answer first" | The intro says the companion has model answers; the questions never say so |
| 11 | 4.6 (p. 68) | Show the third AC-02 assertion, or label the excerpt as shortened | The real check has one more line than the excerpt, and it is the one that links to "contents are kept, not just the count" |

## Proposed text for each change

### 1. Intro table (p. 57)

| You do | Where | On which project |
|---|---|---|
| Read | Sections 4.1 to 4.7, running the checks in 4.6 | The supplied lending repository (a worked model) |
| Do | Steps 1 to 8 of Section 4.10 | Your team's project |
| Start early | Steps 6 and 7 (hosted CI needs a repository) | Your team's repository |
| Optional | 4.8 AI activity, 4.11 questions, 4.12 transfer challenge, the 4.10 extension | Varies by activity |

*Reviewer note:* the supplied repository is "a worked model and a starting point, not evidence of your team's own work" (p. 57). The table makes that split visible at a glance.

### 2. Sketch for View C (pp. 60-61)

Proposed design, not an implemented screen:

```
+----------------------------------------+
| Availability enquiry        [PROPOSED] |
| Equipment : [ CAM1            v ]      |
| Start     : [ 2026-10-22 ]             |
| End (excl): [ 2026-10-23 ]             |
|            [ Check availability ]      |
| Result    : Available                  |
| Note: no reservation is created.       |
+----------------------------------------+
```

*Reviewer note:* the chapter allows a wireframe to be "a table, a sketch or a simple sequence of views" (p. 60), so the tables are not a flaw. The sketch is an optional aid and keeps the proposal label.

### 3. New example AQ-06 (p. 63)

All dates are in 2026.

| ID | Given and enquiry | Expected outcome |
|---|---|---|
| AQ-06a | CAM1 reserved [20 Oct, 22 Oct) and [24 Oct, 26 Oct); enquire [22 Oct, 24 Oct) | Available; records unchanged |
| AQ-06b | Same two reservations; enquire [21 Oct, 23 Oct) | Unavailable; records unchanged |

*Reviewer note:* AQ-06a touches both reservations without overlapping either. An implementation that treated the end date as inclusive would wrongly report it unavailable, so the example tests the exclusive end at both edges of the gap. AQ-06b overlaps only the first reservation. The existing `LoanPeriod.overlaps` rule (start before the other's end, and the other's start before this end; companion §2.2) gives exactly these two answers.

### 4. Replanning table (pp. 64-65)

Invented planning data, like the original. Suppose the query implementation takes 9 hours instead of the 4 forecast (the chapter's own "four hours of implementation turn into nine", p. 65).

| Task | Forecast (h) | After the overrun (h) | After the decision (h) |
|---|---|---|---|
| Resolve the query contract and update examples | 2 | 2 | 2 |
| Implement the read-only enquiry behaviour | 4 | 9 | 9 |
| Thin interaction and invalid-input response | 3 | 3 | 2 (smaller interaction) |
| Query checks alongside regression checks | 3 | 3 | 3 |
| Review, integrate, notes, rehearsal | 2 | 2 | 2 |
| **Selected work** | **14** | **19** | **18** |
| Unallocated capacity within the 18-hour budget | 4 | -1 | 0 |

*Decision:* the overrun pushes the plan one hour over budget, so the team shrinks the interaction and says openly that no margin is left. It does not skip checks or call the work "almost done" (p. 65). The chapter itself notes that "sometimes the answer is a smaller interface" (p. 65). The question to ask is the chapter's own: "What complete, still useful outcome can we verify with the capacity left?"

*Reviewer note:* the companion (§5.5) already reaches the 19-hour total in one sentence. A table lets students see the arithmetic and the decision together.

### 5. Checklist for US-02 (p. 67)

| Condition | Comes from |
|---|---|
| A free interval returns "available"; an overlapping interval returns "unavailable" | Story's acceptance criteria |
| Equal or reversed dates return an identifiable invalid-input outcome | Story's acceptance criteria |
| Stored records are unchanged in contents, not just count | Story's acceptance criteria |
| Examples are checked and the run is reproducible | Definition of Done |
| A real review took place | Definition of Done |
| Code is integrated, notes are updated and the demonstration is repeatable | Definition of Done |
| The agreed automated check passed on the integrated revision and its result can be found | Definition of Done (added in this chapter) |

*Reviewer note:* a passing pipeline is one row, not the whole table. It does not show that a useful outcome was delivered (p. 67).

### 6. `check.sh` excerpt (p. 68)

From the companion's `scripts/check.sh` (§3.1), the lines that make the gate stop:

```bash
set -euo pipefail
...
java -cp build/classes Chapter02Checks
java -cp build/classes Chapter03AcceptanceExamples
echo "BUILD AND CHECKS PASSED"
```

Suggested sentence: "`set -e` ends the script at the first command that returns a nonzero exit status, and `pipefail` carries a failure through a pipeline. The final message is printed only if the compilation (the `...` above) and both check programs returned zero."

*Reviewer note:* the chapter says the script must stop when compilation or a check fails (p. 68). This excerpt shows how it does that, and the companion explains it only in §3.5.

### 7. Annotated failure output (p. 69)

The companion (§4) records the author's run after changing the AC-01 expectation to `== 2`. It returned exit status 1 and included:

```
All 34 chapter checks passed.
Exception in thread "main" java.lang.AssertionError: AC-01 one record
```

Suggested annotations:

1. The line `All 34 chapter checks passed.` shows that the first check program succeeded. The failure is in the second one.
2. The text `AssertionError: AC-01 one record` names the failed check. The label comes from the `require` call, so a clear label makes the log readable.
3. The line `AC-01 passed` will not appear, because `require` throws before that line is printed (companion §2.7).
4. The line `BUILD AND CHECKS PASSED` does not appear, and the exit status is nonzero. That is the evidence that the failure reached the result.
5. A missing JDK or a failed download would stop earlier, before any assertion, which is an environment failure, not a test failure (p. 69).

*Reviewer note:* the output above is the author's recorded run, not a new one. A student should paste their own.

### 8. What the checks establish (p. 68)

| Verified by the supplied checks | Demonstrated, not asserted | Not tested | Not claimed |
|---|---|---|---|
| Existing reservation behaviour: Chapter 2's 34 checks and Chapter 3's five acceptance groups, in the recorded environment | The scripted journey: confirm, reject the conflict, confirm the adjacent request, two stored reservations | US-02 (not implemented); a hosted CI run (none claimed, p. 69) | Concurrent use across processes; persistence across restart; authentication; catalogue validation |

*Reviewer note:* the companion warns that the 34 checks and the five groups are organised differently, so the total should not be described as 39 assertions (§1.1).

### 9. New Figure 4.2 (p. 70)

Figure 4.1 stays the review-and-CI loop. Proposed new figure (in this Markdown file it is written as Mermaid code; the PDF shows it drawn):

```mermaid
flowchart LR
  A[Vision and scope] --> B[Ordered backlog]
  B --> C[Selected thin slice]
  C --> D[Acceptance examples]
  D --> E[Capacity plan]
  E --> F[Implementation]
  F --> G[Review]
  G --> H[CI check]
  H --> I[Evidence map]
```

*Caption:* "Figure 4.2. The route from vision to evidence. Each stage's output supports the next; the evidence map in Section 4.7 records the links that matter."

### 10. Questions pointer (p. 73)

Add under Section 4.11: "Write your own answer first, then compare it with the model answers in the companion."

### 11. The AC-02 excerpt (p. 68)

The chapter's excerpt shows two assertions. The real check (companion §2.7) has three:

```java
require(conflict.equals("Rejected: item unavailable."), "AC-02 rejection");
require(coordinator.reservations().size() == 1, "AC-02 unchanged count");
require(coordinator.reservations().get(0).borrowerId().equals("B1"),
        "AC-02 original borrower preserved");
```

Suggested fix: show the third line, or add "(excerpt shortened)" to the code comment.

*Reviewer note:* the third line is what links AC-02 to the chapter's point that "contents are kept, not just the count" (p. 63). It checks only the first record's borrower, not its identifier, item or period. The companion's answer to question 5 already says to compare record identifiers, borrower and item identifiers and period bounds (§7.2), and the text for AQ-01 to AQ-05 could say the same.

## Not changed (left for the author)

- **The hosted workflow.** The chapter claims no hosted execution (p. 69), and the companion repeats it (§3.6). Running it in a real repository and reporting the result is the author's job, not a layout fix.
- **Invented hours.** The capacity figures stay as teaching data (p. 64). A sentence on how a team derives its own numbers would help, but that is new content.
- **Plain Java against JUnit.** The chapter explains its reason (p. 67). Whether to move sooner is the author's design choice.
- **Dense passages.** Some paragraphs carry several qualifications. Shortening them would change the author's voice.
- **Lecture slides.** Not reviewed. This review uses only the chapter text and its companion.
- **Question 6 and `|| true`:** The chapter's question on page 73 and the Companion's model answer both use `|| true`. This is not a chapter/companion inconsistency. The expression can hide a failed command by returning the success status of `true`, including when `pipefail` is enabled. The distinct `| true` pipeline behaves differently when `pipefail` is enabled; it should not be described as the expression used in the chapter's question.

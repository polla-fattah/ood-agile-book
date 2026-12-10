---
title: "Chapter 5: Responsibilities, Extension, and Substitutability"
description: "SOLID principles, Single Responsibility, Open-Closed, and Liskov Substitutability."
weight: 50
---

*OO Development and Agile Practices*  
*Designing, Testing and Evolving Software with AI Assistance*

The equipment officer asks for a different confirmation layout. In the same week the team is asked to demonstrate a second borrowing policy for staff. One developer proposes a subclass of the reservation coordinator. Another asks an AI assistant to “make the code SOLID” and gets back interfaces for almost every class and a rejection turned into an exception.

The code certainly looks more elaborate. But the team has not yet answered the questions that matter. Which parts of this program change for different reasons? Which behaviour is meant to vary? What may existing callers keep relying on? And how will anyone tell an internal improvement from a new feature?

Three old principles help with those questions: the **Single Responsibility Principle (SRP)**, the **Open–Closed Principle (OCP)** and the **Liskov Substitution Principle (LSP)**. Treat them as ways to reason about change and about contracts, not as a checklist to satisfy; a design is not better merely because it has more classes, interfaces or principle names in it. By the end of this chapter you should be able to:

- find the independent reasons a class has to change;
- apply **SRP** to separate one responsibility, and weigh the cost of the new boundary;
- justify an extension point (**OCP**) for a variation you have actually observed, without pretending that existing code must never change;
- describe a behavioural contract, and diagnose a subtype that breaks what its clients expect (**LSP**);
- make a small, protected refactoring, show that it is not a feature change, and report the evidence.

> **Reviewer note (Chapter 5 review):** the learning outcomes were one long sentence of about 90 words. As a list they can be checked off one by one, and each principle's name stands next to the skill it supports.

This is the first SOLID chapter. It sits in Week 4, supports LO1 and LO4 and the formative smell analysis, and does not change the module's assessment arrangements. Chapter 6 covers interface segregation, dependency direction and injection, Chapter 7 develops testing practice, and Chapter 11 gives a systematic treatment of smells and legacy refactoring. The Week 4 readings are the SRP, OCP and LSP chapters of Martin [6] and “Bad Smells in Code” from Fowler [7].

You start from Chapter 4's Java 17 reservation starter, its 34 regression checks and its five acceptance example groups. The availability enquiry (US-02, the user story that lets an officer ask whether an item is free for a period) is still planned. The staff rule in this chapter is a small variation that the book introduces for teaching: it does not mean US-02 is done, and it is not an approved university policy. The companion holds complete listings, intermediate versions, commands, model answers, teaching notes and verification results. Follow the two stages separately: **A, extract formatting without changing existing behaviour; B, add the documented staff variation while preserving the old student entry point.**

| | Sections | What you need to do |
|---|---|---|
| **Core reading** | 5.1 to 5.7 | Read and understand; 5.1 includes the PMD lab set-up |
| **Required practice** | 5.10 steps 1–7 (book's project), step 8 (your team's project) | All eight steps, including the review in step 6, with another person or labelled honestly as a solo self-review |
| **Lab tool** | 5.1 | PMD 7.28.0, a static-analysis tool that needs a one-time download; comparing its findings with your own reading is part of the lab |
| **Optional** | 5.8; the extension at the end of 5.10; 5.11; 5.12 | AI activity, scratch-copy experiments, questions and transfer challenge |

> **Reviewer note:** this was one paragraph mixing section numbers, step numbers, two projects and a tool download. The table separates *what to read* from *what to do*, so a student can see the required work at a glance. The paragraph above also now says in a few words what US-02 is, because this chapter never defined it.

## 5.1 Why would this code change? Change pressure on the service

### Start from the code we have

The current `ReservationCoordinator` validates arguments, counts a borrower's reservations, asks `ReservationRules` about count and duration, checks overlap, stores a new reservation and constructs a confirmation. Chapter 2 already moved string construction into a private method. Chapter 4 made the checks repeatable. We now have a useful baseline for asking whether a further boundary is justified.

The coordinator is not automatically wrong because it performs several steps. Coordinating a reservation necessarily involves several collaborators and decisions. The more useful question is whether unrelated changes repeatedly force edits into the same place.

Consider these proposed changes:

| Change pressure | Main knowledge involved | Current location |
|---|---|---|
| Change confirmation wording | Presentation of a completed reservation | Coordinator's private formatting method |
| Add a second count/duration policy | Borrower eligibility rules | Existing rule plus new selection behaviour |
| Change interval overlap semantics | Meaning of a loan period | `LoanPeriod` |
| Preserve records across restart | Storage lifetime and retrieval | Coordinator's in-memory list |
| Reject unknown equipment identifiers | Authority for equipment identity | Not implemented |

These are different concerns, but the table is not an instruction to create five interfaces immediately. The first two are the chapter's actual teaching changes. Persistence and catalogue integration remain future questions. Their possible existence is a reason to document a limitation, not sufficient evidence for building an extensibility framework now.

### Say what the new rule is before choosing a design

For the worked example, adopt this **illustrative requirement, invented for this book**:

| Category | Existing active reservations allowed before a successful request | Requested duration |
|---|---|---|
| Student | 0, 1 or 2 | 1 through 7 days |
| Staff | 0, 1, 2, 3 or 4 | 1 through 14 days |

A successful student request may therefore create the third active reservation; a successful staff request may create the fifth. Both policies reject negative counts and nonpositive durations. They decide only count and duration. Both still require a valid period and no overlapping reservation for the same item.

The cases that matter most sit at the edges of each range, because that is where an off-by-one mistake (`<` written for `<=`) shows up. These are the boundary cases the companion's checks use:

| Policy | Existing active reservations | Requested days | Result | Why |
|---|---|---|---|---|
| Student | 2 | 7 | Accepted | Both values at the upper limit |
| Student | 3 | 7 | Rejected | One reservation too many |
| Student | 0 | 8 | Rejected | One day too long |
| Staff | 4 | 14 | Accepted | Both values at the upper limit |
| Staff | 5 | 14 | Rejected | One reservation too many |
| Staff | 0 | 15 | Rejected | One day too long |
| Either | -1 | 1 | Rejected | Negative count |
| Either | 0 | 0 | Rejected | Nonpositive duration |

> **Reviewer note:** the rule was given only as ranges. “0, 1 or 2 existing reservations” is easy to misread as “at most two reservations in total”. Worked boundary cases remove that ambiguity, and they are the same cases students will meet again in the checks in Section 5.6. All values are taken from `Chapter05Checks` in the companion file.

This is a feature change. A staff request for fourteen days can now succeed where the existing four-argument operation would reject it. Moving the existing formatter is a refactoring only if its observable results remain the same. Combining those changes in one unexplained edit would make failures harder to interpret.

In the new example the caller supplies the category, and we trust the caller to do so. Nothing here authenticates staff status, persists a borrower profile or infers a category from an identifier. Passing `STAFF` is not proof that a person is staff. A production boundary would need an authoritative source for the category before accepting such a claim. That is part of the scope of this example, and not an implementation task that we silently completed by adding an enum.

### What counts as success at each stage

Stage A succeeds when the formatting responsibility has moved and existing outputs, exceptions, state changes and signatures remain compatible for existing callers. Stage B succeeds when the explicit category operation implements the new table while the old operation continues to mean student borrowing.

All stored records still count as active. Storage remains in memory, calls remain sequential and intervals remain half-open: a `LoanPeriod` includes its start day but not its end day, so `[20 Oct, 22 Oct)` and `[22 Oct, 23 Oct)` are adjacent and do not overlap.

> **Reviewer note:** “half-open” is used here without a reminder of what it means, and the reader only meets “exclusive end” later, in Section 5.4. One clause and an example make the term usable at this point. No cancellation, return processing, catalogue, email delivery or availability enquiry is added. Those boundaries stop a design exercise from turning by accident into an expansion of the system that nobody could review.

### Evidence from three sources: compiler, reading, analyser

The change pressures and the two-stage plan above say what we intend to do. Before changing anything, collect evidence about where the code is hard to change today, from three different sources.

A static-analysis tool examines source code without running it and reports patterns that often indicate problems. The Week 4 lab uses one for smell diagnosis. You will gather three kinds of evidence in this order: the compiler's, your own, and the tool's. Setting them side by side is the point of the lab.

**The compiler.** `javac -Xlint:all` asks the compiler for every optional warning. From the Chapter 4 repository root:

```bash
javac --release 17 -Xlint:all -d build/lint src/main/java/*.java src/test/java/*.java
```

On the Chapter 4 starter this prints nothing. That result is informative: the compiler checks language-level hazards such as unchecked conversions and fall-through, not whether message wording and eligibility belong in one class.

**Your own reading.** Do the manual smell review before you run any analyser, so that the tool's output has something to be compared with. Read `ReservationCoordinator` once for each of these four smells and write down each place where you find one, with the line or method:

| Smell | What to look for |
|---|---|
| More than one reason to change | A method that mixes eligibility, conflict search, record creation and message wording |
| Hidden construction | A class that creates its collaborators with `new` inside its own methods |
| Repeated or similar logic | Two loops over the stored list that differ only in the test applied, or rejection outcomes returned as plain strings that a caller must compare |
| Primitive values standing for concepts | Strings or integers that carry meaning (an identifier, a number of days, a rejection reason) without a type of their own |

For each finding, record where it is, what you observed, whether it matches a change pressure in the table above, and whether you would act on it. Also name one pressure from the table that the compiler did not report and that you found only by reading.

**The analyser: PMD.** The book uses PMD, version 7.28.0 [8], which runs on Java 8 or above [8]. Download `pmd-dist-7.28.0-bin.zip` from the project's GitHub release page, compare the file's SHA-256 digest with the one the release page shows for it (the companion records the digest that was checked), unzip it, and set the variable `PMD_HOME` to the unzipped `pmd-bin-7.28.0` folder. This is the only download the chapter asks for.

Before you read the output, here are five terms. **Cyclomatic complexity** counts the independent paths through a method: each `if`, loop or `case` adds one. **Cognitive complexity** is a variant that penalises nested conditions. **NPath** counts the possible execution paths through a method. A **God class** does too much and knows too much; a **Data class** holds data and little behaviour. In the Data-class line below, WOC, NOPA, NOAM and WMC are PMD's own measures of how much of a class is behaviour (the share of its public methods that are not accessors, its public attributes, its accessor methods and the summed complexity of its methods); you do not need them to read the result.

PMD ships many rules in categories, and the choice of rules is part of using it. On this five-file starter, the quickstart rule set reports 5 findings, all the same one: classes without a package, which the book chooses deliberately until Chapter 10. The code-style category reports 34, for example parameters that “could be final”. Neither helps a smell diagnosis. The lab therefore uses a small rule set of eight design rules from PMD's design category, kept in `config/pmd-smells.xml`, with PMD's default thresholds [9]: cyclomatic complexity from 10, cognitive complexity from 15, NPath from 200, God class, Data class, more than 10 methods, 10 or more parameters, and 30 or more imports. Run the compiler gate first, so that PMD can read the compiled classes, and then run the lab script:

```bash
export PMD_HOME=/path/to/pmd-bin-7.28.0
bash scripts/check.sh
bash scripts/pmd.sh
```

On the Chapter 4 starter it prints the following. The recorded run was on Windows, so the paths contain backslashes; elsewhere they use your operating system's separator:

```text
src\main\java\Reservation.java:3:	DataClass:	The class 'Reservation' is suspected to be a Data Class (WOC=0.000%, NOPA=0, NOAM=4, WMC=9)
src\main\java\ReservationCoordinator.java:10:	CyclomaticComplexity:	The method 'reserve(String, String, LocalDate, int)' has a cyclomatic complexity of 12.
[INFO] Found 2 violations.
```

Now interpret each finding the way you interpreted your own. The second one is **useful**: `reserve` has twelve independent paths because it validates identifiers, counts the borrower's records, applies eligibility, searches for a conflict and creates the record, which is your first smell seen from another side. The first one is **low-value here**: `Reservation` is deliberately an immutable record of an accepted booking, so holding data and little behaviour is its job. It does carry a question, though: where does the behaviour that uses its fields live? In this starter, it lives in the coordinator's confirmation wording. And PMD **missed** things you found by reading: it did not report the `ReservationRules` that the coordinator constructs for itself, and it cannot know that “borrower limit or duration” is one string for two different reasons. Placing each finding in one of the three groups (useful, low-value in this context, a concern the tool missed) is the comparison the lab asks for.

A finding is evidence to investigate, not an instruction. At this scale a tool may report items that do not matter, and it cannot know which changes your team expects. Rerun PMD after each stage of the practical activity: the complexity finding stays at 12 after Stage A and after Stage B, because moving wording and policy out changed who decides, not how many branches the sequence of checks has. The number moves only when you split that sequence. Extract Method alone can lower it while leaving every responsibility where it was, which is why a number is not a verdict. Record only output you actually produced.

## 5.2 One class, one reason to change? Responsibility and SRP

### A reason to change is more useful than a method count

SRP asks us to look at changes that come from different responsibilities. Martin's explanation ties those responsibilities to the people or groups whose needs drive the changes [1]. In this project, the people who decide borrowing limits may care about quite different things from the people who decide how an officer reads a confirmation.

That is more informative than counting methods. A class with several methods can serve one coherent responsibility, and a class with one method can mix policy, storage and presentation. Several requests from the same person may also concern different responsibilities, so an organisational chart is evidence about change and not a mechanical way to generate classes.

Suppose the coordinator's method stays short because it hands work to twenty tiny helpers. If those helpers all reach into the same mutable list and repeat the same decision logic, the design may still be hard to change. By contrast, `LoanPeriod` has a constructor, accessors and an overlap operation, and yet those methods describe one coherent idea of an interval.

### Pulling out a collaborator with a clear input

For Stage A, move the confirmation construction into `ConfirmationFormatter`. Its input is the immutable `Reservation` that has already been accepted. Its output is a string. It does not approve a request, add a record or send a message.

```java
public final class ConfirmationFormatter {
    public String format(Reservation reservation) {
        Objects.requireNonNull(reservation, "reservation");
        return "Confirmed: " + reservation.id()
                + " for " + reservation.borrowerId()
                + " on " + reservation.itemId()
                + " [" + reservation.period().start()
                + ", " + reservation.period().endExclusive() + ").";
    }
}
```

The string expression is the one from the old private `confirmationFor` method, copied character for character. That is what makes this step a refactoring: the same reservation produces the same text.

> **Reviewer note:** the section described the new class but showed only the coordinator's two-line call. The whole class is eleven lines, and seeing it makes the three claims in the paragraph above (one input, one output, no authority over reservations) checkable at a glance. The listing is copied from the companion file, Section 4.1.

The coordinator's final step becomes:

```java
reservations.add(reservation);
return formatter.format(reservation);
```

This keeps the existing order. Formatting is still done after the reservation is stored. The extraction does not add transaction handling or a rollback in case some future formatter fails. With the supplied deterministic formatter and a valid stored reservation, the ordinary path stays the same. If formatting later gains external dependencies, what happens on failure will need a design decision of its own.

Passing one coherent reservation object saves us from copying the formatting logic's inputs into a long list of unrelated arguments, because the object already carries the identifier, borrower, item and period. The formatter must not be handed the coordinator's mutable list just because it could find the same data there. That would give presentation access to storage decisions it has no need for.

The original private method was already a useful seam: a place where you can change what the program does without editing the code at that place (Chapter 11 returns to seams in Section 11.4). A separate class now gives a formatting change a named home, and lets us examine it directly without running a reservation scenario. The price is another file, another object and another call to follow. If the formatting were a stable one-line expression with no change pressure of its own, keeping the private method could be a sensible decision.

> **Reviewer note:** “seam” is first defined in Chapter 11 and the Appendix D glossary, six chapters later. The definition added here uses the glossary's own wording, so the term means the same thing in both places.

### What stays together, and why

The coordinator still creates collaborators directly and owns the list. This chapter does not claim that one extraction finishes its design. It makes one justified improvement and leaves the request workflow readable. Chapter 6 will look at how collaborators are supplied and which dependencies belong at the application boundary.

The numeric rules were already outside the coordinator, so do not claim to have separated them just now. What has really changed is that eligibility decisions and confirmation presentation now each have a name and a home, while the coordinator stays responsible for putting the steps of the reservation in order.

A short rationale might say:

> Confirmation wording can change independently of eligibility and conflict handling. Move it to a formatter that accepts an accepted reservation. Keep the returned text and storage order unchanged, and run existing exact-output checks.

That rationale names a reason, a boundary and evidence. “Applied SRP” names none of them.

### Keeping decisions out of the formatter

It is tempting to write a formatter that checks the requested duration and returns either a confirmation or a rejection. That brings a policy decision back into presentation and risks disagreeing with `ReservationRules`. Another formatter might allocate the reservation identifier because the identifier appears in the message. But presentation uses an identifier; that does not make presentation responsible for assigning it.

Ask which object has the information and the authority to make each decision. The coordinator knows the stored records and whether a request was accepted. The formatter knows how to show the accepted record. If we keep that distinction clear, later changes to wording are less likely to alter how reservations behave.

## 5.3 Making room for variation: OCP and anticipated change

### Which change are we protecting against?

OCP encourages a design where an anticipated kind of extension can be added without repeatedly rewriting stable behaviour [2]. The useful question is “closed against which change?” There is no helpful promise that every future requirement you can imagine can be added without touching existing code.

Here the variation we have actually seen is a count-and-duration decision for two borrower categories. It is not storage technology, notification transport, date arithmetic or authentication. A small interface expresses exactly that decision:

```java
public interface BorrowingPolicy {
    boolean mayRequest(int activeReservations, int requestedDays);
}
```

An interface gives the client a common type. A class declares `implements BorrowingPolicy` and supplies its public method, and `@Override` lets the compiler check that the declaration implements or overrides a matching method [3]. The interface does not supply the meaning of the operation by itself, so we also have to document its contract.

`ReservationRules` keeps its existing student predicate and implements the interface. `StaffReservationRules` implements the new staff predicate. The coordinator obtains a policy and asks it the same question each time. Overlap detection and storage are not copied into separate student and staff coordinators.

```java
public final class ReservationRules implements BorrowingPolicy {
    @Override
    public boolean mayRequest(int activeReservations, int requestedDays) {
        return activeReservations >= 0
                && activeReservations < 3
                && requestedDays >= 1
                && requestedDays <= 7;
    }
}

/** Illustrative teaching policy, not an approved institutional rule. */
public final class StaffReservationRules implements BorrowingPolicy {
    @Override
    public boolean mayRequest(int activeReservations, int requestedDays) {
        return activeReservations >= 0
                && activeReservations < 5
                && requestedDays >= 1
                && requestedDays <= 14;
    }
}
```

The two classes are siblings: each implements `BorrowingPolicy`, and neither extends the other. The only change to `ReservationRules` is the `implements` clause and the `@Override` annotation; its predicate is the one from Chapter 4.

> **Reviewer note:** the section named both policies but showed neither. Side by side, the student can see that they differ only in two constants, which is exactly the observation that the subsection “Would something simpler do?” asks them to weigh. The listings are copied from the companion file, Sections 5.2 and 5.3.

### Keeping the old entry point working

The completed coordinator keeps:

```java
reserve(borrowerId, itemId, start, requestedDays)
```

It hands over to a new overload that uses `BorrowerCategory.STUDENT`. The new overload also accepts an explicit category. Existing code therefore still compiles and keeps its student meaning, and you have to call the new form explicitly to choose staff behaviour.

```java
public String reserve(String borrowerId, String itemId,
                      LocalDate start, int requestedDays) {
    return reserve(borrowerId, itemId, start, requestedDays, BorrowerCategory.STUDENT);
}

public String reserve(String borrowerId, String itemId, LocalDate start,
                      int requestedDays, BorrowerCategory category) {
    Objects.requireNonNull(category, "category");
    // ... the same validation, count, overlap and storage steps as before, except:
    if (!policyFor(category).mayRequest(activeCount, requestedDays)) {
        return "Rejected: borrower limit or duration.";
    }
    // ...
}
```

An **overload** is a second method with the same name and a different parameter list; Java chooses between them by the arguments at the call site. The old four-argument method now contains a single line, so it cannot drift away from the new one.

> **Reviewer note:** “It hands over to a new overload” was the key compatibility idea of Stage B, but the reader had to picture it. The delegation is one line of code, and showing it makes the claim “existing code keeps its student meaning” visible. The excerpt is shortened from the companion's `after/ReservationCoordinator.java` (Section 5.5); the omitted lines are unchanged from Stage A.

Do not infer staff status from `borrowerId.startsWith("S")`. That would hide a new rule about identity in a convenient string convention. The synthetic identifier S1 in the demonstration is just a label, and the category argument is what selects the policy.

Every record for the same borrower identifier counts toward the active total, whichever overload created it. The implementation does not keep separate student and staff buckets, and it does not remember a borrower's category. If a caller supplies inconsistent categories, each request applies the category it was given to all of that borrower's existing records. This limitation comes from how the example is set up, and it is not a model of how a real system would authorise changes of category.

### The selector that is still there

The example keeps a small `switch` inside the coordinator to choose between the student and staff policies that it creates itself. Adding another enum category would still mean updating that selector, so the coordinator is not completely closed to new categories.

```java
private final BorrowingPolicy studentPolicy = new ReservationRules();
private final BorrowingPolicy staffPolicy = new StaffReservationRules();

private BorrowingPolicy policyFor(BorrowerCategory category) {
    return switch (category) {
        case STUDENT -> studentPolicy;
        case STAFF -> staffPolicy;
    };
}
```

The two `new` expressions and the two `case` arms are the code that is still open to change. A third category would add a field, an arm and an enum constant here, but would not touch the reservation algorithm.

> **Reviewer note:** the honest point of this subsection is “here is the part that is not closed”. Pointing at the exact lines makes the OCP limitation concrete, and it shows students what Chapter 6 will later move outward. The listing is copied from the companion file, Section 5.5.

The narrower improvement is that the reservation algorithm hands the varying rule to a policy. A change to the staff duration limit belongs in the staff policy, while overlap and storage stay as they are. The selector shows a decision about composition that Chapter 6 can move outwards when it discusses dependency injection. This deliberate middle step is easier to explain than pretending we need a factory framework for two rules.

```mermaid
classDiagram
    class ReservationCoordinator
    class BorrowingPolicy {
        <<interface>>
        +mayRequest(int, int) boolean
    }
    class ReservationRules
    class StaffReservationRules
    class ConfirmationFormatter
    ReservationCoordinator --> BorrowingPolicy : asks eligibility
    ReservationCoordinator --> ConfirmationFormatter : formats accepted record
    ReservationRules ..|> BorrowingPolicy
    StaffReservationRules ..|> BorrowingPolicy
    ReservationCoordinator ..> ReservationRules : creates
    ReservationCoordinator ..> StaffReservationRules : creates
```

**Figure 5.1.** The collaborations after Stage B. The solid arrows are associations: the coordinator holds a `BorrowingPolicy` reference and a `ConfirmationFormatter`. The dashed lines ending in a hollow triangle are interface realisations: `ReservationRules` and `StaffReservationRules` each implement `BorrowingPolicy`. The two plain dashed arrows are dependencies: the coordinator creates the concrete policy objects itself.

Those last two arrows are drawn on purpose. The interface gives the coordinator's algorithm one type to ask, but it does not remove the coordinator's dependence on the concrete classes. Chapter 2's notation table explains each symbol. When Chapter 6 moves object creation outward, the two dashed arrows should disappear from this diagram, which is a visible way to check that dependency direction really improved.

### Would something simpler do?

For these exact numeric rules, a single `BorrowingLimits` class with validated `maximumActive` and `maximumDays` parameters could also be reasonable. The two policies differ only in constants. A compact conditional could even be acceptable in a short-lived demonstration with no further variation expected.

The interface approach earns its place here by making the decision contract explicit and allowing separate policy behaviour to be examined. It becomes more valuable if policies later differ in more than limits. It also adds names and selection work. Do not justify it by asserting that two constants always require polymorphism.

Likewise, do not invent sponsor approval, network checks or a rule engine to make the abstraction look necessary. Those changes need their own requirements. The book's later changed-requirement exercise remains later work; this chapter uses only the small second rule stated above.

## 5.4 What can a caller rely on? Behavioural contracts

### Writing down what callers may rely on

A method signature tells us the types of the parameters and the result, and leaves many questions open. Can the method reject input with an exception? Does it change anything? Is the result the same every time for the same input? What exactly does `true` mean?

For `BorrowingPolicy`, use this contract:

| Aspect | Promise |
|---|---|
| Accepted input domain | Every pair of Java `int` values can be passed |
| Invalid numeric values | Negative count or nonpositive duration returns `false` |
| Decision | `true` exactly when the inputs satisfy that implementation's documented count/duration limits |
| Side effects | Does not create reservations, change a counter or perform external I/O |
| Repeatability | Same inputs and fixed policy configuration produce the same result |
| Scope of approval | Only count and duration; no assertion of item availability or borrower identity |

The student and staff implementations have different documented limits, so they can legitimately return different booleans for `(0, 14)`. A client of the common interface must not assume that every policy uses seven days. That limit belongs to the student policy's specific contract.

The interface is still meaningful because all implementations answer the same kind of question under common input and side-effect rules. An interface saying “do anything and return a boolean” would give clients almost nothing to reason with.

### Preconditions, postconditions and invariants

A **precondition** states what must hold before an operation for its promised behaviour to apply. A **postcondition** states what the operation guarantees afterwards. An **invariant** is a property maintained by an object's valid observable states. These terms help turn vague expectations into statements a reviewer can check.

For `LoanPeriod`, construction requires non-null dates with the start strictly before the exclusive end. Successful construction establishes that invariant. For the borrowing policy, negative counts are part of its accepted input domain and have a specified `false` result. Treating them as a forbidden precondition would change this particular contract.

Chapter 1 noted that returning `false` for a negative count treats an impossible input like an ordinary refusal, so a caller bug could look like a policy decision. This contract settles that question deliberately instead of leaving it implicit, and the two options have different costs. Returning `false` keeps every existing client working, because they branch on the result and never handle an exception, and it keeps the policy defined for every pair of integers. Treating a negative count as a precondition violation and throwing would signal a caller bug loudly, but it changes a result that existing callers and checks already rely on, and a new exception becomes part of every client's contract. Here, preserving behaviour decides the matter. In new code whose callers you control, the exception can be the better choice. Either way, write the choice into the contract.

For a successful reservation, the postconditions include one new stored record and a confirmation that identifies it. When a request is rejected for eligibility or overlap, the stored records stay unchanged. The order of the decisions matters too: the existing method checks count and duration before it builds the requested period and before it checks overlap. If you reorder those steps, the failure a caller sees can change.

Contracts include exceptional outcomes when callers rely on them. The existing four-argument operation rejects blank identifiers with `IllegalArgumentException`, null dates with `NullPointerException`, and an unrepresentable end date through Java's date exception. The new explicit-category overload rejects a null category. A refactoring is not the moment to tidy those outcomes quietly. A more consistent error model in the future would be a separate change to the API.

### Checking behaviour, not just return values

Suppose an implementation returns the expected rejection string but first inserts a reservation. A check on the string alone would miss the broken state guarantee. Suppose it returns `false` for a negative count on the first call and throws on the second. One isolated assertion would miss the repeatability problem.

Choose checks that correspond to real promises: inspect state after a rejection, cover accepted and rejected boundaries, and call policies through the common type. The companion includes direct policy checks and coordinator-level checks because each one observes a different risk. Direct checks make the boundaries of a policy easy to diagnose, and integrated checks confirm that the coordinator chooses and applies the right policy.

Passing examples are evidence, not a proof for every possible integer or call sequence. For predicates this tiny, reading the whole expression is a good complement to boundary tests. The absence of fields and external calls also supports the claim that the supplied implementations are stateless. A larger policy would need a different way of verifying it.

## 5.5 When a subtype breaks its promises: LSP and unsafe inheritance

### A subtype makes promises to clients

LSP asks whether clients that use a supertype can keep relying on that type's behavioural promises when they are handed a subtype. Liskov and Wing's treatment covers constraints on what inputs are required, what outputs are guaranteed, invariants, and how an object's state may change over its history [4]. Matching Java signatures is necessary for many substitutions, but it does not establish any of those behavioural properties.

In practice, a review asks whether a subtype requires more from the caller, guarantees less afterwards, breaks a property of valid state, or changes state in ways the supertype's contract ruled out. Different implementations need not give identical results in every situation; their differences must stay within what the common contract allows.

The staff policy is not a subclass of the student policy. Both implement the broader `BorrowingPolicy` contract. That matters: a client that was promised the student's seven-day maximum should not be handed an object that approves fourteen days while still claiming to fulfil that exact student contract.

### A counterexample you can run

The reservation classes do not need an inheritance hierarchy just to illustrate LSP. Use a separate teaching example, `IntHistory`, whose contract is to accept any `int`, append it once and keep earlier entries in order.

A client is entitled to do this:

```java
history.add(5);
history.add(-2);
```

It then expects `[5, -2]`. Now suppose someone writes `PositiveOnlyHistory extends IntHistory`, overriding `add` so that it throws when the value is zero or negative. It compiles, but the original client now fails on `-2`.

```java
// Contract: accept any int, append it once, and preserve earlier values in order.
static class IntHistory {
    private final List<Integer> values = new ArrayList<>();

    public void add(int value) { values.add(value); }
    public List<Integer> values() { return List.copyOf(values); }
}

// INTENTIONALLY INVALID SUBTYPE: strengthens the precondition of add.
static final class PositiveOnlyHistory extends IntHistory {
    @Override
    public void add(int value) {
        if (value <= 0) throw new IllegalArgumentException("Positive values only.");
        super.add(value);
    }
}
```

Trace the same client through each type:

| Call | Handed an `IntHistory` | Handed a `PositiveOnlyHistory` |
|---|---|---|
| `add(5)` | Values are `[5]` | Values are `[5]` |
| `add(-2)` | Values are `[5, -2]` | Throws `IllegalArgumentException` |
| Client's check for `[5, -2]` | Passes | Never reached |

The client did nothing wrong. Only the object it was handed changed.

> **Reviewer note:** this is the chapter's only runnable LSP example, but the text showed two lines of the client and described the subclass in words. The listing (copied from the companion file, Section 6.1) and the call-by-call trace let students see the failure happen, which is the evidence the next paragraph says a review needs.

The subtype has strengthened the input requirement. That extra restriction may make sense for some other domain object, but it breaks the contract of this supertype. Calling the exception “validation” does not repair the substitution. The key evidence is the valid supertype client and the changed observable result.

A second faulty variant might accept `-2` but ignore it. That avoids the exception while weakening the guarantee that every value is appended. A third might erase earlier entries whenever a new value arrives, which breaks the promise to preserve history. These are different failures, even though all of them can share the same `void add(int)` signature:

| What the subtype does with `add(-2)` | Promise it breaks | In contract terms |
|---|---|---|
| Throws an exception | Accept any `int` | Requires more from the caller (stronger precondition) |
| Silently ignores the value | Append it once | Guarantees less afterwards (weaker postcondition) |
| Erases earlier entries, then appends | Keep earlier entries in order | Breaks a property of valid state (invariant or history) |

A short way to remember the rule: a subtype may **require no more** and must **promise no less** than the type it replaces.

> **Reviewer note:** the three variants map one-to-one onto the review questions listed at the start of this section, but the paragraph left the student to make that link. The table makes it, and the one-line rule gives students something to carry into Question 6 and the transfer challenge.

### Repairing the relationship

One repair is to keep `IntHistory` accepting every integer, and to add a separate `PositiveHistory` type with an `addPositive` method. That method openly requires a positive value. It may hand storage to an internal `IntHistory`, but it does not present itself as a substitute for the broader type.

```java
// Separate type with an honest, narrower contract; not an IntHistory subtype.
static final class PositiveHistory {
    private final IntHistory entries = new IntHistory();

    public void addPositive(int value) {
        if (value <= 0) throw new IllegalArgumentException("Positive values only.");
        entries.add(value);
    }
    public List<Integer> values() { return entries.values(); }
}
```

This is **composition**: `PositiveHistory` *has* an `IntHistory` and uses it, instead of *being* one. Because it does not extend `IntHistory`, no client can pass it where an `IntHistory` is expected, so no client can be surprised by it.

> **Reviewer note:** without code, “composition” and “inheritance” can sound like two words for the same thing. The listing (copied from the companion file, Section 6.1) makes the difference visible in one line: `private final IntHistory entries` instead of `extends IntHistory`.

Composition alone is not a magic guarantee. If `PositiveHistory` still claimed to implement an interface that promises to accept every integer, the conflict would remain. The repair works because the public contract and the type relationship it advertises now agree.

Another possible repair is to redefine the common abstraction so that clients are told which values an operation may reject. That changes the contract with clients and may force changes in them. It is not a behaviour-preserving fix for callers that already depend on every integer being accepted. Decide whether the broad contract or the restrictive type is the abstraction you really mean before you edit.

### Exceptions and history need context

Do not memorise “throwing an exception violates LSP”. An exception is compatible when the supertype's contract allows that outcome for the input and state in question. The defect in our example is that the supertype promised to accept `-2`, and the subtype rejects it.

In the same way, adding a method to a subtype is not automatically safe. A new method that changes state can invalidate promises that callers observe through inherited methods. If a type promises that entries stored earlier stay present, a subtype-specific `eraseAll` operation can contradict that promise about history when the same object is also held through the supertype reference.

In a review, state the promise, show the sequence of calls and inspect the outcome. “This violates LSP” should be the conclusion of that explanation, and not a substitute for it.

## 5.6 Small refactorings and the checks that guard them

### Change the structure and the behaviour in separate steps

Refactoring changes the internal structure and keeps the observable behaviour [5]. Stage A follows that idea: introduce the formatter, move the existing expression, replace the call and run the existing checks. Do not rename domain concepts, change the order of validation and add staff behaviour in the same step.

A practical sequence is:

1. Run the Chapter 4 gate and record the starting result.
2. Add the concrete formatter with the existing confirmation expression.
3. Replace the private formatting call and remove the now-unused private method.
4. Compile and rerun the original regression and acceptance checks.
5. Inspect the diff for unrelated changes and record what behaviour was preserved.
6. Begin Stage B in a separate change, with the staff rule and its new checks stated explicitly.

The companion supplies the starting, extracted and extended coordinator versions. Keep one coordinator version in a given source directory. Compiling several classes with the same name together is a setup error, not evidence about the design.

### Reading the checks alongside the change

The original exact confirmation assertions protect punctuation, identifiers and date formatting. Overlap, adjacency and count checks protect the reservation algorithm. Snapshot checks protect observation of stored state: a check copies `reservations()` before a request, makes the request, and asserts that the list afterwards is equal to the copy, so a rejection that quietly stored a record would fail. These existing checks should remain unchanged through Stage A and the compatibility portion of Stage B.

Stage B adds checks for staff's accepted fifth reservation, rejected sixth, accepted fourteen-day duration and rejected fifteen-day duration. Cross-category scenarios show that a staff booking still blocks an overlapping student request. Another check confirms that the original overload still rejects a student's eight-day request.

The availability-query examples AQ-01–AQ-05, planned in Chapter 4 for US-02 (for example, AQ-01: an empty coordinator reports an item available), are not part of this result: no availability API has been implemented. State the new checks' scope accurately. The existence of a `BorrowingPolicy` does not fulfil every backlog item involving equipment.

> **Reviewer note:** two terms in this subsection were used without explanation. “Snapshot checks” now says what the check does, in the same way as `Chapter05Checks` in the companion file. “AQ-01–AQ-05 from earlier planning” now says what they are and where they come from (Chapter 4), with one example, so a student does not have to search earlier chapters to follow the sentence.

### When a check fails, diagnose before editing

If the old seven-day check fails after you introduce staff rules, look at how the policy is selected before you change the expectation. The old entry point was promised student behaviour. Updating the test to accept fourteen days would hide a compatibility defect.

If an exact confirmation check fails during extraction because the formatter says “Reserved” instead of “Confirmed”, the extraction changed a result that clients can see. Either restore the old text for Stage A, or separate the wording change and get it approved on its own. A test is not sacred, but replacing it needs a reason grounded in the intended contract.

The LSP demonstration deliberately includes an invalid subtype. Its harness observes the expected failure and reports the counterexample. That success means the teaching demonstration behaved as intended; it does not mean the invalid subtype passed the base contract. Keep this example outside the running reservation application.

### Reporting what you found, and what it does not show

A useful change record separates the baseline run, the unchanged checks of Stage A and the additional checks of Stage B. Include the command, the revision or version, the output you observed and the relevant limitations. Do not claim an independent review or a hosted CI run when only local checks ran.

The author ran the supplied Java checks locally. The Chapter 4 hosted workflow can keep invoking the updated gate in a team's repository, but an actual hosted run is still the team's own evidence. A clean local result supports a review; it does not replace one, and it does not show that the code is ready for production.

## 5.7 When is an abstraction too early? Avoiding premature abstraction

### Weigh the cost against the change it supports

Every boundary has a cost. A new interface needs a name, a contract, implementations and a place where one implementation is chosen. An abstraction that hides a real variation can reduce future edits. One that only mirrors a single class adds navigation without changing which decisions are coupled.

For the worked example:

| Decision | Benefit | Cost or remaining limitation |
|---|---|---|
| Extract a concrete formatter | Gives independent presentation changes a home | Another object and file; no configurable presentation yet |
| Use a small policy interface | Names the count/duration contract shared by two rules | Extra types and selection; numeric parameterisation is also possible |
| Keep a selector in the coordinator for now | Makes the intermediate stage easy to inspect | New categories still require a coordinator edit |
| Retain direct construction | Keeps focus on SRP, OCP and contracts | Dependency assembly remains coupled until Chapter 6 |
| Avoid coordinator inheritance | Prevents duplicating or overriding the reservation workflow | Variation must be expressed through explicit collaborators |

A reasonable review might conclude that, for a particular project, one of these costs outweighs its benefit. Principles help us explain a judgement; they do not remove the need to make one.

### Warning signs worth noticing

Useful signals include repeated edits to the same policy conditional, message changes that break reservation logic, and subclasses that disable inherited operations. Look at the change history, or build a counterexample from a client's point of view, before you prescribe a repair. A long method alone does not tell you which boundary is needed.

Do not create `IReservation`, `ILoanPeriod`, an abstract coordinator factory and a generic notification bus just because an automated suggestion calls them “SOLID”. Ask what concrete variation each one supports and which client contract it improves. If there is no answer, that is a reason to postpone the abstraction.

The next chapter moves from having a useful contract to the direction of dependencies and the way objects are put together. That is a new question, and keeping it separate stops students from treating SRP, OCP, LSP, ISP and DIP as interchangeable names for adding interfaces.

## 5.8 Reviewing a “make this SOLID” suggestion with AI

Chapter 15 gathers the AI workflows that recur in this book. This activity is complete on its own, and the ready-made output below is all you need.

| | For this activity |
|---|---|
| Your goal | Judge a “make this SOLID” proposal against concrete requirements, contracts and costs |
| You start with | The Chapter 4 source, the staff-rule table in Section 5.1 and the policy contract in Section 5.4 |
| What is in bounds | Review the proposal; do not apply it wholesale |
| How to check | Compilation (is `ReservationRules` `final`?), the exact-output checks, and the rejection and state checks |
| How to decide | A verdict with a concrete defect or cost for each proposal, then the smallest defensible two-stage change |
| No AI account? | The ready-made output below is enough |

The text below is **fictional AI output written by the author** for an offline exercise. It is not an actual model transcript.

> Create an interface for every class, including immutable reservation and period values. Add a coordinator factory and an abstract base coordinator. Replace all rejection strings with exceptions because exceptions are cleaner. Make `StaffReservationRules` extend `ReservationRules` and override the seven-day limit. Remove all category conditionals so no existing file ever changes. While extracting the formatter, shorten the confirmation to “Reserved”. The green build proves the design follows SOLID.

Review each proposal using a concrete requirement, contract or cost. Identify at least one proposal that would not compile against the current source, one that changes existing behaviour, and one whose benefit has not been demonstrated. Propose the smallest defensible two-stage change.

If you use a live AI service, give it only the synthetic source and the stated rules. Ask it to separate behaviour-preserving edits from feature changes, and to point out the dependencies that remain. Record which claims you accepted, rejected or left unresolved, and how you checked them. The ready-made output gives you the same activity without an account.

## 5.9 Design habits that look principled

| Mistake | Counterexample or consequence | Better reasoning |
|---|---|---|
| SRP means one method per class | A one-method service can still mix policy and presentation | Identify independent change pressures |
| OCP forbids editing existing code | A new category still needs an explicit selection decision | State the protected axis and the remaining edit boundary |
| Same signature means safe subtype | `PositiveOnlyHistory.add(-2)` rejects valid base input | Evaluate the behavioural contract |
| Any different policy result violates LSP | Student and staff intentionally have different limits | Compare with the shared contract, not a stronger concrete policy |
| Better wording is part of a refactoring | “Reserved” breaks the preserved confirmation result | Separate the presentation feature from extraction |
| A passed LSP demo validates the subtype | The demo “passes” when it *catches* the invalid subtype failing; a green result means the violation was found, not that the subtype is safe | State what the demonstration actually observed |
| A category parameter verifies authority | A caller can supply `STAFF` without proving identity | Label the trusted-caller boundary |
| More interfaces mean better design | Unused variations add navigation and decisions | Relate every boundary to a concrete need |
| Switch on every analyser rule | Dozens of low-value findings hide the one that matters | Choose a small rule set for a stated purpose and record why |
| Read a finding that did not change as a failed refactoring | A tool measures one thing, such as branching; a refactoring may change another | Say what the tool measures and what the change targeted |

> **Reviewer note:** the sixth row was hard to parse on first reading (“may have successfully detected a violation”). It now says plainly why a passing demonstration is not evidence that the subtype is safe, which matches the explanation in Section 5.6.

## 5.10 Try it yourself: a protected design change

You start from Chapter 4's source and checks, this chapter's staff-rule table and the supplied companion listings. Use Java 17, and keep the LSP micro-example separate from the application. Steps 1 to 7 run on the book's project; step 8 runs on your team's project.

If your instructor demonstrates the task, they will trace the existing reservation operation and point out three independent change pressures, and then run one valid base-type client against both `IntHistory` and the invalid subtype and explain the difference. For guided practice, do Stage A together: look at the formatter's input, output and lack of authority over reservations, run the unchanged checks and read the diff.

Then work through these steps:

1. Produce a responsibility table for the coordinator, rules, period and proposed formatter. Identify a concern you will deliberately leave unchanged and explain why. Run `javac -Xlint:all`, the manual smell review and PMD with the lab rule set from Section 5.1 on the starting code. Place each PMD finding in one of three groups (useful, low-value here, or a concern your own reading found that the tool missed), and compare all three kinds of evidence with your table.
2. Record a passing baseline, extract the formatter and rerun the original checks without altering their expected behaviour.
3. Add the explicit staff variation while preserving the existing student overload. Document the policy contract and the source of the category argument.
4. Add or use the supplied boundary and cross-category checks. Explain what each group establishes.
5. Run the separate LSP example. Identify the violated promise and compare the composition-based repair with changing the base contract.
6. Review the complete diff with another person where available. Retain actual findings and corrections; label solo review honestly.
7. Write a short rationale connecting each new class or interface to a change pressure and naming the remaining dependency-selection limitation. Say what PMD reported after Stage A and after Stage B, and why.
8. On your team's project, produce the same kind of responsibility table for one class in your team's starter codebase, run the same compiler, manual and PMD checks on it (PMD works on any Java codebase), and name one change pressure you can point to in its backlog or history.

What you should end up with is a smell and responsibility diagnosis with the tool findings compared against it, plus the step 8 table for your team's project; the before, refactored and extended versions or commits; the check results; a contract table; an explanation of the subtype counterexample; and a concise design rationale.

You are done when Stage A preserves the existing behaviour, Stage B implements the staff boundaries and keeps the student overload compatible, rejections leave the records unchanged, and you can explain why the policy interface is useful and why the selector still changes for another category. Your rationale must also tell a rule invented for this book from an approved institutional rule.

If you want more, work in a scratch copy of the Stage B code. Extract two private methods from `reserve` (one that counts a borrower's reservations and one that tests whether an item is unavailable), run the gate and rerun PMD, and explain what changed and what did not. Then implement the two numeric policies using a validated limits object in a separate experiment, and compare files changed, clarity and likely future variation. Do not merge both alternative designs into the running application just to demonstrate them.

## 5.11 Questions to think with

### Concept questions

1. Why is counting methods an unreliable way to apply SRP? Give one example from the running project.
2. Against which variation is the policy design relatively protected, and which selection code remains open to change?
3. How can two implementations return different booleans and still satisfy the same policy interface contract?
4. Why is extracting the formatter a refactoring while introducing staff limits is a feature change?

### Applied diagnosis

5. A policy implements the right Java signature but throws for a negative active count and increments an internal request counter on every call. Compare it with this chapter's policy contract. What evidence would expose each problem?
6. A developer subclasses a history that promises to append every integer. The subclass silently ignores negative numbers rather than throwing. Explain why avoiding an exception does not make the subtype safe, and propose an honest repair.

Model answers to questions 1–6 are in the companion file, Section 9. Write your own answer first.

> **Reviewer note:** the chapter gave no hint that answers exist. Pointing to them, after an attempt, supports self-study without giving the answer away.

## 5.12 A different setting: the transfer challenge

A coursework feedback tool accepts a score and produces feedback text. A new requirement adds a second grading policy and a different feedback layout. Its current class validates input, selects a grade and formats the message.

Write the change pressures, one proposed responsibility boundary and a contract for the grading decision. Give a small input/output table for two explicitly invented policies. State what remains stable and where a policy is selected. Then construct a subtype counterexample that breaks a stated client promise and explain how you would repair the relationship.

Keep the grading rules illustrative; do not present them as university assessment policy. Explain which edits preserve existing behaviour, which introduce a new feature, and which checks distinguish them.

## What to take away, and what comes next

Responsibility boundaries are most useful when they answer distinct pressures to change. An extension point should protect a variation you can name. A subtype must keep the promises that clients of the broader type rely on. Small steps, each checked separately, make these design claims much easier to judge.

The running project now has a concrete confirmation formatter and student and staff count-and-duration policies, with the original student entry point preserved. The subtype example stays separate, and the availability enquiry is still planned. Chapter 6 turns to client-specific interfaces, the direction of dependencies and assembling objects by hand.

## Sources and further reading

Sources checked 12 and 13 October 2026; PMD sources 8 and 9 on 13 October 2026. The reservation policies, code, counterexamples and teaching decisions are author-created applications of the ideas below.

1. Martin, R. C. (2014), [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html). A reason-to-change perspective on responsibility.
2. Martin, R. C. (2014), [The Open Closed Principle](https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html). Discussion of extension and stable boundaries. This chapter deliberately evaluates a modest intermediate design rather than claiming universal closure.
3. Oracle, [Java Language Specification, Java SE 17, Chapter 9: Interfaces](https://docs.oracle.com/javase/specs/jls/se17/html/jls-9.html). Interface declarations and implementation rules.
4. Liskov, B. H. and Wing, J. M. (1994), [A Behavioral Notion of Subtyping](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf), *ACM Transactions on Programming Languages and Systems*, 16(6), 1811–1841. DOI: 10.1145/197320.197383. Primary treatment of behavioural subtyping; the executable history example here is original teaching material. The linked PDF is a scanned copy, and the bibliographic details were confirmed through Crossref.
5. Fowler, M. (2004), [Definition of Refactoring](https://martinfowler.com/bliki/DefinitionOfRefactoring.html). The distinction between internal restructuring and observable behaviour change.
6. Martin, R. C. (2002), *Agile Software Development: Principles, Patterns, and Practices*, Prentice Hall. The module's required text; the Week 4 reading is its SRP, OCP and LSP chapters. Publication details as listed in the module descriptor.
7. Fowler, M. (2018), *Refactoring: Improving the Design of Existing Code*, 2nd ed., Addison-Wesley. A recommended text; the Week 4 reading is its “Bad Smells in Code” chapter. Publication details as listed in the module descriptor.
8. PMD, [Installation and basic CLI usage](https://docs.pmd-code.org/latest/pmd_userdocs_installation.html). Java 8 or above to run PMD; the `check` command with `-d`, `-R`, `-f` and `--aux-classpath`. The release used here, 7.28.0 (25 September 2026), is on the project's GitHub release page.
9. PMD, [Java design rules](https://docs.pmd-code.org/latest/pmd_rules_java_design.html). Descriptions and default thresholds of the eight rules used in the lab.

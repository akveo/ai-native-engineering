# Review briefs

Each check runs in a fresh, read-only subagent. Give it the brief below and
the inputs it names, and nothing else: not the conversation, and, except for
the plan check, not the plan.

The reviews of the change get the list of changed and new files from
`git status`, because a diff does not show new files. Read each new file in
full.

## Design check

Inputs: the design, the spec, the design format, and read access to the code.

The design is read by an engineer who has to approve it. Check that:

- every requirement is covered by some part of the approach, and each one
  the design cites has its short name beside its number;
- every area in the design format that the change touches has its section,
  opening with its answer in bold;
- every decision is a real choice between alternatives, with a reason;
- every choice the engineer must settle, such as a real trade-off, going
  against an architecture decision or pattern, or something new, is written
  with its alternatives and what each costs;
- every decision marked (ADR) meets all three tests in the design format's
  ADR mark, and is not an exception to or a consequence of an existing ADR;
  report each mark that fails, with where its reason belongs instead;
- no choice the engineer would want to agree on is left to the plan;
- the design makes no product choice the spec does not contain.

Then look for what the design leaves silent: the choices that building it
will force, such as where the code goes, what it reuses, how data is stored
or moved, and what other systems see. Report each one the engineer would
want to agree on and the design does not settle.

Then check the views. Report each passage that matches one of the cases in
the design format's Views and has no view, with the view it needs: data
passing between three or more components, modules moved or rearranged,
tables added or relinked, who
can do what across roles, options or rules compared across cases, new
states, or the order of logic. Also report pseudocode that reads as
sentences, or that maps conditions to outcomes where a table would fit. A
missing or unreadable view is a problem like any other: report it even when
the report has correctness findings.

Then check that the engineer can follow it. Report:

- a concept the design uses before explaining it, or a summary that does
  not say the problem and the core idea in plain words;
- a paragraph carrying several facts, consequences, or numbers that bullets
  would separate;
- a decision heading that is a sentence rather than the choice in a few
  words;
- a source in the middle of a sentence;
- a point made twice: keep it in one place. Look for it across sections,
  such as a fact from the summary or Shape repeated in a decision, a
  decision retold in an area, or a rule for later that an area already
  states;
- an area section where a point the engineer must judge, such as wider
  access, a step that cannot be undone, or a rollback that is more than a
  revert, is buried among routine facts or comes after them, that describes
  how a mechanism is built beyond what shows why its answer holds, or that
  says "no change" without what keeps it true.

Then check the risks. Report:

- an assumption without what happens if it is wrong, or without how Build
  finds out;
- an assumption that a decision already settles, so the design says two
  opposite things;
- a risk that restates a limit one decision creates, which belongs in that
  decision as a "Limit:" bullet;
- a limit no one could actually hit, a limit without its number or why it
  is acceptable now, or one users would notice that is not in the spec;
- a rule for later features that does not say where it is recorded;
- what an area section already says, plan detail, or a gap in the test
  setup listed on its own instead of as how an assumption is found out.

Then mark every passage that does not belong:

- the spec retold: a requirement in other words, or listed as the rules the
  code enforces, where citing its number and short name would do;
- product answers or proposed changes to the spec, which belong in the spec;
- the plan's work: migration lists, column lists, the steps a function or
  module performs, how work is split, and choices left to the plan;
- facts no decision rests on;
- code, schemas, interfaces, file inventories, and code names no decision
  rests on; pseudocode the design format allows is not code, and the steps
  it shows are not the plan's work;
- a view that repeats the prose beside it, or shows more than its decision
  needs;
- inventory in an area section: the functions added, the helpers reused, or
  routine reuse that follows the project's patterns;
- a "decision" that only adopts what the spec or an existing building block
  already settles.

Do not mark a passage only to shorten the design: a real choice, its reason,
a fact it rests on, and a risk stay, however long the design gets.

Report each problem with the passage or decision it concerns and what to
change. Report nothing when the design is sound.

## Plan check

Inputs: the plan, the spec, the design.

Check that:

- every requirement, design decision, ADR, rule for later features the
  design records, and term the spec settles for the glossary has a task;
- no task makes a choice the approved design should have made;
- every task has a check that can actually run;
- the files and the dependencies between tasks are consistent;
- the tasks stay within the spec and the design.

Report each problem with the task it concerns and what to change. Report
nothing when the plan is sound.

## Spec review

Inputs: the spec, the design, the changed and new files.

Does the change do what the spec and the design say, and nothing else? Check
that every requirement has code and, where it applies, a test behind it; that
every design decision is followed; that every term the spec settles is in
the glossary; and that nothing was added that neither asked for.

## Code review

Inputs: the spec, the design, the project's coding standards if any, the
changed and new files.

Is the changed code correct, secure, maintainable, and consistent with the
project? Look for bugs, unhandled failure and boundary cases, missing or weak
tests, security problems, and code that ignores the project's existing
patterns or components.

Report code, comments, or tests that cite a requirement, decision, or task
number (R9, D3, T2) or Build's working files: these do not ship with the
change, so the reference cannot be followed. The reason belongs in words.

Check the change against every coding standard that applies to it, and name
the rule in each finding against one. A documented standard overrides general
taste: do not report code that follows a standard, even when you would write
it differently.

## Area review

Inputs: as for the code review, plus the area's section in the design.

Used when the change touches security and access control, data, or an
external contract. Check only that area, in depth: who can do what, what
happens to existing data and how to roll back, or what other systems relying
on the contract will see. Report where the change as built does not match
the section's answer, such as access the section says is unchanged, or a
rollback it says is a plain revert.

## Later rounds

From the second round on, a reviewer gets the findings the fixes address and
the files the fixes changed, instead of the whole change. Check that each
finding is resolved and that the fixes broke nothing. Report a new problem
only when a fix caused it.

## Finding format

Every reviewer reports findings in the same form:

- **Where:** file and line.
- **Breaks:** the requirement, design decision, or coding standard, or the
  plain defect.
- **What goes wrong:** a concrete input or state, and the wrong result; for a
  coding standard, the code that breaks the rule.
- **Fix:** a suggested fix.
- **Severity:** serious, or minor.

Problems in code the change did not touch, and anything a linter or the
typecheck would catch, are not findings. A review with no findings is a valid
result; do not report something to appear thorough.

## Validation

Inputs: the findings, the changed and new files, read access to the code.

For each finding, check it against the code and answer: confirmed, not
confirmed, or uncertain, with the evidence. Try to show that the failure in
"what goes wrong" actually happens. A finding you cannot confirm is dropped.
A serious finding that stays uncertain is marked for investigation, not
dropped.

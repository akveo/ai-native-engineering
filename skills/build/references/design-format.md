# Design format

The design lives in `design.md` in Build's working folder. It exists so that
an engineer can review the approach and approve it before Build runs on its
own. That engineer is its only reader: every line must help them decide
whether to approve. What only the later agents need, such as facts, file
lists, and commands, goes into the plan.

Every design starts with the summary. The other sections are used only when
the work needs them, in this order:

````md
## Design

**Summary.** The problem and the core idea in plain words, then the approach
in a few sentences.

### Shape

One view of the whole change, or of before and after.

### Decisions

**D1. Short name** (ADR)

The choice and its reason, with the fact it rests on and its source.

```mermaid
sequenceDiagram
    Client->>Service: what passes between them
    Service-->>Client: what comes back
```

- Alternative: another option, and what it would cost.
- Limit: what the choice does not cover, with its number.

### Security and access control

**No change.** One sentence on what keeps it true.

### Data

**The answer in a few words.** Only what the engineer must judge, such as a
rollback that needs a data step:

1. The first step.
2. The next step.

### External contracts

**Only additions.** Any behavior that changes behind the same signature, and
who calls it today.

### Building blocks

**One new dependency.** What it is, and why the existing ones do not fit.

### Risks

| Assumption | If wrong | Found by |
| --- | --- | --- |
| What a decision relies on but could not confirm | What breaks, or which decision changes | The test or task that proves it, or "not checked" and why |

- Limit: a limit no single decision owns, its number, and why it is
  acceptable now.
- For later: a rule a later feature must follow, and where it is recorded.
````

A narrow change may need only the summary, such as "Follows the pattern in
`OrderService.cancel`." The diagram in D1 stands for any view in
[Views](#views), drawn when one of its cases applies. Each area section
appears only when the change touches that area, as [Areas](#areas)
describes.

## Sections

- **Summary:** start with the problem the approach solves and its core idea,
  as you would explain it to a colleague. Explain each concept the design
  introduces, such as a new table, copy, or job, the first time it appears,
  with why it exists. The engineer's first question about the approach
  should already be answered here.
- **Shape:** right after the summary, the view of the whole change it
  describes, such as how a request passes through the components or how the
  data model changes. Use it only when the change has a structure that a
  view makes clearer than words, and no single decision owns it.
- **Decisions:** only the choices the engineer would want to agree on, the
  most important first. A decision is a choice between alternatives: behavior
  the spec already fixes and a pattern that simply applies are not
  decisions. A choice the engineer must settle is written as a
  recommendation: the choice and why, then each alternative and what it
  would cost, so the engineer can take it or pick another. A choice the
  evidence settled is shorter: the choice and its reason, with an
  alternative only when one was seriously considered. Do not label which is
  which: the order and the alternatives show it. Number decisions (D1, D2)
  so that the plan and the reviews can refer to them.
- **ADR mark:** most decisions need no ADR. Mark one (ADR) only when all
  three hold: it is hard to reverse, it would surprise a future reader
  without context, and it came from a real trade-off between genuine
  alternatives. Say in the decision, in one line, why it is hard to
  reverse; when that takes stretching, it is not. These need no ADR:
  - a choice that one migration or a local change can undo;
  - a temporary choice, such as a stand-in until a later feature;
  - a layout or convention the code itself shows;
  - an exception to an existing ADR, or a consequence of one: it becomes a
    line in that ADR, and the decision says which ADR and what the line
    says.

  The reason for a decision without an ADR goes in a comment by the code,
  or in the docs that describe that part of the system. Build writes each
  marked decision as an ADR, and each line for an existing ADR, in this
  change, following the project's ADR rules, so approving the design
  approves them.
- **Areas:** after the decisions, a section for each area in
  [Areas](#areas) that the change touches, however small the change,
  because risk here does not follow size. An area the change does not touch
  has no section.
- **Risks:** last, holding only what no decision or area already says, as
  [Risks](#risks) describes.

## Views

A view shows some things faster than words. Draw one beside the decision or
area it supports, or in Shape when it shows the whole change, whenever the
design:

- describes a request, token, or data passing between three or more
  components: a Mermaid sequence or flow diagram;
- moves, splits, or rearranges modules or components: a diff of the tree,
  or a tree when the structure is new;
- adds tables or collections, or changes what they hold or how they link: a
  Mermaid diagram of the data model, with only the fields the decisions
  depend on;
- says who can do what across roles, compares options or old and new rules
  across cases, or decides which outcome follows from which conditions: a
  table;
- adds states or changes how something moves between them: a state
  diagram;
- sets an order of steps, such as a loop, an early stop, or steps that
  must happen together, where words would let two engineers build it
  differently: pseudocode.

Keep only the components and boundaries the decision depends on. A view
replaces the words it shows: cut the prose it repeats, and keep only the
reason and what the view cannot show.

Pseudocode reads like code, not like sentences: `if`, `else`, `for each`,
`stop`, and `return`; one step or condition per line; and nesting that shows
what belongs to what. Reasons and exceptions go in the prose beside it,
never inside the block.

## Areas

In these areas a mistake can be expensive, hard to undo, or hard to spot in
a diff, even in a small change. Each area the change touches gets a section
under the area's name.

A section answers what the engineer could regret and whether it can be
undone, not what the change contains:

- Open with that answer in bold, in a few words, such as "No change." or
  "Only additions; rollback needs a data step."
- Then write only what the engineer must judge, such as wider access, a step
  that cannot be undone, a rollback that is more than a revert, a breaking
  change, or a new dependency. What the engineer must accept or decide comes
  first, then what keeps the rest safe.
- Describe a mechanism only as far as it shows why the answer holds. How it
  is built belongs in the plan.
- Leave out the inventory: the functions added, the helpers reused, or that
  nothing calls something yet. The plan holds what the agents need.
- When a decision already says it, point to the decision and add only what
  it leaves out.
- "No change" is a claim: say in one sentence what keeps it true.

### Security and access control

Who can see or do what: roles, permissions, access rules, sign-in, and
anything shown to a user or taken from one that could be misused. A missing
check fails no test: everything still works, for the wrong people too. The
section says:

- what someone can do after the change that they could not before, and the
  reverse;
- any new way in, such as a new function, role, or caller like an agent or
  a job.

When access changes across roles, show it in a table of roles and actions,
before and after.

### Data

What is stored and how: the schema, migrations, changes to existing rows,
and deleting or transforming data. Code can be reverted, but data cannot,
and old code may not run on new data. The section says:

- what happens to the rows that already exist;
- what is deleted or changed for good;
- whether rolling back is a plain revert or needs a data step first, with
  the steps in order.

### External contracts

What other code or systems rely on and cannot change at the same time:
public functions, their arguments and results, error codes, events, and
integrations. The change's own tests pass, and callers outside it break
after the deploy. The section says:

- whether the change only adds, or also changes or removes;
- who calls the changed parts today;
- any behavior that changes behind the same signature.

### Building blocks

What the change is built from. A new dependency has to be kept up to date
and trusted, a second pattern beside an existing one splits the codebase,
and a component the project already has, written again, drifts from the
original. The section says:

- each new dependency, pattern, or component, and why the existing ones do
  not fit;
- reuse that limits the design or carries risk, such as a beta version or a
  library default the design relies on.

Routine reuse that follows the project's patterns is left out.

The project's agent instructions may add areas to this list.

## Risks

Risks holds what could prove the design wrong, and what it leaves to later
features, when no decision or area already says it. It has three groups,
each only when it has something:

- **Assumptions:** what a decision relies on but could not confirm, in a
  table with three columns:
  - the assumption;
  - what happens if it is wrong, such as which decision changes, or that
    Build stops and asks;
  - how Build finds out, such as a test or the first task, or "not checked"
    and why.

  Assumptions that would send the design back to the engineer come first,
  because they are where the design is most likely to be wrong.
- **Limits:** a limit someone could actually hit that comes from several
  decisions together or from the project's scale, with its number and why it is acceptable now, such as
  "about 80 people; the cap is 1,000". A limit that one decision creates is
  a "Limit:" bullet in that decision instead. A limit that users would
  notice is a product question: ask it, so the answer goes into the spec.
- **For later:** a rule a later feature must follow, such as filtering out
  what this change hides, with where Build records it, such as the
  architecture docs or an ADR. Later work does not read the design.

Leave out what an area section says, plan detail such as styling or test
data, and gaps in the test setup. A gap in the test setup belongs in the
"Found by" of the assumption it leaves unproven.

When a decision settles an assumption, remove the assumption, even when the
decision is added after building starts. The design never says two opposite
things.

## Write it for the engineer

- Mark guesses as guesses.
- Cite a fact only where a decision rests on it, next to that decision. No
  file lists or `file:line` inventories.
- No code, pasted schemas, or interfaces. Describe them in words.
  Pseudocode is not code: a few lines in domain terms, without real names,
  signatures, or types, and only for logic the design decides, not logic
  the spec already fixes.
- Do not restate the spec, not even in your own words. Say how the approach
  meets a requirement and cite it by number and its short name from the
  spec, so the engineer knows which one without opening the spec: "the
  account triggers keep R3 (Account history)", not what R3 says.
- No product answers and no changes to the spec. They are added to the spec
  when the human answers, so the design only cites them.
- Nothing about choices left to the plan, such as naming, internal
  structure, or the order of tasks.
- Name the choice in a decision's heading in a few words, not a sentence.
- Short sentences, one fact each. Put consequences, limits, and numbers in
  bullets, not inside a long paragraph.
- Put a source after the fact it supports, at the end of the sentence or the
  decision, not in the middle of a sentence.
- No empty sections.

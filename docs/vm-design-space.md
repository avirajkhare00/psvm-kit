# VM Design Space

This repo treats VM design as the main systems problem.

The useful question is:

`what is the smallest sound VM family for the task?`

Not:

`what is the most general VM we can emulate?`

## VM families

| VM family | State shape | Best for | Strengths | Tradeoffs |
| --- | --- | --- | --- | --- |
| Stack VM | stack + small memory | arithmetic DSLs, tiny generic executors | compact generic ISA, implicit operands, easy traces | noisy push/pop traffic for named state |
| Register VM | registers + control flow | compiler targets, explicit low-level programs | fewer instructions than stack VMs, clear data flow | larger operand/action surface |
| Object / state-transition VM | named records, phases, resources | workflows, ledgers, business logic | mirrors app semantics, easy legality checks | domain-specific |
| Graph / dataflow VM | nodes, edges, frontier, ready set | routing, matching, dependency graphs | natural for graph state and propagation | canonical ordering is harder |
| Constraint / rule VM | assignments, candidate sets, undo stack | Sudoku, SAT, CSPs | compact search semantics, direct backtracking traces | highly task-shaped |
| Broad bytecode VM | stack/register/object plus many ops | general execution substrates | reusable and compiler-friendly | bigger ISA, longer traces |

## Selection rules

### Choose a stack VM when

- you need a small generic executor,
- the domain is program-like,
- and operand movement should stay implicit.

### Choose a register VM when

- explicit named data flow matters,
- you are aligning with a compiler or IR,
- or shorter low-level traces matter more than token simplicity.

### Choose an object/state-transition VM when

- the task is a web app or workflow,
- legal steps are phase-based,
- and readability matters as much as execution.

### Choose a graph/dataflow VM when

- the state is fundamentally node-edge based,
- propagation happens through dependencies,
- or frontier updates are the real computation.

### Choose a constraint/rule VM when

- branching and undo are first-class,
- candidates and contradictions dominate,
- and generic arithmetic is mostly irrelevant.

### Choose a broad bytecode VM when

- you need compilation from many sources,
- long-term reuse matters more than minimality,
- and you are willing to pay the larger trace cost.

## Working principle

The best VM is the one that:

- exposes the smallest sound instruction set,
- keeps future-state changes explicit,
- makes legality cheap to verify,
- and yields the shortest exact trace that still solves the task.

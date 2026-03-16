# Architecture

`psvm-kit` is intended to separate the reusable substrate from the demos.

## Core layers

1. **ISA definition**
   ops, operands, legal-state requirements

2. **Interpreter**
   deterministic step function:

   `step(state, op, args) -> next_state, event`

3. **Verifier**
   checks legal ops, arguments, and resulting state transitions

4. **Trace codec**
   canonical serialization for training and replay

5. **Builder**
   turns task input into a PSVM program or initial state

6. **Runtime**
   browser or worker loop that streams execution events

7. **Model adapter**
   local model interface for:
   - next-op prediction
   - next-argument prediction
   - full trace-token prediction

## Recommended execution loop

For student-driven execution:

1. build normalized context from current PSVM state
2. ask the local model for the next op
3. verify legality
4. execute through the deterministic interpreter
5. append the event to the trace
6. repeat until `HALT`

## First concrete targets

- tiny stack VM
- invoice-style state-transition VM
- Sudoku-style constraint VM

## Non-goals for v0

- full WASM
- arbitrary C compilation
- broad smart-contract execution
- one-shot final-answer models

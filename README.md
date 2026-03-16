# psvm-kit

Problem-shaped virtual machines for transformer execution.

`psvm-kit` is a new repo for building the execution substrate first:

- task-shaped instruction sets
- deterministic interpreters
- canonical trace generators
- verifiers
- browser and worker runtimes
- transformer adapters on top of those runtimes

The goal is not to jump straight to:

`input -> final answer`

The goal is to build:

`task -> PSVM -> canonical trace -> local model/runtime`

## Scope

This repo is meant to hold the reusable core that sits underneath examples like:

- Sudoku
- invoice calculators
- stack-machine DSLs
- routing and graph demos
- small workflow and policy engines

## Initial design goals

- keep the ISA small and explicit
- make legal transitions easy to verify
- make traces canonical
- support browser-local execution
- support local transformer supervision and inference

## Planned modules

- `builders/`
  compilers and normalizers from task input into PSVM programs
- `core/`
  op definitions, interpreters, verifiers, and trace codecs
- `models/`
  model-facing adapters and example local inference surfaces
- `examples/`
  small end-to-end demos
- `docs/`
  VM taxonomy, architecture notes, and research framing

## First target families

- stack VMs for tiny generic executors
- object/state-transition VMs for web-app tasks
- constraint/search VMs for Sudoku and CSP-style demos
- graph/dataflow VMs for routing and matching

## Status

Initial scaffold only.

The first useful milestone is:

1. define a reusable PSVM interface
2. implement a tiny stack VM
3. implement one object/state-transition VM
4. implement one constraint VM
5. add canonical trace export and verifier hooks

## Docs

- `docs/vm-design-space.md`
- `docs/architecture.md`

## License

Apache-2.0

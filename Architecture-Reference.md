# Architecture Reference

*[Architecture and CLI (EN)](Architecture-and-CLI-(EN)) · [Architecture et CLI (FR)](Architecture-et-CLI-(FR))*

> This page previously mirrored an `ARCHITECTURE.md` that no longer exists in the repository, and
> described the era when the project stopped at IR compilation. It is now written from the source
> tree itself.

## Layers

```text
main.cpp                       CLI: options, --help/--version, rendering, exit code
  └─ InMemoryIRCompiler        validate request → compile commands → backend → load IR
       └─ TU facts             per-unit facts read out of the llvm::Module
            └─ Propagation     thread context, thread lifecycle, lock state across direct calls
                 └─ Checkers   one per rule, over the shared facts
                      └─ Reporting   human, JSON, SARIF
```

The key property: a rule does not walk LLVM IR itself. It reads facts that the fact layer built,
so adding a rule does not duplicate traversal — and, since v0.3.0, the fact layer builds only
what the selected rules ask for.

## Compilation layer

| File | Role |
|---|---|
| `coretrace_concurrency_analyzer.cpp` | `InMemoryIRCompiler`: orchestration and error mapping |
| `internal/compile_command_builder.*` | Normalize and build the compile argument vector |
| `internal/compilation_backend.*` | `ICompilationBackend` / `CompilerLibBackend`, the `compilerlib` boundary |
| `internal/ir_loader.*` | `IIRLoader` / `LLVMIRLoader`, parse `ll`/`bc` into an `llvm::Module` |
| `internal/temporary_bitcode_file.*` | Controlled temporary-file lifecycle for BC mode |
| `internal/compilation_database.*` | Read `compile_commands.json` for project analysis |
| `internal/ir_cache.*` | Reuse compiled IR between runs (`--no-cache` disables it) |
| `coretrace_concurrency_error.*` | `CompileErrc`, `CompileError`, `formatCompileError` |

The backend and the loader sit behind interfaces so both stay replaceable and injectable in
architecture-level tests.

## Fact layer

`internal/analysis/facts.hpp` defines the per-unit facts; `tu_facts_builder.*` builds them, and
`fact_selection.hpp` / `fact_queries.hpp` decide which facts a given rule selection actually
needs.

Collectors, one concern each:

| Collector | Gathers |
|---|---|
| `shared_access_collector` | Accesses to shared globals |
| `shared_object_binding_collector` | Bindings between values and shared objects |
| `thread_lifecycle_collector` | Thread creation, join, detach |
| `thread_spawn_detector` | Thread entry points |
| `thread_argument_escape_collector` | What a thread argument points at |
| `lock_order_collector` | Lock acquisition orders |
| `lock_scope_tracker` | Lock scopes within a function |
| `lock_wrapper_summaries` | Lock effects of helper functions |
| `condition_wait_collector` | Condition-variable waits and their predicates |
| `process_lifecycle_collector` | `fork`, `exec`, `wait` |
| `signal_handler_collector` | Handlers installed through `signal`/`sigaction` |
| `atomic_operations` | C11 atomics and `std::atomic`, libc++ and libstdc++ |
| `publication_analysis` | Release/acquire publication patterns |

Support: `concurrency_symbol_classifier` (what a called symbol means for concurrency),
`ir_utils`, `llvm_function_analysis_provider` (shares LLVM analyses, notably dominator trees,
across rules).

## Propagation layer

| File | Propagates |
|---|---|
| `thread_context_propagator` | Which functions run in a thread |
| `thread_completion_analysis` | When a thread is known to have ended |
| `contained_entry_analysis` | Entries whose threads are all created and joined in one place |
| `lock_state_propagator` | Locks effectively held at a call site |
| `lock_effect_application` | Applying a helper's lock effects at its call sites |
| `interprocedural_bindings` | Value bindings across direct calls |
| `synchronization_effects` | The ordering a synchronization construct establishes |

Propagation follows **direct** calls.

## Checkers

One per rule, each reading facts rather than IR:

`data_race_checker`, `missing_join_detector`, `lock_order_analyzer`, `condition_wait_checker`,
`process_lifecycle_checker` (`fork-after-thread` and `unreaped-child`),
`publication_ordering_checker`, `task_concurrency_analyzer`.

## Cross-TU layer

| File | Role |
|---|---|
| `cross_tu/program_symbol_index` | Which unit defines what, across the whole program |
| `cross_tu/inter_tu_coordinator` | Drives the per-unit passes and carries cross-unit facts |

Only a known set of facts crosses the unit boundary: an `extern` defined elsewhere, a helper's
lock effects, the entries other units spawn, whether the program starts threads, a handle joined
elsewhere. Six rules read none of them, so their project conclusions equal their single-unit
ones.

`docs/cross-tu-mode.md` and `docs/cross-tu-phase-0.md` in the repository are the reference.

## Diagnostics and reporting

| File | Role |
|---|---|
| `diagnostics/diagnostic_catalog.*` | Rule identifier, description, **default severity**, CWE taxonomy |
| `diagnostics/diagnostic_builder.hpp` | Build a structured diagnostic |
| `diagnostics/compiler_diagnostic_parser.*` | Turn compiler output into diagnostics |
| `analysis/report_builder.*` | Assemble the `DiagnosticReport`, including the `functions` array |
| `reporting/report_renderer.*` | Render human, JSON and SARIF |

The catalog is what `--fail-on` reads: `missing-join`, `unreaped-child` and `weak-publication`
default to *warning*, the other eight rules to *error*.

## Public headers

| Header | Exposes |
|---|---|
| `coretrace_concurrency_analyzer.hpp` | `CompileRequest`, `CompileResult`, `InMemoryIRCompiler` |
| `coretrace_concurrency_analysis.hpp` | `AnalysisOptions`, `SingleTUConcurrencyAnalyzer`, `DiagnosticReport` |
| `coretrace_concurrency_error.hpp` | `CompileErrc`, `CompileError`, `formatCompileError` |

Everything under `src/internal/` is implementation detail and carries no compatibility promise.

## Performance shape

The work is dominated by compiling units to IR and by the per-unit analysis; both scale with the
project. Measures and the profile live in `docs/performance.md`. Three levers exist:

- `--max-live-units=N` bounds how many units are held in memory at once (default: one per
  hardware thread);
- `--no-cache` disables IR reuse;
- a narrow `--rules` selection skips the facts nobody reads.

## Where the documentation lives

| Question | Document |
|---|---|
| What changed per version | `CHANGELOG.md` |
| What each rule does and does not cover | `README.md`, rules table |
| What crosses the unit boundary | `docs/cross-tu-mode.md` |
| Thread phase containment | `docs/contained-thread-phases.md` |
| CI integration | `docs/github-action.md` |
| Cost and profile | `docs/performance.md` |

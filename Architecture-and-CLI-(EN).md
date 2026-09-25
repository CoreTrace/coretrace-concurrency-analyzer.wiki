# Architecture and CLI (English)

*[Version française](Architecture-et-CLI-(FR)) · [Full Architecture Reference](Architecture-Reference)*

## Scope (Current State)

`coretrace-concurrency-analyzer` is a concurrency analyzer for C and C++, working on LLVM IR
compiled in memory. It no longer stops at IR compilation: it runs eleven rules over a single
translation unit, or over a whole project read from a `compile_commands.json`, and reports in
human, JSON or SARIF form.

Current release: **v0.7.0**. While the version is below 1.0.0, the report format and the public
C++ API may still change between minor releases.

## Rules

Every rule runs by default; `--rules=` narrows the selection using the names below.

| Rule | `--rules=` | Severity | Reports |
|---|---|---|---|
| `DataRaceGlobal` | `data-race` | error | shared globals accessed concurrently with no common lock |
| `MissingJoin` | `missing-join` | warning | joinable thread handles left neither joined nor detached |
| `DeadlockLockOrder` | `deadlock-lock-order` | error | lock-order inversions and self-deadlock |
| `ConditionWaitWithoutPredicate` | `condition-wait` | error | a condition-variable wait that rechecks nothing when it wakes |
| `ForkAfterThreadCreation` | `fork-after-thread` | error | a `fork` in a threaded program with no `exec` in the child |
| `UnreapedChildProcess` | `unreaped-child` | warning | a `fork` whose children are never collected |
| `ThreadArgumentEscapesFrame` | `thread-arg-escape` | error | a thread given a pointer into the frame that created it |
| `UnsafeSignalHandler` | `unsafe-signal-handler` | error | a signal handler reaching a call it may not make |
| `WeakPublicationOrdering` | `weak-publication` | warning | data published through an atomic flag with no release/acquire ordering |
| `ThreadArgumentFreedEarly` | `thread-arg-freed` | error | memory handed to a thread and freed before the thread is joined |
| `ThreadLocalOutlivesThread` | `thread-local-escape` | error | a thread-local reached through a pointer after its thread has ended |

Severities come from the diagnostic catalog (`src/internal/diagnostics/diagnostic_catalog.cpp`),
which is what `--fail-on` reads: three rules report as warnings, the other eight as errors, so
`--fail-on=error` gates on the eight and `--fail-on=warning` on all eleven.

Each rule states what it establishes **and what it deliberately does not**; the README's rule
table carries that reasoning in full, and it is the page to read before filing a false positive.

## What the analyzer does not see

These are boundaries of the current implementation, not oversights:

- Shared state reached through a pointer — a field of an object on the heap or the stack — is not
  tracked; only globals are. **This is the single largest gap on idiomatic C++.**
- Thread entries reached through a pointer-to-member, as in `std::thread(&Class::method, obj)`,
  are not resolved, so those methods are not seen as running in a thread.
- `DeadlockLockOrder` is deliberately conservative and does not model arbitrary 3+ lock cycles
  across the whole program.
- Full LLVM alias-analysis coverage is not finished.
- Interprocedural propagation follows **direct** calls, for thread context, thread lifecycle and
  lock state.

Sources are always compiled unoptimized: the analysis describes the program as written, and an
optimizer removes the very structure the rules read.

## CLI

```bash
coretrace_concurrency_analyzer <file.c|cpp> [options]
```

| Option | Effect |
|---|---|
| `--analyze` | Run the selected concurrency checks on the IR module |
| `--rules=<csv>\|all` | Rule selection for `--analyze` (default: every rule) |
| `--format=human\|json\|sarif` | Diagnostic output format (default: `human`) |
| `--fail-on=none\|error\|warning` | Exit-code gate (default: `none`) |
| `--compile-commands=PATH` | Analyse a whole project from a compilation database (implies `--analyze`) |
| `--ir-format=ll\|bc` | Compilation output mode (default: `bc`) |
| `--compile-arg=<arg>` | Forward a compile argument (repeatable) |
| `--instrument` | Enable compilerlib instrumentation mode |
| `--no-cache` | Recompile every unit instead of reusing cached IR |
| `--max-live-units=N` | Most units held in memory at once during a project analysis (default: one per hardware thread) |
| `--verbose` | Print request details for debugging |
| `--version` | Print the analyzer version and exit |
| `-h`, `--help` | Show the help message |
| `--` | Forward all following arguments to compilerlib |

`--rules` and `--format` require `--analyze`.

### Examples

```bash
# Single file, every rule, human output
coretrace_concurrency_analyzer /tmp/sample.c --analyze --format=human

# One rule, SARIF, gated for CI
coretrace_concurrency_analyzer src/worker.c --analyze --rules=data-race \
    --format=sarif --fail-on=error

# Whole project from the build's compilation database
coretrace_concurrency_analyzer --compile-commands=build/compile_commands.json

# Forward compiler arguments
coretrace_concurrency_analyzer test.c -- --std=gnu11 -Wall
```

## Exit Codes

The exit code distinguishes *the analysis found something* from *the analysis could not run*: a
pipeline that conflates them reports a crashed tool as a clean tree.

| Code | Meaning |
|---|---|
| `0` | The analysis ran, and nothing tripped `--fail-on` |
| `1` | The analysis could not produce a verdict: bad arguments, a source that would not compile, a unit missing from a compilation database |
| `2` | The analysis ran and reported at or above the `--fail-on` severity |

A unit that would not compile outranks the gate: `1` wins over `2`, because a tree that was never
fully seen cannot be pronounced clean.

`--fail-on` defaults to `none` on the command line — the tool reports, the caller decides — while
the GitHub Action defaults to `error`: a CI job is asked to have an opinion, a command line is
not.

## Whole-Project Analysis

`--compile-commands=PATH` analyses every unit of a compilation database. Only a known set of
facts crosses the unit boundary: an `extern` defined elsewhere, a helper's lock effects, the
entries other units spawn, whether the program starts threads, a handle joined elsewhere.

Since v0.7.0 a **narrow** selection builds only what its rules actually read. Six rules read no
cross-unit fact at all, so their project conclusions are their single-unit ones. Diagnostics are
unchanged for every rule; what changed is that a narrow run no longer computes — or reports —
facts nobody asked for.

`docs/cross-tu-mode.md` in the repository is the reference for what crosses the boundary and what
does not.

## Running Without Building

The published image carries the clang 20 the analyzer needs:

```bash
docker run --rm -v "$PWD:/work" \
  ghcr.io/coretrace/coretrace-concurrency-analyzer:v0.7.0 file.c --analyze
```

## GitHub Action

`action.yml` runs that published image, so a job starts in seconds rather than installing LLVM
and building the analyzer.

```yaml
permissions:
  contents: read
  security-events: write   # only while upload-sarif is true

steps:
  - uses: actions/checkout@v4
  - uses: CoreTrace/coretrace-concurrency-analyzer@v0
    with:
      sources: src/worker.c src/pool.c
      fail-on: error
```

| Input | Default | |
|---|---|---|
| `sources` | | Files to analyze, space-separated |
| `compile-commands` | | Compilation database; takes precedence over `sources` |
| `rules` | `all` | Comma-separated rule selection |
| `fail-on` | `error` | `none`, `error`, or `warning` |
| `sarif-file` | `coretrace-concurrency.sarif` | Where the report is written |
| `upload-sarif` | `true` | Send results to Code Scanning |
| `version` | the release the action ships with | Analyzer image tag |
| `image` | | Full image reference, overriding `version` |
| `extra-args` | | Forwarded to the analyzer verbatim |

Two things to know:

- **Generate the compilation database on the runner.** It records absolute paths and the
  toolchain that produced it, so one generated on a developer's macOS machine names an SDK the
  Linux container does not have, and every unit fails to compile. The action mounts the workspace
  at its own path precisely so a database made on the runner resolves unchanged inside the
  container.
- **When the gate fails the job, `errors` and `warnings` are empty.** GitHub does not evaluate a
  composite action's outputs when it fails, so they are unavailable exactly when findings exist.
  Read `sarif-file` from the workspace, or set `fail-on: none` and decide yourself.

The SARIF is uploaded *before* the gate fails the job, so the run that stops the build is not the
run whose findings get lost.

Full workflows: `docs/github-action.md`.

## Layering

```text
CLI / consumer            parse options, invoke compilation, render reports
  └─ InMemoryIRCompiler   validate request, build compile commands, backend, load IR
       └─ Facts           translation-unit facts from the llvm::Module
            └─ Propagation   thread reachability, lifecycle, effective held locks at call sites
                 └─ Checkers  rule-specific analyzers over the shared facts
                      └─ Reporting  human, JSON, SARIF
```

New rules reuse the same facts and propagation passes instead of duplicating LLVM traversal.
Since v0.3.0 facts are built **per rule**: a run computes what its selection reads and nothing
more.

The `compilerlib` dependency stays behind internal interfaces — `ICompilationBackend` /
`CompilerLibBackend` and `IIRLoader` / `LLVMIRLoader` — so the backend and the loader remain
replaceable and injectable in tests.

## Output Model

Structured diagnostics carry severity, rule identifier, message, source location, related
locations, notes and rule-specific properties.

The JSON report also carries a `functions` array summarising, per function, the shared accesses
seen, how many were protected, how many were writes, and which thread entries reach it. Those
counts come from the facts the selected rules asked for. When no selected rule reads shared
accesses, the three count fields are **absent** rather than zero — zero means the accesses were
examined and none was found, which is a different statement.

## Public API

Compilation: `CompileRequest`, `CompileResult`, `InMemoryIRCompiler`.
Analysis: `AnalysisOptions`, `SingleTUConcurrencyAnalyzer`, `DiagnosticReport`.

```cpp
#include "coretrace_concurrency_analyzer.hpp"
#include "coretrace_concurrency_analysis.hpp"
#include <llvm/IR/LLVMContext.h>

llvm::LLVMContext context;
ctrace::concurrency::CompileRequest request{.inputFile = "sample.cpp"};

ctrace::concurrency::InMemoryIRCompiler compiler;
const auto result = compiler.compile(request, context);
if (!result.success)
    return 1;

ctrace::concurrency::SingleTUConcurrencyAnalyzer analyzer;
const auto report = analyzer.analyze(*result.module);
```

`CompileResult` exposes a structured `CompileError` with a typed `error.code` (`CompileErrc`), a
coarse `error.phase` and a contextual `error.message`; `formatCompileError(result.error)` renders
it.

## Trust Model for `--compile-arg` / `extraCompileArgs`

Extra compile arguments are forwarded as raw compiler arguments without sanitization. They are
not shell-expanded by this tool, but they still influence compilation behavior and the file
access the toolchain performs. Use the API and the CLI with trusted inputs, or put an explicit
allowlist in front of them.

## Build and Test (LLVM/Clang 20)

```bash
cmake -S . -B build-llvm20 \
  -DLLVM_DIR=/opt/homebrew/opt/llvm@20/lib/cmake/llvm \
  -DClang_DIR=/opt/homebrew/opt/llvm@20/lib/cmake/clang \
  -DCLANG_EXECUTABLE=/opt/homebrew/opt/llvm@20/bin/clang \
  -DCLANG_RESOURCE_DIR=/opt/homebrew/opt/llvm@20/lib/clang/20

cmake --build build-llvm20 -j4
ctest --test-dir build-llvm20 --output-on-failure
```

Optional Python integration tests:

```bash
python3 tests/integration/cli/test_analyzer.py
CORETRACE_ANALYZER_BIN=./build/coretrace_concurrency_analyzer \
python3 -m pytest tests/integration/cli/test_human_output_golden.py
```

Fixture corpora under `tests/fixtures/` carry an expectation table per rule and are excluded from
clang-format checks.

## Performance

`docs/performance.md` records what the analyzer costs on a real project. In short: compiling a
49-unit project to IR takes 11.5 s and analysing it 15.4 s, peaking above 1 GB of RSS.
`--max-live-units` bounds how many units are held in memory at once.

## Releases

Released versions are tagged `vX.Y.Z`. The version lives in `project(... VERSION ...)` in
`CMakeLists.txt`, the binary reports it under `--version`, and the release workflow refuses a tag
that disagrees with the tree. Cutting a release is pushing a tag: the workflow checks the tag,
rebuilds and retests on Linux and macOS, publishes the image, and only then creates the GitHub
release — so a release that exists is one that built and passed.

See `CHANGELOG.md` for what changed per version.

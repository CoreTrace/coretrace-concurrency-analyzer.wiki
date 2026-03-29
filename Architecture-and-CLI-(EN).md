# Architecture and CLI (English)

## Scope (Current State)

`coretrace-concurrency-analyzer` is currently a compilation bootstrap layer:

- Input source file (`.c`/`.cpp`) -> LLVM IR in memory (`ll` or `bc`)
- Structured error model for validation, compilation backend, and IR parsing phases
- CLI wrapper over the C++ API

At this stage, no concurrency diagnostic analysis is emitted yet. The next analyzer layer will consume the produced `llvm::Module`.

## Full Architecture Document

For the full architecture deep-dive (directly imported from repository `ARCHITECTURE.md`), see:

- [Full Architecture Reference](Architecture-Reference)

## High-Level Architecture

```text
CLI (main.cpp)
  -> Parse args / help / verbose
  -> Build CompileRequest
  -> InMemoryIRCompiler::compile(...)
      -> validateInputFile(...)
      -> CompileCommandBuilder (LL or BC mode)
      -> ICompilationBackend (CompilerLibBackend)
      -> IIRLoader (LLVMIRLoader)
      -> CompileResult { module, payload, diagnostics, error }
```

## Main Components

### Public API

- `CompileRequest`: input file, extra compile args, IR format (`ll|bc`), instrumentation flag
- `CompileResult`: success flag, diagnostics, structured error, IR payload, parsed `llvm::Module`
- `InMemoryIRCompiler`: orchestration entry point for source -> in-memory LLVM IR/module

### Internal Boundaries

- `CompileCommandBuilder`: normalizes and builds compile argument vectors
- `ICompilationBackend` / `CompilerLibBackend`: isolates `compilerlib` integration
- `IIRLoader` / `LLVMIRLoader`: parses LL/BC payload into `llvm::Module`
- `TemporaryBitcodeFile`: controlled temporary file lifecycle for BC mode

## Why This Architecture

- Separation of concerns: CLI parsing stays independent from compilation internals
- Replaceable backend/loader: dependency injection keeps testing and future evolution simpler
- Generic pipeline: same orchestrator handles LL and BC without hard-coded behavior
- Stable error contract: `CompileErrc` + `CompilePhase` give deterministic integration points

## CLI: What Already Works

### Usage

```bash
coretrace_concurrency_analyzer <file.c|cpp> [options]
```

### Supported options

- `--ir-format=ll|bc` (default: `bc`)
- `--compile-arg=<arg>` (repeatable)
- `--instrument`
- `--verbose`
- `--` (forward all trailing compiler arguments)
- `-h`, `--help`

### Behavior currently validated in tests

- Help and argument parsing errors
- Unknown option handling
- Invalid `--ir-format` handling
- Success path for LL and BC compilation
- Verbose request summary output
- Input validation errors (missing file, non-regular file, unreadable file, access failure)
- Backend compilation failure surfaces diagnostics
- Temporary bitcode file creation failure handling

## Build and Run (LLVM 20)

```bash
cmake -S . -B build-llvm20 \
  -DLLVM_DIR=/opt/homebrew/opt/llvm@20/lib/cmake/llvm \
  -DClang_DIR=/opt/homebrew/opt/llvm@20/lib/cmake/clang \
  -DCLANG_EXECUTABLE=/opt/homebrew/opt/llvm@20/bin/clang \
  -DCLANG_RESOURCE_DIR=/opt/homebrew/opt/llvm@20/lib/clang/20

cmake --build build-llvm20 -j4
./build-llvm20/coretrace_concurrency_analyzer /tmp/sample.c --ir-format=ll
./build-llvm20/coretrace_concurrency_analyzer /tmp/sample.c --ir-format=bc
```

## Current Limitations

- No concurrency diagnostics output yet
- CLI currently reports compilation + IR metadata, not analysis findings
- The analyzer layer is planned to be implemented on top of `CompileResult::module`

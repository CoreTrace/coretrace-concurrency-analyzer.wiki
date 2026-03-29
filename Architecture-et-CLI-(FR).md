# Architecture et CLI (Français)

## Périmètre (État actuel)

`coretrace-concurrency-analyzer` fournit actuellement une couche bootstrap de compilation :

- Fichier source en entrée (`.c`/`.cpp`) -> LLVM IR en mémoire (`ll` ou `bc`)
- Modèle d'erreur structuré pour les phases validation, backend de compilation et parsing IR
- Wrapper CLI au-dessus de l'API C++

À ce stade, aucune analyse de concurrence n'est encore produite. La future couche d'analyse consommera le `llvm::Module` généré.

## Document d'architecture complet

Pour le document d'architecture détaillé (import direct de `ARCHITECTURE.md` du repo), voir :

- [Référence architecture complète](Architecture-Reference)

## Architecture globale

```text
CLI (main.cpp)
  -> Parse des arguments / help / verbose
  -> Construction de CompileRequest
      -> InMemoryIRCompiler::compile(...)
      -> validateInputFile(...)
      -> CompileCommandBuilder (mode LL ou BC)
      -> ICompilationBackend (CompilerLibBackend)
      -> IIRLoader (LLVMIRLoader)
      -> CompileResult { module, payload, diagnostics, error }
```

## Composants principaux

### API publique

- `CompileRequest` : fichier d'entrée, arguments de compilation additionnels, format IR (`ll|bc`), flag d'instrumentation
- `CompileResult` : statut de succès, diagnostics, erreur structurée, payload IR, `llvm::Module` parsé
- `InMemoryIRCompiler` : point d'orchestration source -> LLVM IR/module en mémoire

### Frontières internes

- `CompileCommandBuilder` : normalisation et construction des arguments de compilation
- `ICompilationBackend` / `CompilerLibBackend` : isolation de l'intégration `compilerlib`
- `IIRLoader` / `LLVMIRLoader` : parsing du payload LL/BC en `llvm::Module`
- `TemporaryBitcodeFile` : gestion contrôlée du cycle de vie des fichiers temporaires en mode BC

## Pourquoi cette architecture

- Séparation des responsabilités : parsing CLI indépendant des détails de compilation
- Backend/loader remplaçables : l'injection de dépendances facilite les tests et l'évolution
- Pipeline générique : même orchestrateur pour LL et BC sans logique figée
- Contrat d'erreur stable : `CompileErrc` + `CompilePhase` fournissent des points d'intégration déterministes

## CLI : ce qui fonctionne déjà

### Usage

```bash
coretrace_concurrency_analyzer <file.c|cpp> [options]
```

### Options supportées

- `--ir-format=ll|bc` (défaut : `bc`)
- `--compile-arg=<arg>` (répétable)
- `--instrument`
- `--verbose`
- `--` (forward de tous les arguments compilateur suivants)
- `-h`, `--help`

### Comportements déjà validés en tests

- Aide et erreurs de parsing des arguments
- Gestion des options inconnues
- Gestion d'une valeur invalide pour `--ir-format`
- Succès de compilation en LL et BC
- Sortie récapitulative en mode verbose
- Erreurs de validation d'entrée (fichier manquant, non régulier, illisible, accès refusé)
- Échec backend avec remontée des diagnostics
- Gestion d'échec de création du fichier bitcode temporaire

## Build et exécution (LLVM 20)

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

## Limites actuelles

- Pas encore de sortie d'analyse de concurrence
- Le CLI expose aujourd'hui compilation + métadonnées IR, pas des findings d'analyse
- La couche d'analyse sera implémentée au-dessus de `CompileResult::module`

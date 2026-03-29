
# CoreTrace Concurrency Analyzer - Architecture

## Vue d'ensemble

Compilateur C/C++ vers LLVM IR en memoire, base sur LLVM 20+ et la bibliotheque CoreTrace Compiler.

---

## Arborescence du projet

```raw
coretrace-concurrency-analyzer/
├── main.cpp                          # Point d'entree CLI
├── include/
│   ├── coretrace_concurrency_analyzer.hpp   # API publique (InMemoryIRCompiler)
│   └── coretrace_concurrency_error.hpp      # Types d'erreurs (CompileErrc, CompileError)
├── src/
│   ├── coretrace_concurrency_analyzer.cpp   # Implementation InMemoryIRCompiler
│   ├── coretrace_concurrency_error.cpp      # Implementation erreurs
│   └── internal/
│       ├── compilation_backend.hpp/cpp      # Interface ICompilationBackend + CompilerLibBackend
│       ├── compile_command_builder.hpp/cpp   # Construction des arguments de compilation
│       ├── ir_loader.hpp/cpp                # Interface IIRLoader + LLVMIRLoader
│       └── temporary_bitcode_file.hpp/cpp   # Gestion RAII des fichiers temporaires
├── extern-project/                          # Exemple de consommation de la lib
│   ├── CMakeLists.txt
│   └── src/main.cpp
├── tests/
│   ├── unit/
│   │   └── test_architecture.cpp            # Tests unitaires C++ (mocks)
│   ├── integration/
│   │   └── cli/
│   │       └── test_analyzer.py             # Tests d'integration Python
│   └── fixtures/
│       ├── hello.c/.cpp, empty.c, invalid.c
│       └── concurrency/                     # Corpus de bugs de concurrence
├── cmake/
│   ├── CheckLLVMVersion.cmake
│   └── compiler/coretrace-compiler.cmake    # FetchContent du compilateur CoreTrace
└── CMakeLists.txt                           # Build principal
```

---

## Diagramme de classes et interfaces

```raw
┌──────────────────────────────────────────────────────────────┐
│                     API PUBLIQUE (include/)                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌───────────────────────┐    ┌───────────────────────────┐  │
│  │    CompileRequest     │    │     CompileResult         │  │
│  ├───────────────────────┤    ├───────────────────────────┤  │
│  │ inputFile: string     │    │ success: bool             │  │
│  │ extraCompileArgs: vec │    │ diagnostics: string       │  │
│  │ format: IRFormat      │    │ error: CompileError       │  │
│  │ instrument: bool      │    │ llvmIRText: string        │  │
│  └───────────────────────┘    │ llvmBitcode: string       │  │
│                               │ module: unique_ptr<Module>│  │
│  ┌────────────────────────┐   └───────────────────────────┘  │
│  │   InMemoryIRCompiler   │                                  │
│  ├────────────────────────┤                                  │
│  │ - backend_: shared_ptr │─ ─ ─ ┐                           │
│  │ - irLoader_: shared_ptr│─ ─ ┐ │                           │
│  ├────────────────────────┤    │ │                           │
│  │ + compile(req, ctx)    │    │ │                           │
│  └────────────────────────┘    │ │                           │
│                                │ │                           │
├────────────────────────────────┼─┼───────────────────────────┤
│                INTERNE (src/internal/)                       │
│                               │ │                            │
│  ┌─────────────────────────┐  │ │ ┌───────────────────────┐  │
│  │ <<interface>>           │  │ │ │ <<interface>>         │  │
│  │ IIRLoader               │◄─┘ │ │ ICompilationBackend   │  │
│  ├─────────────────────────┤    │ ├───────────────────────┤  │
│  │ + parseLL(ir, ctx, err) │    └►│ + compileLLToMemory() │  │
│  │ + parseBC(bc, ctx, err) │      │ + compileBCToFile()   │  │
│  └──────────┬──────────────┘      └──────────┬────────────┘  │
│             │                                │               │
│             ▼                                ▼               │
│  ┌────────────────────────┐    ┌───────────────────────────┐ │
│  │    LLVMIRLoader        │    │   CompilerLibBackend      │ │
│  ├────────────────────────┤    ├───────────────────────────┤ │
│  │ parseLL: llvm::parseIR │    │ compile via               │ │
│  │ parseBC: parseBitcode  │    │ compilerlib::compile()    │ │
│  └────────────────────────┘    └───────────────────────────┘ │
│                                                              │
│  ┌──────────────────────────┐  ┌──────────────────────────┐  │
│  │ CompileCommandBuilder    │  │ TemporaryBitcodeFile     │  │
│  ├──────────────────────────┤  ├──────────────────────────┤  │
│  │ + buildLL(request)       │  │ + create(error): optional│  │
│  │ + buildBC(request, path) │  │ + path(): fs::path       │  │
│  │   [static methods]       │  │   [RAII: cleanup ~dtor]  │  │
│  └──────────────────────────┘  └──────────────────────────┘  │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│                   DEPENDANCE EXTERNE                         │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  cc::compilerlib_static (CoreTrace Compiler)         │    │
│  │  compilerlib::compile(args, OutputMode, instrument)  │    │
│  └──────────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  LLVM 20+ (core, irreader, support, bitreader)       │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

---

## Flux d'execution : qui appelle quoi

### Flux principal (CLI)

```raw
main(argc, argv)
  │
  ├── Parse arguments (--ir-format, --compile-arg, --instrument, --verbose)
  ├── Construit CompileRequest
  ├── Cree InMemoryIRCompiler()   ← constructeur par defaut
  │     └── cree CompilerLibBackend + LLVMIRLoader
  ├── Cree llvm::LLVMContext
  ├── compiler.compile(request, context)
  │     └── [voir flux detaille ci-dessous]
  └── Affiche resultat ou erreur
```

### Flux detaille de `InMemoryIRCompiler::compile()`

#### Mode LL (texte LLVM IR)

```raw
compile(request, context)
  │
  ├─[1] validateInputFile(request.inputFile)
  │       ├── fs::exists ?
  │       ├── fs::is_regular_file ?
  │       └── ifstream readable ?
  │
  ├─[2] CompileCommandBuilder::buildLL(request)
  │       ├── Ajoute -emit-llvm, -S, -g
  │       ├── Retire les flags -o existants
  │       └── S'assure que le fichier input est present une seule fois
  │
  ├─[3] backend_->compileLLToMemory(args, instrument)
  │       └── compilerlib::compile(args, OutputMode::ToMemory, instrument)
  │             └── Retourne BackendCompileOutput { success, diagnostics, llvmIR }
  │
  ├─[4] Verifie success + llvmIR non vide
  │
  └─[5] irLoader_->parseLL(llvmIRText, context, error)
          ├── llvm::MemoryBuffer::getMemBuffer()
          └── llvm::parseIR()
                └── Retourne unique_ptr<llvm::Module>
```

#### Mode BC (bitcode binaire)

```raw
compile(request, context)
  │
  ├─[1] validateInputFile(request.inputFile)  [idem LL]
  │
  ├─[2] TemporaryBitcodeFile::create(error)
  │       └── llvm::sys::fs::createTemporaryFile("coretrace-concurrency-ir", "bc")
  │
  ├─[3] CompileCommandBuilder::buildBC(request, tempFile.path())
  │       ├── Ajoute -emit-llvm, -c, -o <tempPath>
  │       ├── Retire -S et anciens -o
  │       └── S'assure que le fichier input est present une seule fois
  │
  ├─[4] backend_->compileBCToFile(args, instrument)
  │       └── compilerlib::compile(args, OutputMode::ToFile, instrument)
  │
  ├─[5] readBinaryFile(tempFile.path()) → result.llvmBitcode
  │
  ├─[6] irLoader_->parseBC(llvmBitcode, context, error)
  │       ├── llvm::MemoryBufferRef()
  │       └── llvm::parseBitcodeFile()
  │
  └─[7] ~TemporaryBitcodeFile()  ← RAII cleanup automatique
```

---

## Chaine d'erreurs

```raw
Phase                    Code d'erreur possible              Quand
─────────────────────────────────────────────────────────────────────
ValidateInput            InvalidRequest                      inputFile vide
                         InputFileAccessFailed                erreur acces metadata (fs::exists/is_regular_file)
                         InputFileDoesNotExist                fichier introuvable
                         InputFileNotRegular                  c'est un repertoire
                         InputFileNotReadable                 permissions insuffisantes

BuildCommand             TemporaryBitcodeFileCreationFailed   echec creation tmp (BC)

BackendCompile           BackendCompilationFailed             compilerlib echoue
                         MissingIROutput                      IR vide apres compilation
                         BitcodeReadFailed                    lecture fichier BC echoue

IRParse                  IRParseFailed                        parseIR echoue (LL)
                         BitcodeParseFailed                   parseBitcodeFile echoue (BC)
```

---

## Patterns de conception

| Pattern                  | Ou                                        | Pourquoi                                  |
|--------------------------|-------------------------------------------|-------------------------------------------|
| **Injection de dep.**    | `InMemoryIRCompiler(backend, loader)`     | Testabilite avec des mocks                |
| **RAII**                 | `TemporaryBitcodeFile`                    | Nettoyage automatique des fichiers tmp    |
| **Interface Segregation**| `ICompilationBackend` / `IIRLoader`       | Responsabilite unique par interface       |
| **Error Code (std)**     | `CompileErrc` + `std::error_code`         | Interop C++ standard, pas d'exceptions    |
| **Static Builder**       | `CompileCommandBuilder`                   | Construction d'args sans etat             |

---

## Cibles CMake

| Cible                                   | Type       | Option              |
|-----------------------------------------|------------|---------------------|
| `coretrace_concurrency_analyzer_lib`    | Lib static | toujours            |
| `coretrace_concurrency_analyzer`        | Executable | `BUILD_CLI=ON`      |
| `coretrace_concurrency_arch_tests`      | Executable | `BUILD_TESTING=ON`  |

**Alias:** `coretrace::coretrace_concurrency_analyzer_lib`

---

## Tests

| Fichier                               | Type            | Framework  | Contenu                              |
|---------------------------------------|-----------------|------------|--------------------------------------|
| `tests/unit/test_architecture.cpp`   | Unitaire C++    | main() custom | Mocks backend, test erreurs, builder |
| `tests/integration/cli/test_analyzer.py` | Integration | ctestfw | CLI smoke, compilation, validation   |

`ctest` execute `coretrace_concurrency_arch_tests`.
Si Python3 + `ctestfw` sont disponibles au configure-time, `ctest` execute aussi `coretrace_concurrency_cli_integration_tests`.

---

## Usage de l'API publique

```cpp
#include "coretrace_concurrency_analyzer.hpp"

llvm::LLVMContext context;
ctrace::concurrency::InMemoryIRCompiler compiler;

ctrace::concurrency::CompileRequest request{
    .inputFile = "source.c",
    .extraCompileArgs = {"-I/include"},
    .format = ctrace::concurrency::IRFormat::BC,
    .instrument = false
};

auto result = compiler.compile(request, context);

if (result.success) {
    // result.module  -> llvm::Module*
    // result.llvmBitcode / result.llvmIRText
} else {
    std::cerr << ctrace::concurrency::formatCompileError(result.error);
}
```

---

## Architectures multi-TU envisagees

L'analyseur actuel travaille sur un seul TU. Pour detecter les bugs de concurrence cross-fichiers (globals partages, call graph inter-TU, lock ordering), plusieurs architectures sont envisagees.

### A — llvm::Linker (Whole-Program Module)

Compile chaque TU en `llvm::Module`, merge tout en un seul module avec `llvm::Linker::linkModules()`. L'analyseur travaille sur un unique module unifie. Simple, precis, mais tout tient en memoire. Limite : ~100 TU.

### B — Summary Index (style ThinLTO)

Compile chaque TU independamment, extrait un resume leger (call graph, globals, locks). Construit un index cross-TU sans merger les modules. Charge les modules a la demande pour l'analyse profonde. Scalable en memoire, parallelisable, mais perd la precision du module unifie. ~10000 TU.

### C — Hybride Index + Merge cible

Index leger pour identifier les clusters de TUs en conflit (acces aux memes globals, lock ordering). Merge uniquement les TUs d'un cluster pour l'analyse profonde. Meilleur des deux mondes mais le plus complexe a implementer.

### D — AST-only indexer

Utilise `clang::index::IndexDataConsumer` pour extraire def/use/calls au niveau source. Tres bon pour la navigation et le reporting. Pas de couche IR. Rapide a livrer mais faible sur les appels indirects et les acces memoire reels post-optimisation.

### E — IR-only whole-program

Analyse uniquement au niveau LLVM IR. Fort pour le call graph post-optimisation et les acces memoire reels. Faible en fidelite source (perte des positions exactes, macros, templates).

### F — Hybride AST + IR a 3 couches

Index AST pour la precision source + resumes IR pour le call graph post-optimisation + graphe global fusionne. Deux modes : `fast` (AST seul) et `deep` (AST + IR). Store persistant (SQLite), cache incremental, worker pool process-level. Le plus complet mais le plus lourd.

### G — Deux passes separees (AST + IR independantes)

`compilerlib::compile()` pour l'IR, puis `ClangTool` + `IndexDataConsumer` pour l'AST. Pas de couplage entre les deux. Simple mais 2x le temps par TU (double parse).

### H — Pass unique integree

Une seule `FrontendAction` Clang qui fait l'indexation AST et le codegen IR sur le meme parse. Optimal en perf (~1.1x) mais necessite de modifier `compilerlib` ou de le remplacer.

### Comparatif

```raw
Solution             Complexite    Memoire         Precision         Scalabilite   Incremental
─────────────────────────────────────────────────────────────────────────────────────────────────
A  Linker            Faible        O(total IR)     Maximale IR       ~100 TU       Non
B  Summary Index     Moyenne       O(resumes)      Approx. IR        ~10k TU       Oui
C  Hybride merge     Haute         O(cluster)      Maximale IR       ~10k TU       Oui
D  AST-only          Moyenne       O(index)        Source exacte     ~10k TU       Oui
E  IR-only           Faible        O(total IR)     IR seul           ~100 TU       Non
F  AST+IR 3 couches  Tres haute    O(index+store)  Maximale          ~10k+ TU      Oui
G  Deux passes       Faible        O(1 TU)         AST + IR          ~10k TU       Oui
H  Pass unique       Haute         O(1 TU)         AST + IR          ~10k TU       Oui
```

### Strategie d'evolution recommandee

```raw
V0 (actuel)  : Single-TU, InMemoryIRCompiler
                |
V1           : A — llvm::Linker multi-TU
                |   Proof of concept, valide l'analyse cross-TU sur les fixtures
                |
V2           : C — Hybride Index + Merge cible
                |   Remplace le merge monolithique par des resumes + merge par cluster
                |   Scalabilite memoire
                |
V3           : G ou H — Ajout couche AST
                    Precision source pour le reporting des bugs detectes
```

---

### ThinLTO summaries : apports et limites pour l'analyse de concurrence

```raw
Ce que ModuleSummaryIndex fournit          Utile pour
──────────────────────────────────────────────────────────────────────────
Call graph (func → func)                   Identifier les chaines d'appels cross-TU
Global refs (func → global)                Trouver quels TUs touchent les memes globals
Linkage (external, internal, weak)         Distinguer symboles partages vs locaux
Module membership (symbol → TU)            Savoir ou charger le detail a la demande

Ce que ModuleSummaryIndex ne fournit pas   Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Sens de l'acces (read vs write)            Detecter une data race exige de savoir si
                                           deux TUs lisent ou ecrivent le meme global
Primitives de synchronisation              Un appel a pthread_mutex_lock est un edge
                                           comme un autre dans le call graph, pas
                                           distingue d'un appel a printf
Contexte de protection (lock held)         Impossible de savoir si un acces a un global
                                           est protege par un lock sans analyser le body
Thread spawn points                        pthread_create(worker) apparait comme un
                                           appel + une ref, pas comme une creation de
                                           thread executant worker en parallele
Appels indirects resolus                   Les pointeurs de fonction et virtual calls
                                           restent non resolus dans le summary
Positions source exactes                   Seules les debug info (approximatives) sont
                                           disponibles, pas les positions AST exactes
```

Le summary sert de **filtre cross-TU** : il identifie les clusters de fonctions et globals potentiellement en conflit (accedes depuis plusieurs TUs). L'analyse profonde (read/write, locks, thread context) necessite ensuite de charger les modules concernes.

---

### llvm::Linker (option A) : apports et limites pour l'analyse de concurrence

```raw
Ce que le module unifie fournit            Utile pour
──────────────────────────────────────────────────────────────────────────
Call graph complet (intra + cross-TU)      Traverser les chaines d'appels sans frontiere
                                           de TU, y compris apres inlining
Acces memoire resolus (load/store)         Detecter read vs write sur chaque global
                                           dans un seul module
Resolution des symboles (ODR, weak)        Un seul exemplaire par symbole, pas d'ambiguite
Passes LLVM standard utilisables           Reutiliser CallGraph, AliasAnalysis, etc.
                                           directement sur le module merge

Ce que le module unifie ne fournit pas     Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Scalabilite memoire                        Le module merge tient integralement en RAM,
                                           ~100 TU max avant saturation
Origine TU d'un symbole                    Apres merge, l'info "ce global vient de
                                           file3.cpp" est perdue (sauf debug info)
Incrementalite                             Tout recompiler + remerger a chaque changement
Positions source exactes                   Meme limite que l'IR : debug info seulement
Appels indirects / virtual dispatch        Non resolus par le linker IR, restent des
                                           indirect calls sur pointeur
```

Le merge par `llvm::Linker` est ideal comme **proof of concept** : un seul module a analyser, toutes les passes LLVM standard fonctionnent. La limite est purement la scalabilite.

---

### Summary Index style ThinLTO (option B) : apports et limites

```raw
Ce que le summary index fournit            Utile pour
──────────────────────────────────────────────────────────────────────────
Call graph cross-TU (leger)                Identifier les chaines d'appels entre TUs
                                           sans charger les modules
Global refs (func → global)                Trouver quels TUs touchent les memes globals
Linkage et visibility                      Distinguer symboles exportes vs internes
Chargement a la demande                    Ne charger que les modules necessaires
Parallelisable par TU                      Chaque summary est independant
Incrementalite native                      Re-generer un summary par TU modifie

Ce que le summary index ne fournit pas     Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Sens de l'acces (read vs write)            Le summary ne distingue pas load de store
Primitives de synchronisation              Appels a mutex_lock indistinguables des
                                           autres appels dans le call graph
Contexte de protection (lock held)         Pas d'info sur quel lock protege quel acces
Thread spawn points                        pthread_create est un edge comme un autre
Appels indirects                           Non resolus dans le summary
Precision de l'analyse                     Approximatif par nature, necessite le
                                           chargement du module pour confirmation
```

Le summary sert de **filtre rapide** pour reduire l'espace de recherche avant l'analyse profonde.

---

### Hybride Index + Merge cible (option C) : apports et limites

```raw
Ce que l'approche hybride fournit          Utile pour
──────────────────────────────────────────────────────────────────────────
Filtrage par summary (leger)               Eliminer les TUs non concernes sans les
                                           charger en memoire
Merge cible par cluster                    Analyse precise sur un sous-ensemble de TUs
                                           en conflit, pas sur tout le projet
Memoire bornee par cluster                 Le plus gros cluster, pas le projet entier,
                                           determine la consommation memoire
Passes LLVM sur le merge local             CallGraph, AliasAnalysis fonctionnent sur
                                           le module merge du cluster
Incrementalite partielle                   Recalculer summary + re-clustering sur TU
                                           modifie, sans tout remerger

Ce que l'approche hybride ne fournit pas   Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Qualite du clustering                      Si le clustering rate un conflit, le bug
                                           n'est pas detecte (faux negatif)
Clusters potentiellement gros              Un global accede par 50 TUs → cluster de
                                           50 modules, retour au probleme de A
Complexite d'implementation                Deux couches (summary + merge) a orchestrer
Positions source exactes                   Toujours limite aux debug info IR
Appels indirects cross-cluster             Si un indirect call traverse deux clusters
                                           distincts, il n'est pas resolu
```

L'hybride est le **meilleur compromis precision/scalabilite** mais la qualite depend entierement du clustering.

**Politique de fallback pour le clustering :**
- **Conservative** : en cas de doute sur l'appartenance d'un TU a un cluster, l'inclure (plus de RAM, moins de faux negatifs).
- **Periodic full scan** : un run sans filtrage (merge monolithique, option A) en CI nightly pour detecter les bugs que le clustering incremental rate. Compare les resultats avec le run filtre pour mesurer le taux de faux negatifs du clustering.
- **Seuil de cluster** : si un cluster depasse un seuil de TUs (ex: 50), le fractionner en sous-clusters par proximite dans le call graph et loguer un warning. Cela evite de retomber dans le probleme memoire de l'option A.

---

### AST-only indexer (option D) : apports et limites

```raw
Ce que l'index AST fournit                 Utile pour
──────────────────────────────────────────────────────────────────────────
Positions source exactes                   Reporter un bug avec fichier:ligne:colonne
                                           precis, y compris dans les macros
Def/use au niveau declaration              Savoir que counter.increment() est appele
                                           depuis worker(), pas juste "store sur @counter"
Hierarchie de classes / overrides          Savoir que DerivedClass::run() override
                                           Base::run(), utile pour virtual dispatch
USR (identifiant unique de symbole)        Cle stable pour le cross-TU, meme si le
                                           symbole est dans un header partage
Templates resolus                          Chaque instanciation de template est visible
                                           comme une definition distincte

Ce que l'index AST ne fournit pas          Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Acces memoire reels post-optimisation      L'AST voit x++ mais pas les load/store
                                           generes apres inlining et constant propagation
Appels indirects resolus                   Pointeurs de fonction non resolus sauf si
                                           le compilateur peut les devirtualiser
Effets de l'optimisation                   Dead code elimination, inlining, loop
                                           unrolling changent les acces reels
Call graph post-inlining                   L'AST voit l'appel source, pas le call
                                           graph effectif apres optimisations
Cout du parse                              ~200-500ms par TU avec headers STL,
                                           ~200-500MB de RAM par AST en memoire
```

L'index AST est ideal pour le **reporting** et la **navigation source** mais insuffisant seul pour l'analyse de concurrence precise.

---

### IR-only whole-program (option E) : apports et limites

```raw
Ce que l'IR whole-program fournit          Utile pour
──────────────────────────────────────────────────────────────────────────
Call graph post-optimisation               Reflete les appels reels apres inlining
                                           et devirtualisation
Acces memoire explicites (load/store)      Chaque read et write est un instruction IR
                                           distincte et analysable
Passes LLVM reutilisables                  AliasAnalysis, MemorySSA, DominatorTree
                                           fonctionnent nativement
Representation canonique                   Meme representation quel que soit le style
                                           de code source (macros, templates, etc.)

Ce que l'IR whole-program ne fournit pas   Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Positions source exactes                   Debug info seulement (approximatives,
                                           absentes sur code inline ou optimise)
Scalabilite memoire                        Meme limite que option A : tout en RAM
Incrementalite                             Recompilation totale a chaque changement
Correspondance avec le code source         Difficile de reporter "data race sur
                                           counter++" quand l'IR montre un GEP + store
Informations de type haut niveau           L'IR ne sait pas que c'est un std::mutex,
                                           juste un appel a une fonction manglee
```

L'IR whole-program est le **moteur d'analyse** principal mais a besoin d'une couche source pour le reporting comprehensible.

---

### Hybride AST + IR a 3 couches (option F) : apports et limites

```raw
Ce que l'hybride complet fournit           Utile pour
──────────────────────────────────────────────────────────────────────────
Precision source (AST) + precision         Reporter un bug avec position exacte ET
  analyse (IR) combinees                   certitude sur les acces reels
Mode fast (AST) et deep (AST+IR)           Feedback rapide en developpement, analyse
                                           exhaustive en CI
Store persistant                           Pas de re-analyse complete a chaque run
Cache incremental                          Seuls les TUs modifies sont re-analyses
Worker pool process-level                  Isolation memoire, pas de leak accumule

Ce que l'hybride complet ne fournit pas    Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Simplicite                                 3 couches + store + cache + workers =
                                           complexite d'implementation significative
Temps de livraison                         Plusieurs mois avant un systeme fonctionnel
Maintenance                                Chaque upgrade LLVM impacte 2 couches
                                           (AST + IR) au lieu d'une
Coherence AST/IR                           L'AST et l'IR peuvent diverger si les
                                           options de compilation different
Cout initial du full index                 Premier run sur un gros projet = long
```

L'hybride complet est la **cible finale** mais ne devrait etre tente qu'apres avoir valide la valeur sur les couches individuelles.

---

### Deux passes separees (option G) : apports et limites

```raw
Ce que les deux passes fournissent         Utile pour
──────────────────────────────────────────────────────────────────────────
AST + IR sans couplage                     Chaque passe est independante, debuggable
                                           et testable separement
Reutilisation de compilerlib               Pas de modification de la chaine existante
                                           pour la passe IR
ClangTool standard pour l'AST              API publique Clang stable, documentee
Parallelisable par TU                      Les deux passes peuvent tourner en parallele
                                           sur des TUs differents

Ce que les deux passes ne fournissent pas  Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Performance                                Le parse Clang (le cout dominant) est fait
                                           deux fois par TU → 2x le temps total
Coherence garantie                         Si les flags de compilation different entre
                                           les deux passes, AST et IR divergent
Memoire par TU                             Deux passes = deux pics memoire successifs
                                           (AST ~500MB puis IR ~200MB par TU)
Correlation AST ↔ IR                       Pas de lien direct entre un noeud AST et
                                           une instruction IR, correlation par debug info
```

Les deux passes sont le **chemin le plus simple** pour combiner AST et IR, au prix du double parse.

---

### Pass unique integree (option H) : apports et limites

```raw
Ce que la pass unique fournit              Utile pour
──────────────────────────────────────────────────────────────────────────
AST + IR en un seul parse                  Cout ~1.1x au lieu de 2x par rapport a
                                           l'IR seul
Correlation AST ↔ IR possible              L'AST est en memoire pendant le codegen,
                                           on peut associer noeuds AST et instructions IR
Coherence garantie                         Memes flags, meme preprocesseur, meme AST
                                           pour les deux extractions
Un seul pic memoire                        AST + codegen IR dans le meme process

Ce que la pass unique ne fournit pas       Pourquoi c'est limitant
──────────────────────────────────────────────────────────────────────────
Independance vis-a-vis de compilerlib      Necessite de modifier compilerlib (hook AST)
                                           ou de le remplacer par une FrontendAction
                                           custom
Simplicite                                 Ecrire une FrontendAction qui fait indexation
                                           + codegen est plus complexe qu'utiliser
                                           ClangTool et compilerlib separement
Maintenance LLVM                           La FrontendAction custom est couplee aux
                                           internals Clang, fragile entre versions
Testabilite                                Plus difficile a mocker qu'un pipeline
                                           en deux etapes independantes
```

La pass unique est **optimale en performance** mais couple fortement le code a l'implementation interne de Clang.

---

## Roadmap

### Notation de complexite

```raw
N   = nombre de TUs dans le projet
F   = nombre moyen de fonctions par TU
I   = nombre moyen d'instructions IR par fonction
G   = nombre de globals partages (linkage externe)
T   = nombre de threads detectes
L   = nombre de locks distincts
C   = cout de compilation d'un TU (parse + codegen)
K   = nombre de clusters identifies (groupes de TUs en conflit)
F_k = nombre de fonctions dans le cluster k
G_k = nombre de globals partages dans le cluster k
T_k = nombre de threads detectes dans le cluster k
DN  = nombre de TUs modifies (delta)
DK  = nombre de clusters impactes par le delta
D   = nombre de TUs contenant un diagnostic (bug detecte)
```

---

### Principe de non-duplication

La roadmap est concue pour eviter trois formes de gaspillage :

1. **Pas de double compilation pour l'analyse** — chaque TU est compile une seule fois pour produire le bitcode, le summary ThinLTO et les faits d'analyse. Le flag `-flto=thin` produit bitcode + summary dans la meme passe. En M6, les TUs contenant un diagnostic sont re-parses pour l'AST de reporting (D << N, typiquement 1-10 TUs sur 500). Ce re-parse est le seul double travail accepte, car il ne concerne que les TUs avec bugs detectes.

2. **Pas d'analyse de modules non-concernes** — le summary ThinLTO filtre les TUs avant le merge. Seuls les clusters en conflit (acces aux memes globals depuis des threads differents) sont merges et analyses. Les TUs sans rapport avec la concurrence ne sont jamais charges.

3. **Pas de recalcul de faits intra-TU** — les resultats d'analyse par TU (acces aux globals, locks, spawns) sont caches comme des "faits". En multi-TU, seul le croisement cross-TU est recalcule. En mode incremental, seuls les TUs modifies sont recompiles et re-analyses.

---

### Mapping solutions → milestones

```raw
Solution technique                  Utilisee dans    Role
──────────────────────────────────────────────────────────────────────────
IR analysis (load/store, calls)     M1-M3, M7       Moteur d'analyse principal
llvm::DominatorTree                 M1-M2           Lock scope, region protegee
llvm::CallGraph                     M1-M3           Chaines d'appels, contexte thread
llvm::AAResults (alias analysis)    M3              Resolution pointeurs → globals
ThinLTO ModuleSummaryIndex (B)      M4              Filtrage cross-TU (quels TUs en conflit)
llvm::Linker (A)                    M4              Merge cible par cluster
Cache de faits intra-TU             M4-M5           Evite de re-analyser les TUs inchanges
AST IndexDataConsumer (D)           M6              Reporting source (positions exactes)
  → uniquement sur TUs avec diag.
```

---

### Identite de symbole cross-TU

Quand on croise des informations entre couches (summary, IR, AST), il faut une cle canonique pour identifier un meme symbole. Chaque couche utilise sa propre representation :

```raw
Couche              Identifiant              Exemple
──────────────────────────────────────────────────────────────────────────
ThinLTO summary     GUID (hash du mangled)   0xA1B2C3D4E5F6 pour _Z6workerv
LLVM IR             Mangled name             @_Z6workerv
Clang AST           USR                      c:@F@worker#
```

**Regle de verite :** le **mangled name** est la cle primaire.

- **Summary → IR** : le GUID est un hash du mangled name (`GlobalValue::getGUID()`), donc deterministe et stable pour la jointure (collision-resistant sur 64 bits).
- **IR → AST (M6)** : correlation par debug info (`DISubprogram::getLinkageName()` = mangled name). Si absent, fallback sur le nom source + fichier:ligne.
- **`static` fonctions** : meme mangled name dans deux TUs mais symboles distincts. La cle devient `(mangled_name, TU_path)`. Le summary ThinLTO gere deja ce cas via `ModulePathStringTable`.
- **Templates** : chaque instanciation a un mangled name distinct (`_Z3fooIiEvT_` vs `_Z3fooIdEvT_`), pas d'ambiguite.
- **weak / ODR** : le linker IR resout en un seul exemplaire. Le summary conserve les multiples definitions avec leur module d'origine pour le chargement a la demande.

---

### Contrat de soundness par milestone

Chaque milestone definit explicitement ce qui est garanti (sound), ce qui est heuristique, et les faux positifs/negatifs attendus.

#### M1 — Data race sur globals

```raw
Sound pour :
  - GlobalVariable a linkage externe
  - pthread_create() et std::thread::thread() comme spawn direct
  - pthread_mutex_lock/unlock et std::mutex::lock/unlock comme primitives de sync
  - Acces load/store directs (pas via pointeur)

Unsound pour :
  - Appels indirects (pointeurs de fonction, virtual dispatch)
  - Acces via alias/pointeur (p->counter quand p pointe vers un global)
  - Wrappers de lock custom (my_lock() qui appelle pthread_mutex_lock en interne)
  - Thread pools (std::async, dispatch_queue, custom executors)
  - Atomics (std::atomic<> n'est pas reconnu comme synchronisation)

Faux positifs attendus :
  - Deux fonctions touchent le meme global mais ne sont jamais executees en parallele
    (le call graph ne prouve pas la concurrence, juste l'atteignabilite)
  - Global protege par un lock custom non reconnu

Faux negatifs attendus :
  - Acces via pointeur vers un global (resolu en M3 avec alias analysis)
  - Lock acquis dans une fonction appelante qui protege les acces dans l'appelee
    (resolu en M3 avec LockStatePropagator)
  - Data race entre TUs differents (resolu en M4)
```

#### M2 — Missing join + deadlock

```raw
Sound pour :
  - std::thread / pthread_t crees par construction directe
  - join() / pthread_join() comme seule forme de synchronisation de terminaison
  - Paires de locks (2 mutex) acquis dans un ordre inverse entre deux fonctions

Unsound pour :
  - detach() suivi d'acces partages (detecte mais heuristique)
  - Deadlock via condition variables
  - Recursive mutexes
  - Lock ordering avec plus de 2 mutex (combinatoire)
  - Thread handle stocke dans un conteneur (vector<thread>)

Faux positifs attendus :
  - Thread avec detach() qui n'accede pas reellement a des partages
  - Lock ordering inverse qui ne peut pas se produire a runtime (branches exclusives)

Faux negatifs attendus :
  - join() appele dans un destructeur (RAII) non reconnu sans inlining
  - Deadlock impliquant une condition variable
```

#### M3 — Inter-procedural + alias

```raw
Ameliorations de soundness :
  - p->field resolu vers le global sous-jacent via llvm::AAResults
  - Contexte thread propage le long du call graph (helper() appelee depuis worker()
    herite du contexte thread de worker())
  - Lock state propage a travers les appels (si f() est appelee sous lock dans g(),
    les acces dans f() sont consideres proteges)

Reste unsound pour :
  - Appels indirects non resolus par l'alias analysis
  - Wrappers de lock custom (sauf si inlines par le compilateur)
  - Thread pools et executors
```

---

### M0 — Etat actuel (fait)

Single-TU compilation vers LLVM IR en memoire. CLI fonctionnel, error handling structure, tests unitaires + integration. Aucune logique d'analyse de concurrence.

```raw
Complexite : O(C) par TU — compilation uniquement, pas d'analyse.
```

---

### M1 — Detection single-TU : data race sur globals

**Objectif :** Detecter le pattern le plus simple — deux acces (dont au moins un write) au meme global depuis des fonctions differentes lancees via `pthread_create` ou `std::thread`, sans lock interpose.

**Solutions :** IR analysis (E) + `llvm::DominatorTree` + `llvm::CallGraph`

**Livrables :**
- `ThreadSpawnDetector` — identifie les `call` a `pthread_create` / `std::thread::thread` dans l'IR et extrait la fonction entry point du thread
- `SharedAccessCollector` — parcourt chaque fonction, collecte les `load`/`store` sur les `GlobalVariable` avec linkage externe
- `LockScopeTracker` — identifie les regions protegees par `pthread_mutex_lock`/`unlock` via dominance
- `DataRaceChecker` — croise les acces : meme global, au moins un write, pas dans le meme lock scope, fonctions atteignables depuis des threads differents
- `AnalysisReport` — structure de sortie : global concerne, fonctions en conflit, type d'acces (read/write), protege ou non, position (debug info)
- **`TUFacts`** — structure qui cache les faits collectes (acces, locks, spawns) pour reutilisation en multi-TU
- CLI : `--analyze` flag qui declenche l'analyse apres compilation

**Fixtures ciblees :** `cpp_data_race_class.cpp`, `cpp_atomic_vs_non_atomic.cpp`

**Dependances LLVM :** `llvm::CallGraph`, `llvm::DominatorTree`, iteration sur `llvm::GlobalVariable`, `llvm::DebugInfoMetadata`

**Ce qu'on ne fait PAS :** appels indirects, alias analysis, inter-procedural profond, multi-TU.

```raw
Complexite par TU :
  Thread spawn detection :   O(F × I)        — scan lineaire des instructions
  Shared access collection : O(F × I)        — scan lineaire des load/store
  Lock scope tracking :      O(F × I)        — construction DominatorTree par fonction
  Data race crossing :       O(G × T²)       — pour chaque global, paires de threads
  ─────────────────────────────────────────
  Total :                    O(F × I + G × T²)

  En pratique : F×I domine. G et T sont petits (dizaines), F×I = milliers.
  Ordre de grandeur (a valider par benchmark) : ~10-50ms par TU apres compilation.
```

---

### M2 — Detection single-TU : missing join + deadlock basique

**Objectif :** Elargir la detection a deux patterns supplementaires.

**Solutions :** IR analysis (E) + `llvm::DominatorTree`

**Livrables :**
- `MissingJoinDetector` — trace les `std::thread` / `pthread_t` crees. Verifie que chaque handle est passe a `join()` / `pthread_join()` avant la fin du scope. Detecte les `detach()` suivis d'acces a des variables partagees.
- `LockOrderAnalyzer` — pour chaque fonction, construit la sequence d'acquisition de locks. Detecte les ordres inverses entre deux fonctions (A prend `mtx1` puis `mtx2`, B prend `mtx2` puis `mtx1`).
- Extension de `TUFacts` et `AnalysisReport` avec les nouveaux types de diagnostics
- Tests sur fixtures : `cpp_missing_join.cpp`, fixtures deadlock a creer

**Ce qu'on ne fait PAS :** deadlock via condition variables, recursive mutexes, multi-TU.

```raw
Complexite par TU :
  Missing join detection :   O(F × I)        — scan lineaire des allocas + calls join
  Lock order analysis :      O(F × I)        — extraction des sequences de lock
  Lock order crossing :      O(F_lock² × L²) — F_lock = fonctions acquierant ≥2 locks (F_lock << F)
  ─────────────────────────────────────────
  Total :                    O(F × I + F_lock² × L²)

  En pratique : L est petit (< 10 locks distincts typiquement).
  F_lock << F car seules les fonctions acquierant au moins 2 locks
  participent a la detection de deadlock.
  Ordre de grandeur (a valider par benchmark) : ~5-20ms par TU.
```

---

### M3 — Qualite d'analyse : inter-procedural + alias analysis

**Objectif :** Reduire les faux positifs et faux negatifs de M1/M2.

**Solutions :** IR analysis (E) + `llvm::AAResults` + `llvm::CallGraph` traversal

**Livrables :**
- Integration de `llvm::AAResults` pour resoudre les acces via pointeur : `p->counter++` ou `p` pointe vers un global
- `ThreadContextPropagator` — propage le "contexte thread" (main thread vs spawned thread) le long du call graph intra-TU
- `LockStatePropagator` — propage l'etat "lock held" a travers les appels de fonction (si `f()` est appelee sous lock dans `g()`, les acces dans `f()` sont proteges)
- Benchmarks de precision sur les fixtures existantes : taux de vrais positifs, faux positifs, faux negatifs
- Mise a jour de `TUFacts` pour inclure les resultats de propagation

**Dependances LLVM :** `llvm::AAResults`, `llvm::MemorySSA` (optionnel), `llvm::CallGraph` traversal

```raw
Complexite par TU :
  Call graph construction :  O(F + E)        — E = edges dans le call graph
  Alias analysis :           O(F × I)        — amortie par LLVM (query-based, cache)
  Context propagation :      O(F × E)        — DFS/BFS sur le call graph, propagation
  Lock state propagation :   O(F × E × L)    — propagation par lock sur le call graph
  ─────────────────────────────────────────
  Total :                    O(F × E × L + F × I)

  En pratique : E ~ 2-3× F (call graph sparse). Le cout reel est domine
  par les queries d'alias analysis sur les instructions memoire.
  Ordre de grandeur (a valider par benchmark) : ~50-200ms par TU.
```

---

### M4 — Multi-TU : ThinLTO summaries + merge cible

**Objectif :** Compiler N fichiers, filtrer par summary, merger uniquement les clusters en conflit, analyser.

> **Ancien M4 (merge monolithique) supprime.** Le merge cible est strictement superieur :
> meme code de merge (`llvm::Linker`), mais applique sur un cluster au lieu de tout le projet.
> Le proof of concept se fait sur un cluster de 2-3 TUs, pas besoin de merger 100 TUs pour valider.

**Solutions :** ThinLTO summaries (B) pour le filtrage + `llvm::Linker` (A) pour le merge + IR analysis (E) pour l'analyse. C'est l'option C (hybride).

**Livrables :**
- Compilation avec `-flto=thin` dans `CompileCommandBuilder` — produit bitcode + summary en **un seul appel** a compilerlib (pas de double compilation)
- `SummaryIndexReader` — lit les `ModuleSummaryIndex` de chaque TU
- `CrossTUIndex` — agrege les summaries, construit les maps inversees (global → TUs, func → TUs)
- `ConflictClusterer` — identifie les clusters de TUs en conflit (voir regle ci-dessous)
- Merge cible par cluster avec `llvm::Linker`
- **Reutilisation des `TUFacts` de M1-M3** — les faits intra-TU (acces, locks, spawns) ne sont pas recalcules. Seul le croisement cross-TU (meme global accede par des threads de TUs differents) est nouveau.
- `MultiTURequest` / `MultiTUResult` — nouvelles structures API publiques
- Entree via `compile_commands.json` (`clang::tooling::JSONCompilationDatabase`)
- CLI : `--compile-commands=<path>`
- Tests : fixtures multi-fichiers (ex: `main.cpp` + `worker.cpp` avec global partage)

```raw
Complexite :
  Compilation :              O(N × C)        — parallelisable par TU
  Summary extraction :       O(0)            — inclus dans la compilation (-flto=thin)
  Index construction :       O(N × G)        — scan des summaries
  Clustering :               O(G × N)        — pour chaque global partage, grouper les TUs
  Merge par cluster :        O(K × F_k × I)  — K clusters, F_k fonctions par cluster
  Analyse par cluster :      O(K × (F_k × I + G_k × T_k²))
                                              — reutilise TUFacts, ne calcule que le cross-TU
  ─────────────────────────────────────────
  Total :  O(N × C) + O(N × G) + O(Σ_k F_k × I) + O(Σ_k G_k × T_k²)

  La clef : Σ_k F_k << N × F car seuls les clusters en conflit sont charges.
  Sur un projet de 500 TUs, si 3 clusters de ~10 TUs sont identifies,
  on merge et analyse ~30 TUs au lieu de 500.
  Ordre de grandeur (a valider par benchmark) : compilation dominante. Analyse ~100ms-1s par cluster.
```

**Regle de conflit pour le clustering :**

Deux TUs sont dans le meme cluster si et seulement si :
1. Ils referencent le meme `GlobalVariable` a linkage externe (information disponible dans le `ModuleSummaryIndex` via `globalValueMap()`)
2. Au moins un des acces est un **write** (information disponible dans les `TUFacts` collectes en M1 : `SharedAccessCollector` distingue load vs store)
3. Au moins un des deux TUs contient un **thread spawn** (information disponible dans les `TUFacts` : `ThreadSpawnDetector`)

La construction du graphe se fait par union-find :
- Chaque TU est un noeud
- Pour chaque global G a linkage externe : recuperer la liste des TUs qui le referencent (depuis le `CrossTUIndex`). Pour chaque paire (TU_a, TU_b) dans cette liste, si les conditions 2 et 3 sont remplies → union(TU_a, TU_b)
- Les composantes connexes resultantes sont les clusters

Si aucune condition n'est remplie pour un TU, il n'appartient a aucun cluster et n'est pas merge.

---

### M5 — Incrementalite et persistance

**Objectif :** Ne re-analyser que ce qui a change.

**Solutions :** Cache de `TUFacts` + ThinLTO summaries (B) pour le re-clustering

**Livrables :**
- `TUFingerprint` — cle d'invalidation deterministe composee de :
  - **Content hash** du fichier source (SHA-256, pas de timestamp — insensible aux `touch`)
  - **Hash des args de compilation normalises** (tries, paths canonicalises via `realpath`, suppression des args non-semantiques comme `-v`)
  - **Version LLVM** (major.minor — un changement de version invalide tous les caches car le codegen peut differer)
  - Les includes ne sont pas hashees individuellement : le content hash du `.o` / bitcode produit par compilerlib capture deja l'effet des headers. Si un header change, le bitcode change, donc le fingerprint change.
- Cache bitcode + summary sur disque : si le fingerprint n'a pas change, reutiliser
- Cache des `TUFacts` par TU : acces, locks, spawns deja collectes
- Cache des resultats d'analyse par cluster : si aucun TU du cluster n'a change, reutiliser le diagnostic
- `IncrementalDriver` — orchestre le diff entre deux runs : quels TUs recompiler, quels clusters re-analyser
- CLI : `--incremental --cache-dir=.cache/coretrace`

```raw
Complexite (run incremental) :
  Fingerprint check :        O(N)            — comparaison de hash
  Recompilation :            O(DN × C)       — uniquement les TUs modifies
  Re-extraction TUFacts :    O(DN × F × I)   — uniquement les TUs modifies
  Re-clustering :            O(DN × G)       — mise a jour partielle de l'index
  Re-analyse :               O(DK × (F_k × I + G_k × T_k²)) — uniquement les clusters impactes
  ─────────────────────────────────────────
  Total :  O(DN × C) + O(DK × (F_k × I + G_k × T_k²))

  Si 1 fichier modifie sur 500, DN=1, DK=1 (probablement),
  on recompile 1 TU et re-analyse 1 cluster.
  Ordre de grandeur (a valider par benchmark) : ~1-5s au lieu de recompiler tout le projet.
```

---

### M6 — Precision source : couche AST pour le reporting

**Objectif :** Reporter les bugs avec des positions source exactes et un contexte lisible.

**Solutions :** AST indexer (D) via `clang::index::IndexDataConsumer`, couple a IR analysis (E) via debug info

> **Optimisation cle : l'AST n'est parse que sur les TUs contenant un diagnostic.**
> Si l'IR detecte un bug dans 3 TUs sur 500, seuls ces 3 TUs sont re-parses pour l'AST.
> Cout : `D × C_ast` au lieu de `N × C_ast`. En pratique D << N.
>
> Alternative : si la perte de perf du double parse est inacceptable meme sur D TUs,
> option H (pass unique) elimine completement le double parse mais impose
> de modifier `compilerlib`.

**Livrables :**
- `SourceLocationResolver` — correle les instructions IR (via debug info) avec les positions AST exactes (fichier:ligne:colonne)
- `DiagnosticRenderer` — produit des messages d'erreur style compilateur :
  data-race: write to 'counter' without lock
    file1.cpp:42:5: worker() writes counter.value
    file2.cpp:87:9: reader() reads counter.value
    note: worker() is spawned as thread at main.cpp:15
- Output formats : texte (stderr), JSON (integration IDE/CI), SARIF (standard analyse statique)

```raw
Complexite :
  AST parse (TUs avec diag.) : O(D × C_ast)  — D = TUs avec bug detecte
  Correlation IR → AST :       O(D × diag_count)
  ─────────────────────────────────────────
  Total :  O(D × C_ast)

  D est typiquement 1-10 sur un projet de 500 TUs.
  Cout additionnel negligeable par rapport a l'analyse.
  Compare a parser tous les TUs : D/N ~ 0.2-2% du cout.
```

---

### M7 — Patterns avances

**Objectif :** Couvrir les patterns de concurrence au-dela de data race / deadlock / missing join.

**Solutions :** IR analysis (E) — chaque checker est un module independant

**Livrables :**
- `ConditionVariableChecker` — detecte les spurious wakeup non geres (wait sans predicat dans une boucle)
- `AtomicMisuseChecker` — detecte les mixed atomic/non-atomic acces au meme objet, les orderings trop faibles
- `ThreadEscapeChecker` — detecte les references/pointeurs vers des variables locales passees a un thread (stack use-after-scope)
- `DoubleCheckedLockingChecker` — detecte la publication non-atomique dans le DCL pattern
- CLI : `--check=data-race,deadlock,missing-join,atomic,escape,dcl`

```raw
Complexite par checker :     O(F × I)        — scan lineaire des instructions
                                              additif avec les checkers M1-M2
Total par TU avec tous
  les checkers actifs :      O(F × I × num_checkers)
                              — les checkers partagent le meme parcours IR,
                                donc en pratique un seul scan avec dispatch

Ordre de grandeur (a valider par benchmark) : +5-15ms par checker par TU (negligeable).
```

---

### M8 — Distribution et integration

**Objectif :** Rendre l'outil utilisable en production.

**Livrables :**
- Integration `compile_commands.json` automatique (detection CMake, Meson, Bear)
- Plugin CI : GitHub Action / GitLab CI template qui lance l'analyse sur les fichiers modifies (diff-aware via M5)
- Output SARIF pour integration VS Code / IDE
- Documentation utilisateur
- Packaging : binaire statique Linux/macOS, Homebrew formula

```raw
Pas de complexite algorithmique — c'est de l'ingenierie d'integration.
```

---

### Vue d'ensemble

```raw
M0  Compilation bootstrap (fait)
 |
M1  Data race single-TU                    O(F×I + G×T²) par TU
 |  Solutions: IR (E) + DominatorTree + CallGraph
 |
M2  Missing join + deadlock basique         O(F×I + F²×L²) par TU
 |  Solutions: IR (E) + DominatorTree
 |
M3  Inter-procedural + alias analysis       O(F×E×L + F×I) par TU
 |  Solutions: IR (E) + AAResults + CallGraph
 |
M4  Multi-TU : ThinLTO + merge cible       O(N×C) + O(Σ_k F_k×I)
 |  Solutions: ThinLTO (B) + Linker (A) + IR (E)
 |  Reutilise les TUFacts de M1-M3, pas de re-analyse intra-TU
 |
M5  Incrementalite + cache                  O(DN×C) + O(DK×F_k×I)
 |  Solutions: Cache TUFacts + ThinLTO (B)
 |
M6  Couche AST pour reporting               O(D×C_ast) — D << N
 |  Solutions: AST (D) + IR (E) — AST uniquement sur TUs avec diagnostic
 |
M7  Patterns avances                        O(F×I×num_checkers) par TU
 |  Solutions: IR (E) — checkers additifs
 |
M8  Distribution + integration CI/IDE
```

### Complexite totale d'un run complet (M1-M7, N TUs)

```raw
Phase                    Complexite                  Execute sur
──────────────────────────────────────────────────────────────────────────
Compilation              O(N × C)                    Tous les TUs (parallelisable)
Summary + index          O(N × G)                    Inclus dans la compilation
Analyse intra-TU         O(N × F × I)                Tous les TUs (parallelisable, cache)
Clustering               O(G × N)                    Index en memoire
Merge clusters           O(Σ_k F_k × I)              Clusters en conflit uniquement
Analyse cross-TU         O(Σ_k G_k × T_k²)          Clusters en conflit uniquement
AST reporting            O(D × C_ast)                TUs avec diagnostic uniquement
──────────────────────────────────────────────────────────────────────────
Total                    O(N×C + N×F×I + Σ_k(F_k×I + G_k×T_k²) + D×C_ast)

Le terme dominant est N×C (compilation). L'analyse est un surcout
marginal par rapport a la compilation (ordre de grandeur : quelques % a ~15%).
Ces estimations sont des ordres de grandeur theoriques, a valider par
benchmark reel en M3 (single-TU) et M4 (multi-TU).
```

### Complexite d'un run incremental (M5, DN fichiers modifies)

```raw
Phase                    Complexite                  Execute sur
──────────────────────────────────────────────────────────────────────────
Fingerprint              O(N)                        Tous les TUs (hash only)
Recompilation            O(DN × C)                   TUs modifies uniquement
Re-analyse intra-TU      O(DN × F × I)               TUs modifies uniquement
Re-clustering            O(DN × G)                   Mise a jour partielle
Re-merge clusters        O(DK × F_k × I)             Clusters impactes uniquement
Re-analyse cross-TU      O(DK × G_k × T_k²)          Clusters impactes uniquement
AST reporting            O(D × C_ast)                TUs avec nouveau diagnostic
──────────────────────────────────────────────────────────────────────────
Total                    O(DN×C + DK×(F_k×I + G_k×T_k²) + D×C_ast)

Ordre de grandeur pour 1 fichier modifie sur 500 : secondes au lieu de minutes.
Estimations a valider par benchmark en M5.
```

Principe directeur : chaque milestone produit un outil plus utile que le precedent. M1 detecte deja de vrais bugs. On n'investit dans l'infrastructure (multi-TU, cache, AST) qu'apres avoir prouve la valeur de la detection. Aucun TU n'est compile deux fois pour l'analyse (seuls les TUs avec diagnostic sont re-parses pour l'AST en M6). Aucun module non-concurrent n'est analyse.

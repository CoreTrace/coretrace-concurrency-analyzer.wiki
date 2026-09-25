# Architecture et CLI (Français)

*[English version](Architecture-and-CLI-(EN)) · [Référence d'architecture complète](Architecture-Reference)*

## Périmètre actuel

`coretrace-concurrency-analyzer` est un analyseur de concurrence pour C et C++, qui travaille sur
de l'IR LLVM compilé en mémoire. Il ne s'arrête plus à la compilation d'IR : il exécute onze
règles sur une unité de traduction, ou sur un projet entier lu depuis un `compile_commands.json`,
et rend son rapport en format humain, JSON ou SARIF.

Version courante : **v0.7.0**. Tant que la version reste sous 1.0.0, le format de rapport et
l'API C++ publique peuvent encore changer d'une version mineure à l'autre.

## Règles

Toutes les règles sont actives par défaut ; `--rules=` restreint la sélection avec les noms
ci-dessous.

| Règle | `--rules=` | Sévérité | Signale |
|---|---|---|---|
| `DataRaceGlobal` | `data-race` | error | des globales partagées accédées concurremment sans verrou commun |
| `MissingJoin` | `missing-join` | warning | des handles de thread joignables ni joints ni détachés |
| `DeadlockLockOrder` | `deadlock-lock-order` | error | des inversions d'ordre de verrouillage et l'auto-interblocage |
| `ConditionWaitWithoutPredicate` | `condition-wait` | error | une attente sur variable de condition qui ne revérifie rien au réveil |
| `ForkAfterThreadCreation` | `fork-after-thread` | error | un `fork` dans un programme à threads sans `exec` dans l'enfant |
| `UnreapedChildProcess` | `unreaped-child` | warning | un `fork` dont les enfants ne sont jamais récupérés |
| `ThreadArgumentEscapesFrame` | `thread-arg-escape` | error | un thread recevant un pointeur vers la frame qui l'a créé |
| `UnsafeSignalHandler` | `unsafe-signal-handler` | error | un gestionnaire de signal atteignant un appel qui lui est interdit |
| `WeakPublicationOrdering` | `weak-publication` | warning | des données publiées via un drapeau atomique sans ordonnancement release/acquire |
| `ThreadArgumentFreedEarly` | `thread-arg-freed` | error | de la mémoire confiée à un thread et libérée avant que ce thread soit joint |
| `ThreadLocalOutlivesThread` | `thread-local-escape` | error | un thread-local atteint par un pointeur après la fin de son thread |

Les sévérités viennent du catalogue de diagnostics
(`src/internal/diagnostics/diagnostic_catalog.cpp`), que `--fail-on` consulte : trois règles
rapportent en warning, les huit autres en error. `--fail-on=error` ne bloque donc que sur les
huit, `--fail-on=warning` sur les onze.

Chaque règle énonce ce qu'elle établit **et ce qu'elle ne couvre délibérément pas** ; le tableau
des règles du README porte ce raisonnement en entier, et c'est la page à lire avant de signaler
un faux positif.

## Ce que l'analyseur ne voit pas

Ce sont des limites assumées de l'implémentation actuelle, pas des oublis :

- L'état partagé atteint par pointeur — un champ d'un objet sur le tas ou la pile — n'est pas
  suivi ; seules les globales le sont. **C'est le plus gros manque sur du C++ idiomatique.**
- Les points d'entrée de thread atteints par pointeur-sur-membre, comme
  `std::thread(&Class::method, obj)`, ne sont pas résolus : ces méthodes ne sont donc pas vues
  comme s'exécutant dans un thread.
- `DeadlockLockOrder` est volontairement conservateur et ne modélise pas les cycles de 3 verrous
  ou plus à l'échelle du programme.
- La couverture complète de l'analyse d'alias LLVM n'est pas terminée.
- La propagation interprocédurale suit les appels **directs**, pour le contexte de thread, le
  cycle de vie des threads et l'état des verrous.

Les sources sont toujours compilées sans optimisation : l'analyse décrit le programme tel qu'il
est écrit, et un optimiseur supprime précisément la structure que les règles lisent.

## CLI

```bash
coretrace_concurrency_analyzer <fichier.c|cpp> [options]
```

| Option | Effet |
|---|---|
| `--analyze` | Exécute les vérifications de concurrence sélectionnées sur le module IR |
| `--rules=<csv>\|all` | Sélection de règles pour `--analyze` (défaut : toutes) |
| `--format=human\|json\|sarif` | Format de sortie des diagnostics (défaut : `human`) |
| `--fail-on=none\|error\|warning` | Seuil du code de sortie (défaut : `none`) |
| `--compile-commands=CHEMIN` | Analyse un projet entier depuis une base de compilation (implique `--analyze`) |
| `--ir-format=ll\|bc` | Mode de sortie de compilation (défaut : `bc`) |
| `--compile-arg=<arg>` | Transmet un argument de compilation (répétable) |
| `--instrument` | Active le mode instrumentation de compilerlib |
| `--no-cache` | Recompile chaque unité au lieu de réutiliser l'IR en cache |
| `--max-live-units=N` | Nombre maximal d'unités gardées en mémoire pendant l'analyse d'un projet (défaut : une par thread matériel) |
| `--verbose` | Affiche le détail de la requête pour le débogage |
| `--version` | Affiche la version de l'analyseur et quitte |
| `-h`, `--help` | Affiche l'aide |
| `--` | Transmet tous les arguments suivants à compilerlib |

`--rules` et `--format` nécessitent `--analyze`.

### Exemples

```bash
# Un fichier, toutes les règles, sortie humaine
coretrace_concurrency_analyzer /tmp/sample.c --analyze --format=human

# Une règle, SARIF, avec seuil pour la CI
coretrace_concurrency_analyzer src/worker.c --analyze --rules=data-race \
    --format=sarif --fail-on=error

# Projet entier depuis la base de compilation du build
coretrace_concurrency_analyzer --compile-commands=build/compile_commands.json

# Transmission d'arguments au compilateur
coretrace_concurrency_analyzer test.c -- --std=gnu11 -Wall
```

## Codes de sortie

Le code de sortie distingue *l'analyse a trouvé quelque chose* de *l'analyse n'a pas pu tourner* :
un pipeline qui confond les deux présente un outil planté comme un arbre propre.

| Code | Signification |
|---|---|
| `0` | L'analyse a tourné et rien n'a atteint `--fail-on` |
| `1` | L'analyse n'a pas pu rendre de verdict : arguments invalides, source qui ne compile pas, unité absente de la base de compilation |
| `2` | L'analyse a tourné et a signalé au niveau `--fail-on` ou au-dessus |

Une unité qui ne compile pas prime sur le seuil : `1` l'emporte sur `2`, parce qu'un arbre jamais
vu en entier ne peut pas être déclaré propre.

`--fail-on` vaut `none` par défaut en ligne de commande — l'outil rapporte, l'appelant décide —
alors que la GitHub Action vaut `error` par défaut : on demande un avis à un job de CI, pas à une
ligne de commande.

## Analyse d'un projet entier

`--compile-commands=CHEMIN` analyse toutes les unités d'une base de compilation. Seul un ensemble
connu de faits traverse la frontière d'unité : un `extern` défini ailleurs, les effets de verrou
d'une fonction auxiliaire, les points d'entrée que d'autres unités lancent, le fait que le
programme démarre des threads, un handle joint ailleurs.

Depuis la v0.7.0, une sélection **restreinte** ne construit que ce que ses règles lisent
réellement. Six règles ne lisent aucun fait inter-unités : leurs conclusions projet sont leurs
conclusions mono-unité. Les diagnostics sont inchangés pour toutes les règles ; ce qui change,
c'est qu'une analyse restreinte ne calcule plus — ni ne rapporte — des faits que personne n'a
demandés.

`docs/cross-tu-mode.md` dans le dépôt est la référence sur ce qui traverse la frontière et ce qui
ne la traverse pas.

## Exécuter sans compiler

L'image publiée embarque le clang 20 dont l'analyseur a besoin :

```bash
docker run --rm -v "$PWD:/work" \
  ghcr.io/coretrace/coretrace-concurrency-analyzer:v0.7.0 file.c --analyze
```

## GitHub Action

`action.yml` lance cette image publiée : un job démarre en quelques secondes au lieu d'installer
LLVM et de compiler l'analyseur.

```yaml
permissions:
  contents: read
  security-events: write   # uniquement tant que upload-sarif vaut true

steps:
  - uses: actions/checkout@v4
  - uses: CoreTrace/coretrace-concurrency-analyzer@v0
    with:
      sources: src/worker.c src/pool.c
      fail-on: error
```

| Entrée | Défaut | |
|---|---|---|
| `sources` | | Fichiers à analyser, séparés par des espaces |
| `compile-commands` | | Base de compilation ; prioritaire sur `sources` |
| `rules` | `all` | Sélection de règles, séparées par des virgules |
| `fail-on` | `error` | `none`, `error` ou `warning` |
| `sarif-file` | `coretrace-concurrency.sarif` | Où le rapport est écrit |
| `upload-sarif` | `true` | Envoie les résultats au Code Scanning |
| `version` | la release livrée avec l'action | Tag de l'image de l'analyseur |
| `image` | | Référence d'image complète, prioritaire sur `version` |
| `extra-args` | | Transmis tels quels à l'analyseur |

Deux points à connaître :

- **Générez la base de compilation sur le runner.** Elle enregistre des chemins absolus et la
  chaîne d'outils qui l'a produite : une base générée sur le macOS d'un développeur nomme un SDK
  que le conteneur Linux n'a pas, et toutes les unités échouent à compiler. L'action monte le
  workspace à son propre chemin précisément pour qu'une base faite sur le runner se résolve à
  l'identique dans le conteneur.
- **Quand le seuil fait échouer le job, `errors` et `warnings` sont vides.** GitHub n'évalue pas
  les sorties d'une action composite qui échoue : elles sont donc indisponibles exactement quand
  il y a des résultats. Lisez `sarif-file` depuis le workspace, ou mettez `fail-on: none` et
  décidez vous-même.

Le SARIF est téléversé *avant* que le seuil fasse échouer le job : la run qui casse le build n'est
pas celle dont les résultats sont perdus.

Workflows complets : `docs/github-action.md`.

## Découpage en couches

```text
CLI / consommateur        analyse les options, lance la compilation, rend les rapports
  └─ InMemoryIRCompiler   valide la requête, construit les commandes, backend, charge l'IR
       └─ Faits           faits d'unité de traduction à partir du llvm::Module
            └─ Propagation   atteignabilité des threads, cycle de vie, verrous tenus aux sites d'appel
                 └─ Checkers  analyseurs par règle au-dessus des faits partagés
                      └─ Rapport  human, JSON, SARIF
```

Une nouvelle règle réutilise les mêmes faits et passes de propagation au lieu de dupliquer le
parcours LLVM. Depuis la v0.3.0 les faits sont construits **par règle** : une exécution calcule ce
que sa sélection lit, et rien de plus.

La dépendance à `compilerlib` reste derrière des interfaces internes —
`ICompilationBackend` / `CompilerLibBackend` et `IIRLoader` / `LLVMIRLoader` — de sorte que le
backend et le chargeur restent remplaçables et injectables dans les tests.

## Modèle de sortie

Les diagnostics structurés portent la sévérité, l'identifiant de règle, le message, la
localisation source, les localisations liées, des notes et des propriétés propres à la règle.

Le rapport JSON porte aussi un tableau `functions` résumant, par fonction, les accès partagés vus,
combien étaient protégés, combien étaient des écritures, et quels points d'entrée de thread
l'atteignent. Ces compteurs viennent des faits demandés par les règles sélectionnées. Quand
aucune règle sélectionnée ne lit les accès partagés, les trois champs de comptage sont
**absents** plutôt que rendus à zéro — zéro signifie que les accès ont été examinés et qu'aucun
n'a été trouvé, ce qui est une autre affirmation.

## API publique

Compilation : `CompileRequest`, `CompileResult`, `InMemoryIRCompiler`.
Analyse : `AnalysisOptions`, `SingleTUConcurrencyAnalyzer`, `DiagnosticReport`.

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

`CompileResult` expose un `CompileError` structuré : `error.code` typé (`CompileErrc`),
`error.phase` grossière et `error.message` contextuel ; `formatCompileError(result.error)` le rend
lisible.

## Modèle de confiance pour `--compile-arg` / `extraCompileArgs`

Les arguments de compilation supplémentaires sont transmis tels quels au compilateur, sans
assainissement. Ils ne sont pas interprétés par le shell côté outil, mais ils influencent quand
même le comportement de compilation et les accès fichiers de la chaîne d'outils. N'utilisez l'API
et la CLI qu'avec des entrées de confiance, ou placez une liste d'autorisation explicite devant.

## Compilation et tests (LLVM/Clang 20)

```bash
cmake -S . -B build-llvm20 \
  -DLLVM_DIR=/opt/homebrew/opt/llvm@20/lib/cmake/llvm \
  -DClang_DIR=/opt/homebrew/opt/llvm@20/lib/cmake/clang \
  -DCLANG_EXECUTABLE=/opt/homebrew/opt/llvm@20/bin/clang \
  -DCLANG_RESOURCE_DIR=/opt/homebrew/opt/llvm@20/lib/clang/20

cmake --build build-llvm20 -j4
ctest --test-dir build-llvm20 --output-on-failure
```

Tests d'intégration Python optionnels :

```bash
python3 tests/integration/cli/test_analyzer.py
CORETRACE_ANALYZER_BIN=./build/coretrace_concurrency_analyzer \
python3 -m pytest tests/integration/cli/test_human_output_golden.py
```

Les corpus de fixtures sous `tests/fixtures/` portent une table d'attendus par règle et sont
exclus des vérifications clang-format.

## Performance

`docs/performance.md` consigne ce que coûte l'analyseur sur un vrai projet. En résumé : compiler
un projet de 49 unités en IR prend 11,5 s et l'analyser 15,4 s, avec un pic au-dessus de 1 Go de
RSS. `--max-live-units` borne le nombre d'unités gardées en mémoire simultanément.

## Releases

Les versions publiées sont taguées `vX.Y.Z`. La version vit dans `project(... VERSION ...)` du
`CMakeLists.txt`, le binaire la rapporte sous `--version`, et le workflow de release refuse un tag
en désaccord avec l'arbre. Publier une release, c'est pousser un tag : le workflow vérifie le tag,
recompile et reteste sur Linux et macOS, publie l'image, et seulement ensuite crée la release
GitHub — une release qui existe est donc une release qui a compilé et est passée.

Voir `CHANGELOG.md` pour le détail par version.
